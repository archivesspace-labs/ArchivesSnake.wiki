# Desiderata

## Use the schemas to determine capabilities (e.g. "does this property exist on this type?")
CAVEAT: schemas as fetched from app seem to differ from schemas per [common/schemas](https://github.com/archivesspace/archivesspace/tree/master/common/schemas) (e.g. `repository` property on Location is there if you ask the API, not present in the schema on disk)

## General use helpers/utilities

Utilities around getting lists of associated locations (#30)?  Maybe broaden out to some kind of helper for types connected indirectly through other types?