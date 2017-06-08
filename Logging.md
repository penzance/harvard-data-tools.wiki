Maintaining a system that runs on the AWS data pipeline is complicated by the various services' logging behaviors. Where possible we have tried to gather logs into a small number of locations, allowing easier access, but this is not perfect and there are times when it is necessary to dig through the infrastructure to track down logs.

It is strongly recommended that a deployment of the Harvard Data Tools include an instance of the [hdt-monitor Django app](HDTMonitor), since it interfaces with the AWS APIs to pull together as much logging information as possible into a single screen.

## CloudWatch Logs
The majority of custom infrastructure in the Harvard Data Tools platform is designed to send logging data to CloudWatch. The log files generated for the various steps are shown below:
[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/Logging.png|alt=Logging]]

## Data Pipeline Logs
There are two main locations for logging data in the data pipeline steps: the data pipeline console page, and the EMR cluster console page. When a pipeline failure occurs, the best place to start debugging is the data pipeline console, since this lets the operator zoom in on the step that failed. However the logging information is presented in a more digestible format by the EMR cluster page (under the Steps tab). Through a combination of these two pages it is often possible to track down errors.

## HDFS Logs
There are some logs that don't get transferred off the Hadoop cluster once the instances are terminated; to inspect them you have to SSH into the master node itself and access them from the HDFS file system. These logs are rarely necessary (they contain the standard output of the Hadoop workers), but can be very useful when debugging individual Hadoop jobs. To access the logs, you need to SSH into a running EMR master node:
```bash
ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no hadoop@<master_node_ip>
```
and then execute the following:
```bash
  hadoop fs -get /var/log/hadoop-yarn/apps/hadoop/logs
```
This will copy the logs directory from HDFS to the local filesystem, where you can examine the contents. The naming of the logs is extremely instance-dependent, following an <application_id>/<worker_node> naming scheme.