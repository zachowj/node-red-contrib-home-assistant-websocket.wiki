## Node Changelog

### Version 1

- Entity Id is no longer merged with the data property on the front end, data field does not have to be valid JSON until after templates or JSONata is rendered.
- `entity_id` in the data property will supersede the entity id field
- Flows exported from version 0.14.0 will lose the entity id when imported into a previous version
