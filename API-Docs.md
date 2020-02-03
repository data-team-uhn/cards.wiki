## DRAFT

Every resource is accessible at a URL mirroring its path in the repository
Standard HTTP verbs are supported: GET to retrieve, PUT to store/update, DELETE to delete…

Extra selectors and parameters can be appended to the URL to request different processing or formats

* /Forms/X -> HTML view
* /Forms/X.json -> JSON view of the current node only
* /Forms/X.3.json -> JSON view of the current and up to 3 levels of descendants
* /Forms/X.infinity.json -> JSON view of the node and all its descendants
* /Forms/X.deep.json -> JSON view of the node and all its descendants, including dereferencing references

## Filters
The `.filters` suffix can be applied on `/Questionnaires.filters` or any specific Questionnaire at `/Questionnaires/<id>.filters` in order to obtain information about what fields the Questionnaire contains.

It takes the following **optional** parameter:
* `questionnaire`, when applied to the root node, is equivalent to querying `/Questionnaires/<id>.filters`

This will return all available question types from the given Questionnaire (or from all Questionnaires if none are specified) as a JSON object, where each node is an [lfs:Question](https://github.com/ccmbioinfo/lfs/wiki/lfs:Question-specifications).