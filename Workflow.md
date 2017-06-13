The data workflow refers to the various tasks that run in order to download, transform and store a given unit of data to the Redshift database. The workflow executes entirely on AWS infrastructure - this page assumes that readers are familiar with the [Infrastructure](infrastructure) page.

For consistency, the following definitions will be used on this page:
* A **data type** refers to the general source of data (such as Canvas Data, Matterhorn data, etc).
* A **data set** refers to a particular system that generated some data (such as the HUIT-administered Canvas instance, or the HMS Canvas instance).
* A **data dump** is a single group of data tables from a given data set. Canvas Data dumps are referred to either by dump ID (an opaque UUID) or by sequence number (a monotonically-increasing index). Matterhorn dumps are referred to by timestamp.
* A **run** is a complete execution of the data processing steps, including downloading, verifying, transformation and storage.

# Bootstrapping
Bootstrapping is the process by which a run begins, and is customized to each data type. It is specified using a Lambda function, and is triggered by a mechanism that makes sense for the data set in question.

For convenience, bootstrap functions may extend the abstract [Phase0Bootstrap](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/pipeline/Phase0Bootstrap.java) class. This is not required, although doing so saves considerable work (since the bootstrap function is expected to store certain data in DynamoDB and initiate a Phase 0 EC2 instance with an appropriate boot script).
## Canvas Data Bootstrap
The Canvas Data bootstrap function is defined in the [CanvasPhase0Bootstrap](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_client/src/main/java/edu/harvard/data/canvas/CanvasPhase0Bootstrap.java) class. It takes a set of JSON-formatted parameters that are parsed to a [BootstrapParameters](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_client/src/main/java/edu/harvard/data/canvas/BootstrapParameters.java) object, and which specify the run. 

In the base case (where the JSON parameters specify a configuration path but no other requirements), the code uses the Canvas Data API to determine which dumps are available, and checks the records in the DynamoDB table specified by the `dump_info_dynamo_table` config setting to determine which (if any) dump needs to be downloaded. 

Assuming that a dump needs to be saved, the bootstrap function then determines the infrastructure capacity needed to process the data. For Canvas Data there are two sets of infrastructure configuration files:
* `tiny_phase_0.properties` and `tiny_emr.properties` used in the majority of cases;
* `large_phase_0.properties` and `large_emr.properties` used for [megadumps](Megadumps).

