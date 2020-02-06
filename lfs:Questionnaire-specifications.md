An `lfs:Questionnaire` is a template of a form that can be filled out. It is a collection of questions and sections.

## Properties
* `title` A mandatory title for this questionnaire, stored as a string.
* `description` An optional longer description for this questionnaire. If present, it will be displayed to the user between the label and the sections.

## Children
Any number of [lfs:Section](lfs%3ASection-specifications) and [lfs:Question](lfs%3AQuestion-specifications) nodes.