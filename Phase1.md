The identity management phase of the data pipeline is the most complex part of the processing. The basic premise is that we don't want the data sets that we produce through the data platform to automatically contain personally identifiable information (PII) such as names, e-mail addresses or keys into external data sets (such as student IDs or Canvas identifiers). While we don't aim to completely de-identify the data, we want to make it harder to casually identify individuals without the appropriate permissions.

This is complicated by the fact that we need to maintain some concept of identity for the data sets to make sense; a user ID may be the foreign key that links two tables together, so without it the two tables could be meaningless. Thus, we need to maintain a single reliable identifier for a given user, just one without any semantic meaning.

 <p>
 Additionally, we must maintain identity relationships between data sets. Just
as user identifiers are necessary when joining tables within a data set, it is important that we be able to join disparate data sets that share a common user identifier, even though we do not want to reveal the true value of that identifier for any individual user.

A final requirement is that, although identities should be obscured in the general case, we must maintain the ability to re-identify users if necessary. The process by which a researcher is authorized to see real user identities is outside the scope of the system, but there are legitimate cases where a researcher may wish to join the data produced by this system with some external data source.

[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/PipelineIdentity.png|alt=PipelineIdentity]]

### Identity Lease Acquire
https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/AcquireLeaseTask.java
### Unload Identity

### After Unload Identity Lease Refresh
https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/RenewLeaseTask.java

### Copy Identity To HDFS
### After Copy Identity To HDFS Identity Lease Refresh
https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/leases/RenewLeaseTask.java

### Identity Pre-Verify

https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_tools/src/main/java/edu/harvard/data/canvas/phase_1/Phase1PreVerifier.java

https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_tools/src/main/java/edu/harvard/data/canvas/phase_1/PreVerifyRequestsJob

### Identity Map Hadoop


### Identity Scrub Hadoop
### Identity Post-Verify
### Copy Identity to S3
### After Copy Identity to S3 Lease Refresh
### Load Identity to Redshift
### Identity Lease Release
### Phase 1 Move Unmodified Files

[Next: Phase 2 - Full Text and Custom Processing](Phase2)