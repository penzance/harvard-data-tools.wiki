We use Amazon's [Lambda](https://aws.amazon.com/lambda/) server-free compute service to run various short-lived jobs. Lambda has a couple of advantages for us: it gives a very low-overhead way to analyze incoming data at a high level, and decide what infrastructure we will need to process it fully, and it can be triggered by various mechanisms (including the AWS console or [SNS](https://aws.amazon.com/sns/) messaging service) which lets us tie it into the rest of our infrastructure.

The Lambda functions are written in Java, and uploaded as complete Jar files. This poses a few issues:
* Jar files tend to be larger than equivalent Python or Node scripts, so we need to be careful not to exceed the 50Mb code size limit. In practice, this means that our lambda functions can't use the full data-tools project (since by default it pulls too many external dependencies into the Jar file).
* Updating the code requires that the Jar be uploaded to S3 first and then registered with Lambda, using the process that the Lambda console recommends for code bundles over 10Mb.

# Canvas Bootstrap
The Canvas bootstrap lambda function initiates the download, verification and processing of a Canvas data dump. It accepts a JSON document as parameters, with the following options:
* `configPathString`: A pipe-delimited list of config files (see [Configuration](Configuration) for details).
* `downloadOnly`: Don’t kick off a full processing pipeline, just download and verify the dump. This is useful when catching up on a backlog of dumps.
* `dumpSequence`: Specify which dump you would like to process. This is useful when re-running a specific pipeline after fixing an error.
* `table`: Process data only for a particular table. This is rarely used, but can allow you to construct your own [megadump](Megadumps) by specifying `"requests"`.

The [Canvas Bootstrap function](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_client/src/main/java/edu/harvard/data/canvas/CanvasPhase0Bootstrap.java) does a couple of things:
1. Iterate through the available dumps (provided by the Canvas Data API) and determine which ones have not yet been downloaded. We maintain a record of downloaded dumps in DynamoDB to avoid downloading and verifying the same dump more than once.
2. If there is a new dump to download, calculate the size of the infrastructure required. This involves checking for a megadump, based on whether the request table is partial or not.
3. Create any working S3 locations and configuration records for the pipeline.
4. Use the AWS EC2 API to spot bid on the instance needed to run the Phase 0 code (i.e. the download and verify steps).

The bootstrap function terminates after submitting the spot bid request, but before waiting to determine whether it was granted. Since granting a spot request may take some time, there's no guarantee that we wouldn't exceed the 5 minute timeout for a lambda function. The boot script for the Phase 0 machine reads the configuration details written by the bootstrap lambda function in order to download and verify the correct dump.

# Pipeline Cleanup
At the time when the Harvard Data Tools infrastructure was designed, the data pipeline's success and error handling was limited to notifications; we could send a notification of success or failure, but we could not run arbitrary code to clean up resources or to capture debug information for errors. To get around this, we use the notification feature on the pipeline to create an SNS message which in turn triggers a [pipeline cleanup Lambda](https://github.com/penzance/harvard-data-tools/tree/master/java/pipeline_complete_lambda) function.

The cleanup lambda takes a JSON document that is custom-generated for each step of the pipeline, detailing some information about the run (such as the run ID, the data source type and so on). It combines this information with ongoing logging in DynamoDB to reconstruct the final state of the run. In the case where the lambda was triggered by pipeline success (i.e. that the last regular pipeline step completed successfully) this is simple; the lambda code just constructs a basic report of the run and sends an SNS notification to the success topic. If the pipeline failed, the cleanup code does some additional work:
1. Fetches information on all the steps configured for the pipeline (this is dynamically generated for each pipeline run - see [PipelineSetup](PipelineSetup) for details).
2. Re-order the steps by execution timestamp to simplify reporting.
3. Find the step that failed, and compute the location of all its logs
4. Output a report to S3. This can be read by an operator or, more commonly, by the [HDT Monitor application](HDTMonitor).
5. Send a notification to the failure SNS topic.