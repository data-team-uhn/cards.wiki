An **lfs:Form** is a filled in [lfs:Questionnaire](lfs%3AQuestionnaire-specifications). 

## Properties
* `questionnaire` A [reference](FAQ#what-is-a-reference) to the Questionnaire being filled in. 
* `subject` A reference to the subject that this form is (primarily) about. Although recommended, this is currently optional.

## Children
* Any number of [lfs:Answer](lfs%3AAnswer-specifications) or [lfs:AnswerSection](lfs%3AAnswerSection-specifications) nodes.