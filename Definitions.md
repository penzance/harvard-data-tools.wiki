The data workflow refers to the various tasks that run in order to download, transform and store a given unit of data to the Redshift database. The workflow executes entirely on AWS infrastructure - these pages assumes that readers are familiar with the [Infrastructure](infrastructure) page.

For consistency, the following definitions will be used on these pages:
* A **data type** refers to the general source of data (such as Canvas Data, Matterhorn data, etc).
* A **data set** refers to a particular system that generated some data (such as the HUIT-administered Canvas instance, or the HMS Canvas instance).
* A **data dump** is a single group of data tables from a given data set. Canvas Data dumps are referred to either by dump ID (an opaque UUID) or by sequence number (a monotonically-increasing index). Matterhorn dumps are referred to by timestamp.
* A **run** is a complete execution of the data processing steps, including downloading, verifying, transformation and storage.

Each run is identified by a globally-unique run ID that is created during the Phase 0 bootstrap step and remains constant throughout the entire run. All data structures associated with the run (such as the S3 working directory or DynamoDB records) are indexed by this run ID.

[Next: Bootstrapping a run](Bootstrap)