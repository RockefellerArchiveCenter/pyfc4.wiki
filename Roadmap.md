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
    * currently `.data` will be saved as binary data, but should also include ability to use file objects, parse URLs, etc.  Parsing URLs might be possible through the `Content-Location` header
    * handle updates to binary content, will go through `.update` or `.save`

## Export and Import

## Fixity

## Node Types

## Transactions

## Transform

## Versioning