## Matterhorn Bootstrap
The [Matterhorn Bootstrap function](https://github.com/penzance/harvard-data-tools/blob/master/java/matterhorn_data_client/src/main/java/edu/harvard/data/matterhorn/MatterhornPhase0Bootstrap.java) is far simpler than that needed for Canvas Data, and can serve as a template for any new bootstrap functions. Determining whether new data is available just involves checking whether any files exist in the S3 bucket specified by the `dropbox_bucket` config setting. A run of the Matterhorn pipeline will process all data in that bucket.

In addition, since the daily Matterhorn data dump is far more modest than that of the Canvas Data it is only ever necessary to use the `tiny_phase_0.properties` and `tiny_emr.properties` configuration settings. 

## DynamoDB Configuration
Part of the requirement for Phase 0 (which is fulfilled by the [Phase0Bootstrap](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/pipeline/Phase0Bootstrap.java) superclass) is to create a DynamoDB record for the run. The DynamoDB table name is specified by the `pipeline_dynamo_table` config setting, and requires the following keys:
* run_id: A unique identifier for the data processing run.
* bootstrap_log_stream: The CloudWatch stream where bootstrap logs were written.
* bootstrap_log_group: The CloudWatch group where bootstrap logs were written.
* run_start: The timestamp at which the run was initiated.
* status: The current processing status. Should be set to `"ProvisioningPhase0"`.
* config: The complete [configuration path string](https://github.com/penzance/harvard-data-tools/wiki/Configuration), including the infrastructure config files.
* working_directory: The S3 location where intermediate files and code will be stored.

## Phase 0 Setup
The final part of the bootstrap process is kicking off the Phase 0 EC2 job. Technically, the mechanism used to run the Phase 0 code is up to the bootstrap script implementation, but bootstrap functions that derive from the base `Phase0Bootstrap` class automatically handle this step by bidding for an EC2 instance and providing a startup script that configures and triggers the Phase 0 code.

For simplicity, we will assume that this mechanism is used for the remainder of the document. 

# Phase 0
Phase 0 is the initial step that acquires a data dump from some external source, verifies its structure and content, and formats it in a manner that is useful to the rest of the run. All Phase 0 operations are executed on the EC2 instance provisioned at the end of the Bootstrap step.

Some parts of Phase 0 are specific to the data type being processed (the download and verification steps), while others are generic (the code generation and pipeline setup steps). 

## Phase 0 Startup Script
The complete set of operations for the Phase 0 EC2 instance are controlled by a startup script provided as part of the EC2 instance provisioning step performed during bootstrap. The script is broken into two parts: a set of environment variables defined in the bootstrap code, and a standard Bash script template that uses those environment variables to run Phase 0 in a data set agnostic way. The Phase 0 startup script can be found at [`/bootstrap_scripts/phase-0-bootstrap.sh`](https://github.com/penzance/harvard-data-tools/blob/master/bootstrap_scripts/phase-0-bootstrap.sh)

The required environment variables are:
* `RUN_ID`: The unique identifier for the run. This must match the `run_id` stored in DynamoDB by the Phase 0 bootstrap script.
* `DATA_SET_ID`: An identifier of the specific data dump being processed. The meaning of this field vary between data types. 
* `DATA_SCHEMA_VERSION`: The version of the schema that should be used to process and validate the data. The meaning of this field vary between data types. 
* `GIT_BRANCH`: The branch of this repository from which code should be pulled.
* `HARVARD_DATA_TOOLS_BASE`: A directory on the EC2 instance to which this repository will be cloned.
* `GENERATOR`: A python script that triggers code generation for the data type. Examples include [`/python/canvas_generate_tools.py`](https://github.com/penzance/harvard-data-tools/blob/master/python/canvas_generate_tools.py) and [`/python/matterhorn_generate_tools.py`](https://github.com/penzance/harvard-data-tools/blob/master/python/matterhorn_generate_tools.py)
* `CONFIG_PATHS`: The [configuration path string](https://github.com/penzance/harvard-data-tools/wiki/Configuration) for the run.
* `HARVARD_DATA_GENERATED_OUTPUT`: A directory on the EC2 instance where generated code can be stored.
* `PHASE_0_THREADS`: The number of threads to use for the Phase0 JVM instance.
* `PHASE_0_HEAP_SIZE`: The size of heap to use for the Phase0 JVM instance. This value should be formatted in order to pass to the [`-Xmx` parameter of a standard JVM](https://docs.oracle.com/cd/E19900-01/819-4742/abeik/index.html).
* `PHASE_0_CLASS`: The class containing the `main` method for Phase 0.
* `SERVER_TIMEZONE`: The timezone in which the data was generated. This is used to normalize timestamps across data dumps.
* `CODE_MANAGER_CLASS`: The Java class that implements the abstract [`CodeManager`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/CodeManager.java) class for this data type.
* `CREATE_PIPELINE`: Boolean flag to determine whether the Data Pipeline should run after the Phase 0 code has finished. A value of "1" means that the pipeline will run, and "0" means that it will not. The behavior for any other value is undefined.
* `MAVEN_REPO_CACHE`: (Optional). An S3 location that contains a `.tgz` archive of a populated `~/.m2` directory. Since downloading the full set of dependencies for the code base can take some time, providing an existing copy of the files can serve as a useful optimization, particularly during development.

## Code Generation
The first major step in the Phase 0 setup script is to build the tool suite and to generate the SDK that will be used to parse and verify the data dump. The dependencies between projects is shown below:

[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/ProjectDependencies.png|alt=ProjectDependencies]]

The code generation process is controlled by the script passed to the setup script as the `$GENERATOR` parameter, and generally uses the following algorithm:
* Build the [`pipeline-complete`](https://github.com/penzance/harvard-data-tools/tree/master/java/pipeline_complete_lambda) lambda function, which is a dependency for the `data-client`.
* Build the [`data-client`](https://github.com/penzance/harvard-data-tools/tree/master/java/data_client), which contains the majority of the library code needed by the system.
* Build the data type specific client code, which includes the code generator. At present, this is one of [`canvas_data_client`](https://github.com/penzance/harvard-data-tools/tree/master/java/canvas_data_client) or [`matterhorn_data_client`](https://github.com/penzance/harvard-data-tools/tree/master/java/matterhorn_data_client)
* Now that the code generator has been built, we can run the generator to generate the SDK and other tools. The newly-generated code is stored in the location passed in by the `$HARVARD_DATA_GENERATED_OUTPUT` environment variable.
* Build the newly-generated code, using the Maven `pom.xml` file that is generated alongside the Java code.
* Finally, build the data type specific tools code (which depends both on the client and on the generated code). The data tools code contains the majority of the data type specific code excluding the code generator, and is currently one of [`canvas_data_tools`](https://github.com/penzance/harvard-data-tools/tree/master/java/canvas_data_tools) or [`matterhorn_data_tools`](https://github.com/penzance/harvard-data-tools/tree/master/java/matterhorn_data_tools)

## Phase 0 Code
The implementation of Phase 0 varies with the data type; we currently have implementations for Canvas Data and Matterhorn. As with the Phase 0 Bootstrap script, is is recommended but not required that Phase 0 implementations extend a common abstract class [`Phase0`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/Phase0.java). This class takes care of many of the housekeeping operations and ensures that any custom code will fit cleanly into the data run.

The Phase 0 process has two required outputs:
* A set of relational data files written in a recognizable format (such as tab-delimited files) to some location in S3.
* A JSON file written to S3 that contains an index of the data files. This JSON file must conform to the format specified by the [InputTableIndex](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/pipeline/InputTableIndex.java) class.

## Canvas Phase 0
The [`CanvasPhase0`](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_tools/src/main/java/edu/harvard/data/canvas/CanvasPhase0.java) class extends the common [`Phase0`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/Phase0.java) base class, and is responsible for downloading and verifying an individual Canvas Data dump. It includes the following steps:
* Parse the `$DATA_SET_ID` parameter that was passed in through the Phase 0 startup script to determine what data dump is to be processed.
* Check whether the dump has already been downloaded and verified, using the DynamoDB table specified by the `dump_info_dynamo_table` config setting. If it has already been verified correctly, there is no need to download it again.
* If it has not yet been downloaded and verified, use the Canvas Data API to download the dump to the archival S3 location specified by the `archive_bucket` config setting.
* Check that the schema version for the dump is in the set of acceptable schemas. The allowable schema versions are listed in the `checkSchema()` method of [`CanvasPhase0`](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_tools/src/main/java/edu/harvard/data/canvas/CanvasPhase0.java). While this step could have been performed before downloading the data, doing it in this order ensures that the data dump has been saved in case it expires before the schema set has been updated.
* Verify the data dump. This involves reading each data file and parsing it using the Java SDK models generated by the code generator. By parsing the data, we detect errors such as incorrectly-typed values or invalid entries in enum fields. We then format each record as a text string (using the original formatting rules for the Canvas Data type) and run a string comparison between the original record and the formatted string (with minor modifications, such as stripping the trailing `.0` values that are an artifact of the Java timestamp formatter). If we are able to produce a formatted string that is identical to the original, we can be confident that we have accurately parsed and understood the data.

## Matterhorn Phase 0
The [`MatterhornPhase0`](https://github.com/penzance/harvard-data-tools/blob/master/java/matterhorn_data_tools/src/main/java/edu/harvard/data/matterhorn/MatterhornPhase0.java) operation takes a different approach to the Canvas Phase 0, although it is structured in the same way (extending the `Phase0` abstract class). Each day's Matterhorn data is written to a specialized S3 bucket (identified by the `dropbox_bucket` configuration setting), and is formatted as a file containing many JSON objects. Each JSON object represents an event in the system, and includes various additional fields such as the Geo-IP data for the requestor, and information on the video being viewed.

During Phase 0, we parse and flatten out the various JSON objects and convert them into relational SQL tables; one each for events, videos and GeoIp data. The verification step of the Matterhorn Phase 0 remains to be implemented.

## Pipeline Setup
https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/pipeline/DataPipelineSetup.java
## Phase 0 Termination
* May end the run if downloadOnly was set.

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