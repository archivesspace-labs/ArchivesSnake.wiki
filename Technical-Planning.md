# Technical Planning

## Client API (implemented)

Basically shorthand for requests - `client.get('repositories')` -> `requests.get('http://aspaceapi/repositories')`
Plus an authorize method.

## ORM-ish abstraction layer (proposed)

Currently ongoing work and discussion located [here](https://github.com/archivesspace-labs/ArchivesSnake/pull/6)

A layer that abstracts fetching and interrogating API methods, handling three kinds of objects:

- *Collections*: generator or relation object wrapping/providing a generator over API index requests that returns the individual objects
- *Individual objects*: Python object representing a JSONModel object, where attribute access gets you either simple values (strings, numbers, etc), other individual objects, or relations
- *Refs*: Python object where on accessing it, it converts itself into the individual object by fetching it from the api

The goal is to have an api like this:

```python
from asnake.aspace_orm import ASpace
aspace = ASpace()
for repo in aspace.repositories:
    print(repositories.name)
    for ao in repo.archival_objects:
        # do stuff with aos
```

For right now, I (@pobocks) think having this be a strict "you make either a direct or index call" and not worrying about search/selection makes sense, but definitely needs a lot of thought and probably discussion by people.