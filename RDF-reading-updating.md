Brainstorming how to handle RDF triples read and write...

## Context 

Currently, `pyfc4` is reading the RDF body of a resource (e.g. `foo`), parsing a handful of available types from FC4 (RDF XML, JSON-LUsing `PUT` seems okay in some situations, but seems risky as you'd be recreating all the triples in one swoop.  I'm imagining it would D, N3, Turtle, etc.).  This is parsed into `foo.rdf.graph` with `rdflib`.  Related, a handful of default prefixes -- and any mixins provided with instantiation of the repository -- are available under `foo.rdf.prefixes`.  This allows easy creation of `URIRef` variables to use with `rdflib` editing and navigation.  For example:

```
In [7]: foo.rdf.prefixes.fedora.hasParent
Out[7]: rdflib.term.URIRef('http://fedora.info/definitions/v4/repository#hasParent')
```

The question is, how to handle updates to a resource's triples with methods like `add_triple`, `remove_triple`, `set_triple`, etc.  Though these are strictly RDF related, still thinking of keeping these methods under the `Resource` class as they are fundamental to working with a resource.  Like the idea of getting a resource `foo`, and being able to say something like `foo.add_triple`, as opposed to `foo.rdf.add_triple`.  This also simplifies the need to create these methods under `foo.rdf`, which is just a [`Simplenamespace`](https://docs.python.org/3/library/types.html#types.SimpleNamespace) and is emptied during `create`, `refresh`, `delete`, and possibly other ways.

According to LDP and FC4 specs, looks like it's possible either through `PUT` or `PATCH`, with `PUT` allowing for a total rewrite of all triples for a resource, and `PATCH` issuing a [SparqlPatch](https://www.w3.org/2001/sw/wiki/SparqlPatch) request.  

## Possible Approaches

#### make changes to `foo.graph`, and submit changes with `PUT` or `PATCH` via `foo.update`

With this approach, there would be no transactions until `.update` is fired, saving `HTTP` requests back and forth.  This seems ideal.

Additionally, this wouldn't require getting back the updated RDF from the repository, as `foo.graph` would necessarily be the same.

This would seem to support `PUT` and not `PATCH`...

**update**

Successfully wrote new RDF once, received `204`.  But further attempts result in `409`, why is that?

#### queue additions, removal, and modifications in some local format, then issue a `PATCH` `SparqlPatch` request

This would leverage the SparqlPatch approach, and not overwrite anything in the repo that was untouched.  Wonder if this would be more performant by not modifying triples that Fedora would think it needs to act on?

