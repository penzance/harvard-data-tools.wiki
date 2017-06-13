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
The final action performed by the phase 0 setup script is to generate and activate the data pipeline that will perform all remaining data processing. The pipeline creation is conditional on the `$CREATE_PIPELINE` environment variable; the pipeline will only be created if this variable is set to `1`. Skipping pipeline creation means that a given data dump will be downloaded and verified, but not processed and stored to Redshift. This can be useful either for testing Phase 0 or for downloading and verifying a large number of dumps, for example to catch up with a backlog of data, before running the pipeline only on the latest data.

See [PipelineSetup](PipelineSetup) for more information on the pipeline setup phase.