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

For simplicity, we will assume that this mechanism is used for this documentation.

[Next: Phase 0](Phase0)