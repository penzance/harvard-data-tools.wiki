[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/Logging.png|alt=Logging]]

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