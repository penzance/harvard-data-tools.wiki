The data pipeline is made up of a series of coordinated operations, defined during the pipeline setup step at the end of Phase 0. The tasks run on an EMR cluster that is created for the duration of the data pipeline steps.

The data pipeline differs from Phase 0 in that all operations are specified generically, rather than targeted to a particular data type. Any data type specific details (such as table structure, field semantics and so on) are executed using generated code that is derived from the set of schemas associated with that data type. For more information on data type schemas, see [Schemas](Schemas).

### Code Generation
### Pipeline Startup
https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/pipeline/PipelineStartup.java
### Copy Generated Code
### Copy Data to HDFS
### Setup Complete Barrier

[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/PipelineSetup.png|alt=PipelineSetup]]

[Next: Phase 1 - Identity Management](Phase1-Identity)