The dependencies between projects is shown below:

[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/ProjectDependencies.png|alt=ProjectDependencies]]

The code generation process is controlled by the script passed to the setup script as the `$GENERATOR` parameter, and generally uses the following algorithm:
* Build the [`pipeline-complete`](https://github.com/penzance/harvard-data-tools/tree/master/java/pipeline_complete_lambda) lambda function, which is a dependency for the `data-client`.
* Build the [`data-client`](https://github.com/penzance/harvard-data-tools/tree/master/java/data_client), which contains the majority of the library code needed by the system.
* Build the data type specific client code, which includes the code generator. At present, this is one of [`canvas_data_client`](https://github.com/penzance/harvard-data-tools/tree/master/java/canvas_data_client) or [`matterhorn_data_client`](https://github.com/penzance/harvard-data-tools/tree/master/java/matterhorn_data_client)
* Now that the code generator has been built, we can run the generator to generate the SDK and other tools. The newly-generated code is stored in the location passed in by the `$HARVARD_DATA_GENERATED_OUTPUT` environment variable.
* Build the newly-generated code, using the Maven `pom.xml` file that is generated alongside the Java code.
* Finally, build the data type specific tools code (which depends both on the client and on the generated code). The data tools code contains the majority of the data type specific code excluding the code generator, and is currently one of [`canvas_data_tools`](https://github.com/penzance/harvard-data-tools/tree/master/java/canvas_data_tools) or [`matterhorn_data_tools`](https://github.com/penzance/harvard-data-tools/tree/master/java/matterhorn_data_tools)
[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/DataToolsAndClient.png|alt=DataToolsAndClient]]

## Common Code
`data-client`
## Data Client
## Data Tools
## Code Generator
## Code Manager
## Data Config
## Phase 0 Bootstrap
## Phase 0