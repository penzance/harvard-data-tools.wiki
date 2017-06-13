The data workflow refers to the various tasks that run in order to download, transform and store a given unit of data to the Redshift database. The workflow executes entirely on AWS infrastructure - these pages assumes that readers are familiar with the [Infrastructure](infrastructure) page.

For consistency, the following definitions will be used on these pages:
* A **data type** refers to the general source of data (such as Canvas Data, Matterhorn data, etc).
* A **data set** refers to a particular system that generated some data (such as the HUIT-administered Canvas instance, or the HMS Canvas instance).
* A **data dump** is a single group of data tables from a given data set. Canvas Data dumps are referred to either by dump ID (an opaque UUID) or by sequence number (a monotonically-increasing index). Matterhorn dumps are referred to by timestamp.
* A **run** is a complete execution of the data processing steps, including downloading, verifying, transformation and storage.


# Data Pipeline
The data pipeline is made up of a series of coordinated operations, defined during the pipeline setup step at the end of Phase 0. The tasks run on an EMR cluster that is created for the duration of the data pipeline steps.

The data pipeline differs from Phase 0 in that all operations are specified generically, rather than targeted to a particular data type. Any data type specific details (such as table structure, field semantics and so on) are executed using generated code that is derived from the set of schemas associated with that data type. For more information on data type schemas, see [Schemas](Schemas).
## Startup Operations
### Code Generation
### Pipeline Startup
https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/pipeline/PipelineStartup.java### Copy Generated Code
### Copy Data to HDFS
### Setup Complete Barrier


## Identity Processing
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
## Phase 2
### Create Phase 2 Hive Tables
### Copy Full Text
### Phase 2 Hadoop Admin Request Job
### Phase 2 Hadoop Request Job
### Phase 3 Move Unmodified Files
## Phase 3
### Phase 3 Hadoop Sessions Job
### Phase 3 Move Unmodified Files
## Loading Data to Redshift
### Copy All Tables to S3
### Load All Tables to Redshift

# Run Termination
## Successful Termination
## Failed Termination