Phase 3 is the final data processing phase in the pipeline, and is intended for jobs that require the output of custom Phase 2 jobs. In practice this this phase is rarely necessary, since dependencies between jobs are rare. The jobs required by a particular data type are specified by that data type's implementation of the ['CodeManager'](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/CodeManager.java) class.

## Phase 3 Canvas Data Hadoop Jobs
As in the previous phase, we use the Hadoop jobs specified for Canvas Data in the ['CanvasCodeManager'](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_tools/src/main/java/edu/harvard/data/canvas/CanvasCodeManager.java) as an example. At present, there is only one Hadoop job scheduled to run in phase 3.
### Phase3HadoopSessionsJob
The [`SessionsJob`](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_tools/src/main/java/edu/harvard/data/canvas/phase_3/SessionsJob.java) is an experimental job; its data should not be used in production without additional work. The goal of the `SessionsJob` is to generate aggregate request data across multiple accesses by the same user. This will give a sense of the overall activity level of individual users. However it relies on a mechanism that is not yet implemented, which will allow previous days' information to be fed back into the input of a Hadoop job (similarly to the mechanism used by the identity map in [Phase 1](Phase1)).

## Phase 3 Move Unmodified Files
The final step in phase 3 is to move the files representing any tables that have not been modified by previous Hadoop jobs from the `/phase_2` HDFS directory to `/phase_3`. This operation mirrors the final steps in phases 1 and 2.

[Next: Loading to Redshift](RedshiftLoad)