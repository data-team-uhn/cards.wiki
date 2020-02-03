## DRAFT

Every resource is accessible at a URL mirroring its path in the repository
Standard HTTP verbs are supported: GET to retrieve, PUT to store/update, DELETE to delete…

Extra selectors and parameters can be appended to the URL to request different processing or formats

* /Forms/X -> HTML view
* /Forms/X.json -> JSON view of the current node only
* /Forms/X.3.json -> JSON view of the current and up to 3 levels of descendants
* /Forms/X.infinity.json -> JSON view of the node and all its descendants
* /Forms/X.deep.json -> JSON view of the node and all its descendants, including dereferencing references

## Querying data

You can form data queries at `/Query`, which requires **one of** the following four parameters

* `query`, when given a JCR-SQL2 query, returns all nodes returned by that query. The specifications can be found [here](https://docs.adobe.com/docs/en/spec/jcr/2.0/6_Query.html), but [this link](https://jackrabbit.apache.org/oak/docs/query/grammar-sql2.html) may be easier to read.
* `lucene`, when given a lucene query, returns all nodes returned by that query. This query is restricted to only search through LFS-specific nodes.
* `fulltext`, when given a chunk of text, returns all nodes containing the given text. More information about full-text queries can be found [here](https://jackrabbit.apache.org/oak/docs/query/query-engine.html#Full-Text_Queries).
* `quick`, when given a chunk of text, returns all `[lfs:Form]`, `[lfs:Questionnaire]`, and `[lfs:Subject]` nodes whose _children_ contain the given text. For instance, `/query?quick=alive` will return all forms that contain an answer with the text "alive"

It also takes the following **optional** parameters:
* `doNotEscapeQuery` (default: false) whether or not SQL operators (e.g. `||`) should be escaped in `quick` and `fulltext` queries. A full list of escaped characters can be found [here](https://jackrabbit.apache.org/archive/wiki/JCR/EncodingAndEscaping_115513396.html), although please note that the escaping of single quotes `'` cannot be disabled.
* `limit` (default: 10) The number of results to return
* `offset` (default: 0) How many entries past the first to skip. Meant to be used in conjunction with `limit` to paginate the results.
