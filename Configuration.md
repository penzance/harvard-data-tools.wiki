The data pipeline is a large and complex system with many configurable settings. In order to isolate the configuration from the code, we have a single standardized mechanism to store all configuration settings in Java [`.property`](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html) files on S3. We break up the properties by category to make the files more maintainable, and to allow for different settings for different data sources.

Throughout the system, references to property files are passed in a pipe-delimited format. Thus, any part of the system may receive a command-line argument of the format:
```
s3://bucket/dev/secure.properties|s3://bucket/dev/canvas.properties|s3://bucket/infrastructure/large_emr.properties
```
and parse the contents to find the complete set of configuration settings for the data pipeline run.

The base class for configuration settings is [`DataConfig`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/DataConfig.java), and each data source provides a customized set of extensions (such as [`CanvasDataConfig`](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_client/src/main/java/edu/harvard/data/canvas/CanvasDataConfig.java) or [`MatterhornDataConfig`](https://github.com/penzance/harvard-data-tools/blob/master/java/matterhorn_data_client/src/main/java/edu/harvard/data/matterhorn/MatterhornDataConfig.java)). These extensions allow for dataset-specific configuration settings to be added in a modular way. In cases where multiple files contain the same key, the file specified later in the config string will overwrite the setting from an earlier file.

The following sections describe the files that we use for Harvard's deployment of the data system. The way that the settings are split between files is largely a matter of preference, so long as all necessary settings are available in the complete set of property files. We maintain separate configuration files for our production and dev environments, allowing us to switch between environments when launching a run simply by modifying the config string that we pass to the bootstrap lambda function.

## Common Properties
The `secure.properties` file contains the majority of standard settings for our system. Note that this file contains passwords and secret keys, and so must be stored in a bucket with limited access.
```properties
git_tag_or_branch=master

data_pipeline_role=iam-role
data_pipeline_resource_role_arn=iam-role-arn
data_pipeline_creator_role_arn=iam-role-arn
subnet_id=vpc-subnet-id

datasets_dynamo_table=dynamo-table
pipeline_dynamo_table=dynamo-table
lease_dynamo_table=dynamo-table
identity_lease=lease-id
identity_lease_length_seconds=3600

log_bucket=s3-bucket
code_bucket=s3-bucket
working_bucket=s3-bucket
report_bucket=s3-bucket
full_text_bucket=s3-bucket
scratch_dir=/dev/shm/hdt
hdt_monitor_url=https://hdt_monitor.example.com

redshift_cluster=redshift-cluster-id
redshift_server=redshift-cluster-url
redshift_database=database-name
redshift_port=port
redshift_user_name=database-user
redshift_password=database-password

aws_key_id=key-id
aws_secret_key=secret-key

failure_sns_arn=sns-arn
success_sns_arn=sns-arn
completion_sns_arn=sns-arn

emr_release_label=emr-4.5.0
emr_maximum_retries=2

phase_0_ami=ami-a4827dc9
phase_0_security_group=security-group-id

identity_oracle_server=db.example.com
identity_oracle_port=port
identity_oracle_sid=db-sid
identity_oracle_user_name=db-user
identity_oracle_password=db-password
identity_oracle_schema=db-schema
identity_oracle_view=db-view
```
## Dataset-Specific Properties
We maintain a separate properties file per dataset, where the properties file is named after the dataset type. There is some overlap between the keys in the dataset config files, since some properties are fixed for all runs of a particular data set. This is acceptable, since there will never be more than one dataset-specific property file used for a given run.

### `canvas.properties`
```properties
data_source=Canvas
dataset_name=huit_canvas
canvas_data_api_key=canvas-data-api-key
canvas_data_api_secret=canvas-data-api-secret
canvas_data_host=canvas-data.example.com
dump_info_dynamo_table=dynamo-table
table_info_dynamo_table=dynamo-table
main_identifier=CanvasDataID
server_timezone=UTC
pipeline_format=decompressed_canvas
archive_bucket=s3-bucket
archive_path=canvas/dumps
```

### `matterhorn.properties`
```properties
data_source=Matterhorn
dataset_name=dce_matterhorn
main_identifier=HUID
dropbox_bucket=s3-bucket
server_timezone=UTC
pipeline_format=decompressed_internal
archive_bucket=s3-bucket
archive_path=/
scratch_dir=/tmp/data
```

## Infrastructure Properties
The final set of property files represent AWS hardware configurations, including authorized bid prices for EC2 instances. Generally it is the responsibility of the dataset-specific bootstrap lambda function to determine which hardware configuration to use for a particular pipeline run (for example, the Canvas bootstrap lambda defaults to use the small infrastructure versions unless it detects a [megadump](Megadumps), in which case it will scale up to use the large version). The bootstrap function simply appends the necessary infrastructure configuration to the config string before passing it on to subsequent parts of the pipeline.

The following are example infrastructure files; they may not be appropriate for all deployments, and are likely to change over time:
### `tiny_phase_0.properties`
```properties
phase_0_terminate_after=4 Hours
phase_0_instance_type=m3.xlarge
phase_0_bid_price=bid-price
phase_0_threads=1
phase_0_heap_size=12G
phase_0_availability_zone_group=us-east-1e
```
### `tiny_emr.properties`
```properties
emr_terminate_after=4 Hours
emr_availability_zone_group=us-east-1e

emr_master_instance_type=m3.xlarge
emr_master_bid_price=bid-price

emr_core_instance_type=m3.xlarge
emr_core_instance_count=0
emr_core_bid_price=bid-price

emr_task_instance_type=m3.xlarge
emr_task_instance_count=0
emr_task_bid_price=bid-price
```
### `large_phase_0.properties`
```properties
phase_0_terminate_after=4 Hours
phase_0_instance_type=i2.8xlarge
phase_0_bid_price=bid-price
phase_0_threads=64
phase_0_heap_size=32G
phase_0_availability_zone_group=us-east-1b
```
### `large_emr.properties`
```properties
emr_terminate_after=8 Hours
emr_availability_zone_group=us-east-1e

emr_master_instance_type=i2.8xlarge
emr_master_bid_price=bid-price

emr_core_instance_type=i2.8xlarge
emr_core_bid_price=bid-price
emr_core_instance_count=2

emr_task_instance_type=m3.xlarge
emr_task_instance_count=20
emr_task_bid_price=bid-price
```
