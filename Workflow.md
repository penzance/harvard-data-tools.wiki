All data processed by the Harvard Data Tools service follows the same overall workflow, as shown below. While the diagram focuses on a Canvas Data workflow, the majority of code that operates over data is common, with reasonably-small extensions that implement dataset-specific behavior.
 
[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/AWSServices.png|alt=AWS Services]]

All operations are performed on AWS cloud compute resources. On this page we first describe the general runtime environment, and then outline the specific steps that the platform takes when processing data.

# AWS Infrastructure
We use a number of different services to orchestrate the extraction, transformation and loading of data. Infrastructure 
can be separated into two types:
* **Persistent** AWS resources are permanently available, and may contain long-term state. This includes databases and disk storage, but also logical resources such as message queues and access roles.
* **Transient** AWS resources are created on demand, and are automatically scaled to the appropriate capacity. Transient resources are generally backed by EC2 instances and include compute clusters and orchestration tools.

## Persistent Resources
### Redshift
The major persistent data store in the system is a Redshift database, where all data is eventually directed. The Harvard Data Tools infrastructure is designed to run with a single Redshift cluster, although that cluster may host more than one database (such as for test and development). See [Redshift](Redshift) for more information on the cluster and database design.

### S3
The data tools use several S3 buckets for different tasks:
* The **Archive Bucket** contains all data that has been downloaded to the system. This historical copy allows us to recreate the state of the Redshift database should it somehow become corrupted.
* The **Working Bucket** contains temporary data required by a single run. This includes generated code, intermediate data and tables staged for upload to Redshift.


Bootstrap
Code Generation
Phase 0
Pipeline Setup
Pipeline Run
Redshift Load
