Each data source in the Harvard Data Tools system is defined by a set of schema documents. The schema drives all the dataset-specific aspects of the system (such as the generated SDKs, scrubbing personal identifiers or scheduling pipeline steps).

The full set of schemas are used by the code generator, and are specified by the dataset-specific [`CodeGenerator`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/generator/CodeGenerator.java) subtype. The algorithm for transforming the schema can be seen in the `transformSchema` method of that class.

## The Base Data Schema

The base schema for a data set describes the format of the data at the end of Phase 0. The schema is a JSON document that uses the same definition format as Instructure's Canvas Data (see  [Instructure's data API guide](https://portal.inshosteddata.com/docs/api) for a description of the schema). The base schema outlines the tables, fields and data types that make up the complete data set, while additional JSON documents describe the transformations that must be applied to the data set at various steps in the pipeline.

We use one extension (or refinement) to the Canvas Data schema format for the case of Enum types (i.e. data fields with a String type that can only hold a fixed set of values). Since we want to be able to use enums as part of our validation step for any data set, we need a machine-readable representation of a field's possible values. Basing our implementation on Instructure's schema documents, we require that enum values are specified in the description of an enum field, with each value enclosed in quote marks. Thus, we can extract enum values from the following field definition:
```json
    "module_completion_requirement_dim": {
      "columns" : [
        {
          "name" : "requirement_type",
          "type": "enum",
          "description" : "Possible values are 'min_score', 'must_contribute', 'must_mark_done', 'must_submit', 'must_view'."
        }
      ]
    }
```
The majority of enums in the Canvas Data schema are specified using this pattern. For those that are not, we use the schem override mechanism described in the next section to amend the schema with valid enum values.

## Schema Overrides
Depending on the data set, we may not own the specification of the schema (for example, the Canvas Data schema is defined by Instructure to describe the set of data tables at a given point in time). This can potentially cause issues if there is an error or omission in the upstream schema definition, since there will likely be a delay between our notifying the provider of the issue and seeing it resolved. The schema override JSON file allows us to make changes to the schema on the fly, updating information after downloading the schema from the original source but before running any code generators.

The Canvas Data schema overrides file can be seen at [schema/canvas/phase0_schema_overrides.json](https://github.com/penzance/harvard-data-tools/blob/master/schema/canvas/phase0_schema_overrides.json). It uses the same format as the base schema, and modifies the schema using map semantics (i.e. any new fields are added, and any fields with matching names are overwritten).

The code generator produces a set of Java classes that represent the combination of the base schema with any overrides applied. In the Canvas Data generated code, these models are designated as `Phase0`.

## Identity Removal
The second step in schema transformation is removing any personally-identifiable information (PII). We define PII as any field that either uniquely identifies an individual (such as name or e-mail address), or acts as a key into some external system that could uniquely identify an individual (such as Harvard University ID or a Canvas user ID). We split out this information into the `pii.identity_map` table in Redshift so that it is available on request, but is not part of the standard data set.

Identifying fields are specified for each data set in an additional JSON schema file. The format of the identifier JSON document is described in the class documentation for [`IdentitySchema`](https://github.com/penzance/harvard-data-tools/blob/master/java/data_client/src/main/java/edu/harvard/data/schema/identity/IdentitySchema.java). 
The Canvas Data identifier specification file can be seen at [schema/canvas/phase1_identifiers.json](https://github.com/penzance/harvard-data-tools/blob/master/schema/canvas/phase1_identifiers.json).

The code generator produces a second set of Java model classes that represent the `Phase0` models with PII fields replaced by `researchUuid` fields. These models are designated as `Phase1`. It also generates a set of Hadoop Map/Reduce jobs that will be used by the identity management stages of the data pipeline to transform `Phase0` models into `Phase1`.

## Full Text Identification
Due to the design of Redshift, it is not currently possible to have variable-length columns. This means that any text column must have a pre-defined maximum number of characters. Our SQL table schema generator sets a maximum column size of 256 characters, however there will clearly be cases where this is insufficient. To handle these cases, we have a pipeline step that extracts the full text of any fields that have been flagged as being potentially too long to fit in a single Redshift column.

The full text schema document follows the same format as the identifier document, indicating the tables and columns that contain long strings. The Canvas Data full text specification file can be seen at [schema/canvas/full_text_tables.json](https://github.com/penzance/harvard-data-tools/blob/master/schema/canvas/full_text_tables.json).

The code generator creates a set of Hive SQL statements that extract and store the full text fields. These statements are executed during the `CopyFullText` data pipeline step.

## Schema Extensions
Once we have stripped out identifiers, we have the ability to add arbitrary data to schema records. For example, we use a Hadoop job with the Canvas Data code to split out requests made by know automated admin accounts from those that represent actual users. These jobs are custom-written (not generated) to meet a particular need for a given table; the request transformation Hadoop job is specified by the Canvas [`RequestJob`](https://github.com/penzance/harvard-data-tools/blob/master/java/canvas_data_tools/src/main/java/edu/harvard/data/canvas/phase_2/RequestJob.java).

Since these jobs can transform the data tables in arbitrary ways, we have a mechanism by which tables can be created or modified in step with the Hadoop jobs. So in the Requests example above, we create a new `AdminRequests` table that we use to store automated requests. The extension schemas are implemented in the same way as schema overrides; new tables and fields are specified in a JSON document and then applied to the existing schema using map semantics. A given data set may have multiple extension schemas which can be applied in order, generating a series of modified data model classes. This allows Hadoop jobs to be serialized, with each job building on the output of the previous job.

The code generator creates a new set of models for each transformation. The Canvas Data extension schema for Phase 2 is found at [schema/canvas/phase2_schema_additions.json](https://github.com/penzance/harvard-data-tools/blob/master/schema/canvas/phase2_schema_additions.json), and produces a set of model objects labeled as `Phase2`. Similarly, the schema extension document at [schema/canvas/phase3_schema_additions.json](https://github.com/penzance/harvard-data-tools/blob/master/schema/canvas/phase3_schema_additions.json) produces models labeled `Phase3`.

## Redshift Tables
The code generator supports building models for data that is read from the Redshift database as an input to the data pipeline. For example, we may want to use the previous day's Canvas `request` data to compute ongoing session information or per-user running totals. This code is experimental - at present, the data pipeline does not support this functionality, but the schema specification and Redshift unload code generator are available in case it should ever be necessary.

The Redshift unload schema specifies which tables should be unloaded before the pipeline starts to run. A sample Canvas Data unload schema can be found at [schema/canvas/phase0_redshift_tables.json](https://github.com/penzance/harvard-data-tools/blob/master/schema/canvas/phase0_redshift_tables.json), and has the following fields per table:
* `description`: High-level description of the table, used for documentation.
* `timestamp_column`: The column in the data that stores a timestamp for the record. This is used to determine which records to unload.
* `days`: The number of days' worth of data to unload, based on the timestamp column.
* `source_table`: The data schema for the table, as specified by a fully-transformed data schema document.
* `exclude`: A set of fields to exclude from the unload operation. These fields will be null in the generated models.
* `expire_after_phase`: The phase of the data pipeline after which this data is no longer available. By removing temporary input tables from the schema, we avoid generating SQL to load those tables into Redshift.