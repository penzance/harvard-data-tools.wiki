The identity management phase of the data pipeline is the most complex part of the processing. The basic premise is that we don't want the data sets that we produce through the data platform to automatically contain personally identifiable information (PII) such as names, e-mail addresses or keys into external data sets (such as student IDs or Canvas identifiers). While we don't aim to completely de-identify the data, we want to make it harder to casually identify individuals without the appropriate permissions.

This is complicated by the fact that we need to maintain some concept of identity for the data sets to make sense; a user ID may be the foreign key that links two tables together, so without it the two tables could be meaningless. Thus, we need to maintain a single reliable identifier for a given user, just one without any semantic meaning.

A final requirement is that, although identities generally be hidden, we must maintain the ability to re-identify users if necessary. We therefore retain the identifying data that was stripped from the system in a special `pii` schema inside [Redshift](Redshift) that allows us to map names, e-mail addresses and other identity information back to a user's research ID. We assume that some data access protocol has been followed before a researcher is given access to the `pii` schema.

The identity workflow contains a number of steps, as outlined below:
[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/PipelineIdentity.png|alt=PipelineIdentity]]

The the `pii` schema is a global resource, since a user's identity is consistent across all data sets, so all pipelines regardless of the data that they are processing will use the same PII data. This means that we must control access to the `pii` schema to avoid race conditions between data pipelines, which we do using a leasing protocol. See [Leases](Leases) for more information on the access control mechanism.

### Identity Lease Acquire
The first step in the identity process is obtaining the identity lease - once the pipeline holds the lease it is able to safely operate over the `pii` schema in Redshift. The [`AcquireLeaseTask`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/AcquireLeaseTask.java) class contains a small application that attempts to acquire the identity lease using the run ID for the current pipeline. The parameters to `AcquireLeaseTask` are filled in during pipeline creation, and are based on the `lease_dynamo_table`, `identity_lease` and `identity_lease_length_seconds` config settings, as well as the `run_id` generated during the initial bootstrap. The lease length should be set to a relatively long period (an hour by default).

The `IdentityLeaseAcquire` step is a shell activity that runs on the EMR master node.
### Unload Identity
Once the pipeline owns the identity lease, it has exclusive access to the `pii` schema. the `UnloadIdentity` step is an SQL activity that runs on the EMR cluster and uses the Redshift-specific [UNLOAD](http://docs.aws.amazon.com/redshift/latest/dg/r_UNLOAD.html) SQL keyword to copy the current contents of the `pii.identity_map` table to the S3 working directory. The SQL script is generated during the code generation phase, and read from S3. It takes the form:

```sql
UNLOAD ('SELECT * FROM pii.identity_map') TO 's3://<working_dir>/unloaded_tables/identity_map/' WITH CREDENTIALS AS 'aws_access_key_id=<key>;aws_secret_access_key=<secret>' DELIMITER '\t' NULL AS '\\N';
```

### After Unload Identity Lease Refresh
The identity unload step generally takes a few minutes, but since it is an SQL activity we can't inject concurrent lease renewals. Instead, we renew the lease immediately afterwards. With an hour-long lease, there should be very little chance of the lease having expired while executing the previous step, but if it somehow happens that the lease is unavailable to renew this step will terminate the pipeline.

The [`RenewLeaseTask`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/RenewLeaseTask.java) application is similar to the `AcquireLeaseTask`, and is invoked in the same way, using configuration values passed to the data pipeline during construction. The `AfterUnloadIdentityLeaseRefresh` step is a shell activity that runs on the EMR head node.

### Copy Identity To HDFS
Having unloaded the `pii.identity_map` table from Redshift, we then copy it to HDFS so that it can be used by the Hadoop jobs in the remainder of the identity phase. This process is similar to the `CopyDataToHdfs` step defined in the (Pipeline Startup)[PipelineStartup] phase, but loads only the identity information.

The `CopyIdentityToHdfs` step is a shell activity that uses the `s3-dist-cp` command to copy the data using the entire resources of the cluster. The `identity_map` data represents incoming data and so is stored in the `/phase_0` directory on HDFS; the actual command is created during pipeline creation, but takes the form:

```bash
s3-dist-cp --src=s3://<working_dir>/unloaded_tables/identity_map --dest=hdfs:///phase_0/identity_map --outputCodec=none
```

### After Copy Identity To HDFS Identity Lease Refresh
As before, we refresh the identity lease immediately after copying identity information to HDFS. Due to the small amount of data being transferred it is highly unlikely that this lease renewal will ever fail, but if it does it will terminate the pipeline.

The `AfterCopyIdentityToHdfsIdentityLeaseRefresh` step is a shell activity that uses the same [`RenewLeaseTask`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/RenewLeaseTask.java) as before.

### Identity Pre-Verify
Since it is critical that the identity phase correctly assigns identifiers to individuals in the various data sets, we add verification code to ensure that the phase produces the expected output. Verification is optional (but recommended) and is defined per-data type by the data type's implementation of the [`CodeManager`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/CodeManager.java) interface (see [Code Structure](CodeStructure) for details on the `CodeManager` class).

Verification is split into two. The pre-verify step runs before any identity transformation operations, and gathers any relevant information from the original data files. The post-verify step then uses that saved data to compare to the output of the identity transformations to ensure that the results are as expected.

Since verification is defined differently for each data set, we will focus on the Canvas Data identity verifier on this page. The [`Phase1PreVerifier`](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_tools/src/main/java/edu/harvard/data/canvas/phase_1/Phase1PreVerifier.java) class is split into two parts: a synchronous portion that runs on the EMR cluster's head node, followed by a Hadoop job that runs across the entire cluster. 

The first part selects a set of "interesting" users, where "interesting" is defined in terms of the number of distinct request handlers that a given user accesses (across a subset of request files, to avoid slowing performance unnecessarily by analyzing all request data). It then fetches identity information for these users directly from Redshift (recall that the current run is guaranteed to hold the identity lease at this point in the pipeline). 

The second part of the Canvas pre-verifier kicks off a series of Hadoop jobs (currently limited to Request processing, but potentially expanding across other tables). The [`PreVerifyRequestsJob`](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_tools/src/main/java/edu/harvard/data/canvas/phase_1/PreVerifyRequestsJob) contains a mapper that iterates across all requests in the data dump and logs those that were made by interesting users. There is no reduce job; the post-verifier will use the output of the mapper directly to verify that the interesting users' requests were correctly de-identified.

The `IdentityPreverify` step is an EMR activity. It is added to the pipeline only if the data type's `CodeManager` implementation indicates that an identity pre-verifier is available.

### Identity Map Hadoop


### Identity Scrub Hadoop
### Identity Post-Verify
### Copy Identity to S3
### After Copy Identity to S3 Lease Refresh
### Load Identity to Redshift
### Identity Lease Release
### Phase 1 Move Unmodified Files

[Next: Phase 2 - Full Text and Custom Processing](Phase2)