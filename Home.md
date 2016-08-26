## Harvard Data Tools
The Harvard Data Tools project is an extract, transform and load system which takes data multiple sources, transforms them via a multi-step process, and stores them in an Amazon Redshift database warehouse for querying and further processing by pedagogical research data scientists.

The process is designed to operate over many data sources, each of which is updated and processed (mostly) asynchronously. The data sources downloaded, normalized, transformed and enhanced, and are finally combined in Redshift. The high-level process for a single update of a single data stream is shown below:
[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/HighLevel.png|alt=HighLevel]]


## Data Sets
* [Canvas](Canvas)
* [EdX](EdX)
* [Matterhorn](Matterhorn)

## Workflow
* [Bootstrap](Bootstrap)
* [Code Generation](CodeGeneration)
* [Phase 0](Phase0)
* [Pipeline Setup](PipelineSetup)
* [Pipeline Run](DataPipeline)
* [Redshift Load](RedshiftLoad)

## Data Pipeline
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
