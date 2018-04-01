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

### Potential Planned Enhancements

#### Make `client` arg to JSONModel classes optional 
Both object and relation constructors should do _something_ useful in the absence of a client being passed - I think expecting end users to always pass a client is unfriendly enough that it's to be avoided.  I think, given that we're focusing on lazy eval, there are a couple of options.  In ALL cases, I think client should be universally passed in ASnake code - this is a convenience for the user, not something we should rely on internally.

1. Have a "default client" resident on the class, configured with default values.  Thus, in _expected_ most common case, that is, in the case where people care about a single ASpace instance and configured ASnake with a yml file as suggested in docs, it'll "just work."

2. Option 1, but replace the "default client" any time a new asnake.aspace.ASpace instance is created, thus getting "last created" client.  
    - Advantages: workflows that talk to one ASpace, then another in sequence?  In a REPL, it'll be the last one you set up?
    - Disadvantages: less predictable, more effort

3. Some sort of "clientless mode," where if a client isn't passed, dereferencing or other operations that make client calls are omitted or fail.  

#### Retry on failures that are clearly "haven't authed yet"

Possibly wrap get/post/delete/etc in wrappers that attempt to authorize and then retry (once) if the "not authorized" error happens?  It would be very forgiving, and I can't think of MUCH reason someone would intentionally want to deliberately access authed things while unauthed.  Definitely should have a config var if included.