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

The `IdentityPreverify` step is an EMR activity. It is added to the pipeline only if the data type's `CodeManager` implementation indicates that an identity pre-verifier is available. The pre-verifier is implemented in Java, and so uses an instance of the [LeaseRenewalThread](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/LeaseRenewalThread.java) to ensure that the pipeline retains the identity lease throughout its run.

### Identity Map Hadoop
The actual identity transformation process is split into two parts. The `IdentityMapHadoop` step processes every table that contains identifying information (as determined by the [identity schema](Schemas)) to build up a table containing all possible identifiers for a given user. The `IdentityScrubHadoop` runs next to replace all semantically-meaningful identifiers with the appropriate research ID.

This initial Identity Map Hadoop step calculates an updated version of the `pii.identity_map` table (storing the new version to `/phase_1/identity_map` on HDFS). The process is managed by the [IdentityMapHadoopJob](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/identity/IdentityMapHadoopJob.java) class. It uses one mapper per identifying table to locate all identifiers, and then a single reduce job [IdentityReducer](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/identity/IdentityReducer.java) to take the redundant identity information (grouped by the data set's main identifier) and produce a single `identity_map` record per user. The mappers are [generated](CodeGeneration), and all extend a common [IdentityMapper](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/identity/IdentityMapper.java) base class.

The `IdentityMap` step is an EMR action and is implemented in Java, and so uses an instance of the [LeaseRenewalThread](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/LeaseRenewalThread.java) to ensure that the pipeline retains the identity lease throughout its run.

### Identity Scrub Hadoop
The second part of identity processing uses the new identity map information (stored by the Identity Map Hadoop step in `/phase_1/identity_map` on HDFS) to update all identifying tables with research IDs, and to remove any personally identifying information from the tables. This process is simplified by the fact that we generate a Java models per table for each phase of the pipeline so, for example, the Canvas Data `Phase0Requests` model contains a `userId` field, while the `Phase1Requests` model contains a `userIdResearchUuid` field and a constructor that copies all other `Phase0Requests` fields to their `Phase1Requests` equivalent. Thus we can use the type system to ensure that no PII leaks past the initial phases of the pipeline.

The [IdentityScrubHadoopJob](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/identity/IdentityScrubHadoopJob.java) is conceptually simpler than the Identity Map job. It runs a generated mapper per identifying table (these mappers all extend [IdentityScrubber](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/identity/IdentityScrubber.java)). Each mapper iterates over the Phase 0 versions of their table's model and converts it to a Phase 1 version, adding research IDs where necessary. There is no reduce phase; the output of the mappers is stored directly in the appropriate table's `/phase_1` directory on HDFS.

The `IdentityScrub` step is an EMR action and is implemented in Java, and so uses an instance of the [LeaseRenewalThread](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/LeaseRenewalThread.java) to ensure that the pipeline retains the identity lease throughout its run.

### Identity Post-Verify
The identity post-verify step is the complement to the pre-verifier that ran earlier (if one was defined for the current data type). As before, we will use the Canvas Data [`Phase1PostVerifier`](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_tools/src/main/java/edu/harvard/data/canvas/phase_1/Phase1PostVerifier.java) as an example.

The Canvas post-verifier uses the saved output from the pre-verifier to ensure that the transformed requests are associated with the correct users' research IDs. The process consists of a Hadoop mapper job that loads the `identity_map` data from HDFS (using the updated version stored in `/phase_1`) and then iterates over every request in the data dump. Whenever the request ID matches the ID of a request flagged as "interesting" by the pre-verifier, it uses the identity map to fetch the research ID that maps to the original Canvas Data ID of the user who made the request. It can then confirm that the updated request record has been associated with that research ID (and throw an error if it is not).

The `IdentityPostverify` step is an EMR activity. It is added to the pipeline only if the data type's `CodeManager` implementation indicates that an identity post-verifier is available. The post-verifier is implemented in Java, and so uses an instance of the [LeaseRenewalThread](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/LeaseRenewalThread.java) to ensure that the pipeline retains the identity lease throughout its run.

### Copy Identity to S3
Once the new identity map has been calculated, we are ready to write it back on Redshift. In order to load to Redshift, the data must be stored on S3, so we first move it from its current location on HDFS.

The `CopyIdentityToS3` step is a shell activity that runs on the EMR head node. It uses the `s3-dist-cp` command to use the entire cluster to quickly copy data to S3. The actual command is generated when the pipeline is created, but follows the form:
```bash
s3-dist-cp --src=hdfs:///phase_1/identity_map --dest=s3://<working_dir>/redshift_staging/identity_map --outputCodec=gzip
```

### After Copy Identity to S3 Lease Refresh
Since the previous step was a shell activity, we could not inject periodic lease refresh operations. Due to the small amount of data being transferred it is highly unlikely that this lease renewal will ever fail, but if it does it will terminate the pipeline.

The `AfterCopyIdentityToHdfsIdentityLeaseRefresh` step is a shell activity that uses the same [`RenewLeaseTask`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/RenewLeaseTask.java) as before.

### Load Identity to Redshift
Having guaranteed that we currently hold the identity lease (and have done since the start of the identity phase), we can now write our results back to the Redshift `pii.identity_map` table. The `LoadIdentityToRedshift` step is an SQL step that uses a script generated during the EMR startup's code generation phase and stored on S3. 

The script does an incremental update of the `pii.identity_map` table. We need to update the table incrementally since our identity mapping process does not guarantee that all identities in the original map will be present in the output map (the output map is generated based on the input data; if a user does not appear in that day's dump then they will not have a record).

### Identity Lease Release
Having updated the Redshift database, we no longer need to hold the identity lease, and so can release it to allow another pipeline to proceed into the identity phase. This is an optimization; the lease would expire within an hour and another pipeline could continue.

The `IdentityLeaseRelease` step is a shell activity that runs the [`ReleaseLeaseTask`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/ReleaseLeaseTask.java) on the EMR master node.

### Phase 1 Move Unmodified Files
Any tables that contained personally-identifying information have now been processed, and have two versions on HDFS (the original is stored in `/phase_0` and the transformed versions are stored in `/phase_1`). Those tables that did not have identifying information are stored only in `/phase_0`. As a final step in Phase 1, we move those unmodified tables from `/phase_0` to `phase_1`. This way we know that all of the data that we need for Phase 2 will be available in the `/phase_1` directory, regardless of whether it was modified by phase 1 or not.

The `Phase1MoveUnmodifiedFiles` step is a shell activity that runs on the EMR head node. It uses a generated script that contains a line for each unmodified table in the form:

```bash
hadoop fs -test -d /phase_0/<table> && hadoop fs -mv /phase_0/<table> /phase_1/<table>
```

[Next: Phase 2 - Full Text and Custom Processing](Phase2)