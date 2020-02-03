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
* `req` An ID, which will be appended to the output. This can be used to differentiate between multiple simultaneous requests to `/query`.

This will return a JSON object, with the following parameters:
* `rows` An array the returned nodes as JSON objects. Dereferencing is not performed, but this will include the children of the JSON objects as well.
* `req` The input ID
* `offset` The offset
* `limit` The limit of results
* `returnedrows` The number of rows returned
* `totalrows` The total number of rows that the query matched

## Filters
The `.filters` suffix can be applied on `/Questionnaires.filters` or any specific Questionnaire at `/Questionnaires/<id>.filters` in order to obtain information about what fields the Questionnaire contains.

It takes the following **optional** parameter:
* `questionnaire`, when applied to the root node, is equivalent to querying `/Questionnaires/<id>.filters`

This will return all available question types from the given Questionnaire (or from all Questionnaires if none are specified) as a JSON object, where each node is a `[lfs:Question]` with the following parameters:
* `text` a string containing the text of the question
* `description` an optional string containing a longer explanation/description for the question.
* `minAnswers` (default: `0`) the minimum number of answers that must be selected. 0 or negative values means no minimum. If a strictly positive number is set, then the question becomes mandatory.
* `maxAnswers` (default: `0`) the maximum number of answers that can be selected. 0 or negative values means no maximum.
* `displayMode` (default: `input`) how answer options are displayed. This can be one of the following:
* * `none`: the question is not displayed at all in the frontend
* * `hidden`: the question is hidden, but it may be auto-filled by other means, such as javascript, data import, or dynamic computation
* * `input`: a simple input field where the user can type an answer
* * `textbox`: a large textbox for longer strings
* * `list`: a list of options that the user can choose from
* * `list+input`: a list of options, plus an "other" input where the user can add a non-standard answer

This is not an exhaustive list, as support for new display modes may also be added in the future
* `dataType` (default: `text`) the type of data being recorded. This can be one of the following:
* * `text`: simple text, either from a list of predefined options, or free text entered by the user
* * `long`, `double`, `decimal`: a number
* * `date`: a date, with optional time
* * `boolean`: a yes/no answer
* * `vocabulary`: a term from a vocabulary
* * `computed`: a derived value automatically computed based on a formula applied on other values in the questionaire 

This is not an exhaustive list, as support for new display modes may also be added in the future.

A further note on `minAnswers` and `maxAnswers`: they define how many answers that must be selected in order for a question to be considered "answered".
* The default is (0, 0), no mimimum and no maximum, which means that any number of options can be selected -- optional checkboxes.
* (0, 1) means that at most one option can be selected, making the question an optional list to chose from -- optional radio boxes.
* (1, 0) makes the question mandatory, at least one answer must be selected -- mandatory checkboxes.
* (1, 1) makes the question mandatory, exactly one option must be selected -- mandatory radio boxes.
* (N, 0), where N > 1, makes this a list of checkboxes, and at least N must be checked.
* (N, M), where 1 < N <= M, makes this a list of checkboxes, and between N and M must be checked.

### Question-type specific properties
* `validationRegexp`: For text answers, a regular expression that can restrict/validate the allowed answers.
* `minValue`: For numeric answers, the minimum allowed value
* `maxValue`: For numeric answers, the maximum allowed value
* `unitOfMeasurement`: For numeric answers, the measurement unit used for the value (kg, cm, cGy...)
* `dateFormat`: For date answers, the format in which to display (and accept as input) the date. This is a [SimpleDateFormat](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html) compatible string.
* `sourceVocabulary`: For vocabulary answers, the source vocabulary (or category of vocabularies) in which to search. A simple label like "MONDO", or a value prefixed by "vocabulary:" such as "vocabulary:MONDO" identifies a specific vocabulary. A value prefixed by "category:" such as "category:diseases" identifies a vocabulary category.
* `vocabularyFilter`: For vocabulary answers, an extra filter to apply to the query, which can be used, for example, to restrict results to a specific sub-branch, or a specific type of terms. If defined, this must be a valid solr query that can be placed in the [fq](https://lucene.apache.org/solr/guide/6_6/common-query-parameters.html#CommonQueryParameters-Thefq_FilterQuery_Parameter) field.
* Answer options for the `list`  and `list+input` are given as objects of type `[lfs:AnswerOption]`.

Since not all properties are mandatory, customizing a question requires defining only the properties of interest. 

Note that the node type does not prevent adding other properties not defined above, so for a custom question type needing other customization options it is enough to simply add new properties.

### lfs:AnswerOption properties
* `label` The optional text of this option displayed to the user. This is not the value that gets stored when it is selected for an answer, the "value" property is. If the label is missing, the "value" is used instead.
* `help` An optional longer explanation for the answer option. If present, a help icon will be displayed next to the label, and hovering/clicking it will display this help text.
* `value` The mandatory value to store internally when this option is selected. Separating the label from the stored value allows relabeling options without having to update all existing answers.