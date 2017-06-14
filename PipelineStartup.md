The data pipeline is made up of a series of coordinated operations, defined during the pipeline setup step at the end of Phase 0. The tasks run on an EMR cluster that is created for the duration of the data pipeline steps.

All steps in the pipeline are configured to cascade on failure (i.e. if one step fails, all tasks that depend on that step will also fail). In addition, every step in the Data Pipeline has a failure action associated with it. Should a step fail, a message will be sent over SNS that triggers a cleanup operation and notifies the operator of failure.

The data pipeline differs from Phase 0 in that all operations are specified generically, rather than targeted to a particular data type. Any data type specific details (such as table structure, field semantics and so on) are executed using generated code that is derived from the set of schemas associated with that data type. For more information on data type schemas, see [Schemas](Schemas).

On creation, each machine on the EMR cluster runs a [startup script](https://github.com/penzance/harvard-data-tools/blob/master/bootstrap_scripts/emr_bootstrap.sh) that we provide. Unlike in the EC2 case, we don't pass the startup script over the API; it must be stored on S3 (the difference is driven by the designs of the EC2 and Data Pipeline APIs, and is out of our control). The bootstrap script must be stored at an S3 location determined by the system's [config settings](Configuration), using the following pattern: `s3://<code_bucket>/<git_tag_or_branch>/emr_bootstrap.sh`

The steps and dependencies for the pipeline startup phase are shown below:
[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/PipelineSetup.png|alt=PipelineSetup]]

### Code Generation
As in the Phase 0 EC2 instance, we download, generate and build a full set of libraries tailored to the data run. We re-run code generation rather than using a cached copy of the code generated during Phase 0 because the data pipeline requires additional generated files that are created using data derived from the Phase 0 file index. For example, the Redshift Load script contains different SQL depending on whether a table is present in the data set, is partial or complete, and so on.

See [CodeGeneration](CodeGeneration) for more information on the code generation process.

### Pipeline Startup
The [`PipelineStartup`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/pipeline/PipelineStartup.java) class implements a small application that performs bookkeeping tasks before the pipeline gets underway:
* Updating the status of the run in DynamoDB to indicate that the pipeline was successfully created.
* Logging various identifiers in DynamoDB to allow the [HDT Monitor](HDTMonitor) application to provide direct links to infrastructure pages.

### Copy Generated Code
Many of the data pipeline steps that will follow startup will rely on generated code. In many cases, the steps require that the generated files are available on S3 rather than simply on the local disks of the EMR cluster machines. This step copies all generated code to the working directory on S3 so that later steps will have a standard location to find files.

The `CopyGeneratedCode` step is a shell activity that uses the AWS command-line interface to copy files. 

### Copy Data to HDFS
Before any data can be operated on by the Hadoop cluster, it must be present on the distributed [Hadoop File System (HDFS)](https://hadoop.apache.org/docs/r1.2.1/hdfs_design.html) that is implemented on the EMR cluster. Rather than loading data on-demand from S3 to HDFS, we use a single operation to copy the entire output of Phase 0 to the cluster. Not only does this simplify later steps by ensuring that the data is immediately available, but it also lets us fail quickly if we have incorrectly sized our cluster and don't have enough HDFS space for the data.

All incoming data is loaded into HDFS in the `/phase_0` directory, with files stored in a sub-directory per table. The data in this location is understood to be the state of the data as it exists at the end of phase 0; later steps will output to their own directories (so the output of phase 1 will be stored in `/phase_1`, and so on).

The `CopyDataToHdfs` step is a shell activity that uses the EMR-specific `s3-dist-cp` command to parallelize the copy operation across the EMR cluster. The files to be copied are specified by the generated `s3_to_hdfs_manifest.gz` file (accessed via the EMR master node's file system, allowing this step to run in parallel with the `CopyGeneratedCode` step).

### Setup Complete Barrier
Once all three actions are complete, we are ready to move on to the Phase 1 identity management work. To ensure that all three tasks complete before moving on, and to simplify the generation of the pipeline, we insert a dummy task who's only purpose is to wait for the previous tasks to complete (the task itself is a shell activity that executes an `ls` command). Thus when the `SetupCompleteBarrier` task has completed the Phase 1 steps can begin.

[Next: Phase 1 - Identity Management](Phase1)