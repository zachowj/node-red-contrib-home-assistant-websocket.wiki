## Node Changelog

### Version 1

- Entity ids are no longer merged with the data property on the front end
- The data field does not have to be valid JSON until after templates are rendered. This change will allow you to assign numbers to properties as an actual number and not a string using templates.
- `entity_id`  in the data property will supersede the entity id field
- Flows exported from version 0.14.0 will lose the entity id when imported into a previous version
