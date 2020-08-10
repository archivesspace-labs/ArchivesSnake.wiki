# Technical Architecture
## Design Principles and Goals and Other High Level Stuff (EXTREMELY TENTATIVE, PLEASE EDIT/DISCUSS)

### Goals
Our goal in the long term is to provide the best possible experience for interacting with the ASpace API from Python; make reading stuff from ASpace easy, and writing stuff as easy as is feasible, and provide clean abstractions over the API without sacrificing capability to accomplish tasks.

### Design Principles

#### Loose coupling to the API

The ASpace API is subject to change and is not versioned; there are essentially no hard guarantees that any aspect of the API will remain stable. Because of this, the goal is to rely on parts of the API that are likely to be stable because they would be hard to change without breaking internal assumptions that ASpace itself relies on. Code that relies on structural qualities of the API is thus encouraged, versus code that relies on specific endpoints and features of endpoints.  

Code that can read attributes from ASpace or from ASpace code is a good second choice (e.g. processing JSONModel schema files or yml config files from ASpace, probing the API for route info if possible/plausible). Custom code that depends directly on individual API methods and details should be considered carefully, but will certainly be necessary.

#### Lazy Evaluation Where Possible

ASpace installations often contain large numbers of objects; it's often valuable to defer evaluation to conserve memory.  Additionally, fetching objects on demand can be required in some cases, because altering an object can in some cases affect other objects, and this can invalidate downloaded JSON.

#### Documentation and Testing

Have it and do it.  Docs and tests are kindness done for both others and one's future self.  (Note: EXPAND THIS)

## Client API (implemented)

Basically shorthand for requests - `client.get('repositories')` -> `requests.get('http://aspaceapi/repositories')`

Plus an authorize method and a method for dealing with paged endpoints.

## ORM-ish abstraction layer (implemented)

A layer that abstracts fetching and interrogating API methods, handling three kinds of objects:

- *Collections*: generator or relation object wrapping/providing a generator over API index requests that returns the individual objects, implemented as asnake.jsonmodel.JSONModelRelation class and subclasses
- *Individual objects*: Python object representing a JSONModel object, where attribute access gets you either simple values (strings, numbers, etc), other individual objects, or relations, implemented as asnake.jsonmodel.JSONModelObject class
- *Refs*: Python object where on accessing it, it converts itself into the individual object by fetching it from the API, implemented in asnake.jsonmodel.JSONModelObject class

The goal is to have an API like this:

```python
from asnake.aspace import ASpace
aspace = ASpace()
for repo in aspace.repositories:
    print(repositories.name)
    for ao in repo.archival_objects:
        # do stuff with aos
```

#### API design for JSON Relation class.
The JSONModelRelation class should:
  1. Allow iteration over the collection it represents
  2. Allow fetching of single instances from that collection by id

I think this is best served by a relation class that stores the URL (and maybe param values?) for the collection in question, and has __iter__ defined as a get_paged call to said URL with said values, and has a method (shorthanded via __call__) to find by integer or string ID. 

Example of proposed API:
```python
relation = aspace.repositories
# __call__ version
relation(3)                 # repository with id=3

```

### Potential Misc Planned Enhancements

#### Maybe ought to be a recursive version of reify?
We're gonna want this, and it should be easy-ish to implement as long as nothing has 1000 levels of nesting?

However, circular refs might actually make this LESS GOOD AN IDEA, investigate.

#### Process and do something useful with the schema docs

If nothing else, determining whether something is or is not a URL might be feasible.