# Schema upgrades: Data validations and migrations

The goal of this document is to describe the integration of data validations (pre-schema-upgrade checks) and data migrations (post-schema upgrade) into the schema upgrade design.

## Context

The current database upgrade system has been designed with the following use-cases in mind:

* Upgrades will be applied only once
* Upgrades will be applied in a specific (deterministic) order
* When upgrading from 1.x to 1.y, all "missing" upgrades will be executed

The use-case for the last point can be demonstrated more specifically by considering the case where a bugfix is being backported from master through 1.y.21 all the way back to 1.x.37. Now, when a schema evolves along the 1.x line just past the point where the bugfix has been applied (1.x.37), then the upgrade should *not* be applied when the schema will be upgraded from 1.x.37 to 1.y.28. Other schema upgrades such as the key "minor version" differences (differences between 1.x.0 and 1.y.0) should still be applied.

The system does this by grouping related changes into small SQL scripts which are stored in the `sql/changes/` directory. The specific load order is determined by the order in which the scripts are enumerated in the file `sql/changes/LOADORDER`.

The grouped changes are atomically considered applied or failed. (With the notable point that scripts can be marked as "failure should be ignored".)

Once a change-file has been applied, its MD5-hash is calculated and the successful application is registered in the schema. Upon further iterations of applying change files, the MD5s are being compared against those of the eligible changes. When an MD5 matches, the change file is not applied under the assumption that it has already been applied.

Under this scheme, it's of vital importance that the change files *do not* get edited once they have been published (in any way that a production database may be affected. This includes on any non-released branch such as 1.5 or master).

## Data validations

The purpose of data validations is to detect data that is not compliant with the intended schema change and to provide the user with "actionable feedback" -- which means that the user is presented with options for potential resolution of the data (quality) problem that has been detected.

Note that data validations only serve the purpose that the user can squash the data in a way that the change script can be successfully applied.

### Requirements

* Data validations should be changeable after release: user feedback may require additional checks and balances to be implemented
* Multiple data validations may be associated with a single schema change
* Schema changes must be absolutely frozen after their initial release
* Possible resolution actions are
  * Provide replacement data (in case of e.g. duplicates detected)
  * Allow deletion of data (in case of e.g. `NULL` or zero values in amounts)
  * Allow insertion of additional data (in case of failing `REFERENCES` foreign keys where enough data is available to retroactively fit the data)
  * Allow insertion of additional data in a specific table (regardless of the data being verified/updated)
* Multiple alternatives may be offered to the user
* Sufficient information is included for the user to be able to understand what information is being presented, including drop-downs-with-descriptions for foreign keys on `id` values -- sufficient means that a web-app should be able to generate a comprehensible grid from the data
* Feedback and resolution mechanisms __must__ not assume a web application context (schema upgrades may be triggered from command line applications)
* Data validations can stop the application process in order to ask the user for feedback asynchronously
* Data validations can be provided with "all the answers" in advance
* The change application process can be repeated / restarted after the user completes the asynchronous feedback process
* Data validations are to be executed *only* when the related change will be executed

To explain the last point:
1. To execute all data validations for changes ever applied, the upgrade process execution time would be ever-increasing
2. Data validations for changes having been long applied may depend on schema elements which themselves changed in follow-up changes (or even -likely- in the change itself), making repeated execution impossible

### Technical design

The solution consists of several components:

1. The change application driver
2. The schema changes themselves
3. The schema change data-pre-validations
4. The schema data-pre-validation failed data handler
5. The UI handler

The first two (change application driver and schema changes) are existing components. The first will need to be adapted to accommodate the requirements; the second will need to be enhanced with data-pre-validations, where applicable.

The other components are new and need their full design specified below.

#### Specifying data-pre-validations

Data-pre-validations will be specified in files named like the schema change itself, with the additional extension `.pre.<number>.pl`; e.g. with a change named `sql/changes/1.5/parts_fkeys.sql` the two associated data pre validations will be:

* `sql/changes/1.5/parts_fkeys.sql.1.pl`; and
* `sql/changes/1.5/parts_fkeys.sql.2.pl`




## Data migrations



### Requirements


TODO

### Technical design


TODO
