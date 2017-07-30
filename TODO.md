Rough roadmap for features

## Authorization / Access Roles

username and password are passed to repository instance, but currently do nothing...

## Backup and Restore

## Containers
  * Direct and Indirect Containers
  * Modify Resources
    * `PATCH` - issue [SparqlPatch](https://www.w3.org/2001/sw/wiki/SparqlPatch)
    * `MOVE`
    * `COPY`
  * Resource Tree / Hierarchy
    * siblings? (already have children and parents)
  * NonRDFSources (Binary)
    * handle updates to binary content, will go through `.update` or `.save`

## Export and Import

## Fixity

## Node Types

## Transactions

Wonder if it makes sense to begin a transaction with something like...

```
txn = repo.start_transaction()
# gets uri prefix, e.g. `http://localhost:8080/rest/txn_xyz123/`
```
This would create a copy of the repository instance `repo`, and append the transaction uri as a suffix to the repository root.  So if `repo.root` was `http://localhost:8080/rest`, `txn` would be a copy of repo but `txn.root` would be `http://localhost:8080/rest/txn_xyz123`?

And then, use `txn` instead of `repo` for work:

```
tronic = BasicContainer(txn, 'tronic')
tronic.create(specify_uri=True)
# do some work...
# check the work, all seems good...
# finally, commit the transaction
txn.commit() 
```

At this point, the transaction would fire and turn `txn` into some kind of log, but not a working copy of `repo` anymore.

## Transform

## Versioning