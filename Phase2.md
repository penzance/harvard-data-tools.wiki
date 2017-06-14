The second pipeline phase has two functions: it runs a set of [Hive](https://en.wikipedia.org/wiki/Apache_Hive) SQL jobs to extract the full text from designated fields; and it runs the first set of dataset-specific Hadoop jobs to transform the data.

Phase 2 launches immediately after the final step of Phase 1 (moving unmodified files) completes. There are no leases associated with the phase, so multiple pipelines can run concurrently. The dependencies between Phase 2 steps are shown below:
[[https://github.com/penzance/harvard-data-tools/blob/master/documentation/PipelinePhase2.png|alt=PipelinePhase2]]

## Create Phase 2 Hive Tables
## Copy Full Text
## Canvas Phase 2 Hadoop Jobs
### Phase 2 Hadoop Admin Request Job
### Phase 2 Hadoop Request Job
## Phase 2 Move Unmodified Files

[Next: Phase 3 Custom Processing](Phase3)