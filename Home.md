## Harvard Data Tools
The Harvard Data Tools project is an extract, transform and load system which takes data multiple sources, transforms them via a multi-step process, and stores them in an Amazon Redshift database warehouse for querying and further processing by pedagogical research data scientists.


## Data Sources
The project contains code to process and store data from a number of different platforms. Each data set is assigned a separate schema in Redshift, allowing multiple data sets to be generated from the same platform (for example, we can have one data set from edx.org, and another from edge.edx.org).

* [Canvas](Canvas)
* [EdX](EdX)
* [Matterhorn](Matterhorn)

## Workflow

[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/HighLevel.png|alt=HighLevel]]

The ETL process is designed to operate over many data sets, each of which is updated and processed (mostly) asynchronously. On every run, the data set is downloaded, normalized, transformed and enhanced and loaded into Redshift. 

* [Infrastructure](Infrastructure)
* [Run-level Working Data](Runs)
* [Bootstrap](Bootstrap)
* [Code Generation](CodeGeneration)
* [Phase 0](Phase0)
* [Pipeline Setup](PipelineSetup)

## Data Pipeline
[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/PipelineOverview.png|alt=PipelineOverview]]
* [Elastic Map Reduce (EMR) Setup](EMRSetup)
* [Leases](Leases)
* [Identity Management](Identity)
* [Full Text Extraction](FullText)
* [Data Transformation](Transform)
* [Storing to Redshift](RedshiftLoad)

## Code Generation
* [Data Schemas](Schemas)
* [Code Generators](CodeGenerators)

## Configuration
* [Secure Configuration](SecureConfig)
* [Dataset Configuration](DatasetConfig)
* [S3 Configuration](S3Config)
* [Lambda](Lambda)
* [DynamoDB](DynamoDB)
* [IAM](IAM)

## Code
* [Code Structure](CodeStructure)

## Redshift
* [Redshift Cluster](RedshiftCluster)
* [Redshift Layout](RedshiftLayout)
* [Redshift Users](RedshiftUsers)

## Monitoring and Administration
* [Harvard Data Tools Monitor](https://github.com/penzance/hdt_monitor)
* [Logging](Logging)

## Common Tasks
* [Add a new dataset](AddDataset)
* [Add a new Redshift user](AddUser) 
* [Process an unusually-large data dump](Megadump)
