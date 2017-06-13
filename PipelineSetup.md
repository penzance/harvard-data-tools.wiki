The Data Pipeline is the longest step in processing a data dump. It takes the verified output of [Phase0](Phase0) and applies a series of transformations to it, stripping out personally-identifying information, storing large strings to S3 and performing any other custom transformation steps before eventually storing the result to Redshift.

The steps in the data pipeline are customized to the data being processed. This happens in a number of ways:
* A given data set may have more or fewer transformation steps, depending on the Hadoop operations designed for that data set.
* A particular dump may contain a subset of all possible tables, meaning that not all operations make sense. For example, a Canvas Data dump that has no `requests` table does not need to run any request-specific Hadoop jobs.
* Some data pipeline runs (such as a Canvas Data [megadump](Megadumps)) may require additional steps before loading data to Redshift. In these cases, the final Redshift load operation may be skipped.

The final action performed by the Phase0 EC2 instance before it terminates is to use the Data Pipeline API to dynamically craft a new Data Pipeline instance for the data being processed. The code for this step can be found in the [`edu.harvard.data.pipeline`](https://github.com/penzance/harvard-data-tools/tree/master/java/data_client/src/main/java/edu/harvard/data/pipeline) package. The pipeline generator adds all necessary steps, as well as hooks to the [success or failure lambda functions](Lambda) that will trigger when the pipeline terminates.

The algorithm for setting up the pipeline is defined in the [`DataPipelineSetup`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/pipeline/DataPipelineSetup.java) class.

[Next: Data Pipeline Startup](PipelineStartup)