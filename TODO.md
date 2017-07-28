Rough roadmap for features

## Access Roles

## Backup and Restore

## Containers
  * Direct and Indirect Containers
  * Modify Resources
    * `Resource` method for updating resources, either `update` or `save`, likely the former
    * `PATCH`
    * `MOVE`
    * `COPY`
  * Resource Tree / Hierarchy
    * siblings? (already have children and parents)
  * NonRDFSources (Binary)
    * handle updates to binary content, will go through `.update` or `.save`
  * Updates in general
    * If RDF, consider `PUT` vs `UPDATE` (see notes)

## Export and Import

## Fixity

## Node Types

## Transactions

## Transform

## Versioning