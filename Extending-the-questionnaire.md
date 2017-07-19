__DISCLAIMER:__ The latest version of the `devel` branch introduced the `ViewData` class and many small changes scattered arround the source code. As such the information provided by this wiki page may not be accurate for the `devel` branch.

# Table of Contents
+ [[Introduction|Extending the questionnaire#introduction]]
+ [[Using default implementation|Extending the questionnaire#using-the-default-implementation]]
    + [[Adding questions to the database|Extending the questionnaire#adding-question-to-database]]

# Introduction
The questions are loaded in the `Questions` class (located in `core.interfaces`). In the default implementation the questions themselves are stored in the database. This guide will focus on how to add questions using the current implementation.<br>
If you plan to make your own database implementation you should make sure that the database method `loadQuestions(QuestionContainer)` loads all of the questions into the `QuestionContainer` object.

# Using the default implementation
The questions are stored in the database and the default database implementation already takes care of loading the questions from the database.
## Adding question to database
The questions a found in the `questionnaire` table. You can insert a question using a database editor<br>
The `questionnaire` table has the following columns:
* __id__: this is automatically incremented when you add items to the table. leave it empty (=NULL).
* __type__: The type of question. The method `getContainer()` (located in core.containers.QuestionContainer.Question) creates a container for the question based on the _type_. If you at some point want to add new types of questions to the questionnaire you should add a case for that type in there.<br>
Currently the available types are
    * __SingleOption__ for presenting a statement/question and some options that the user should select one of. 
    * __MultipleOption__ for presenting a statement/question and some options that the user can select any number of.
    * __Slider__ for presenting a statements/question that the user should move a slider in response to.
    * __Field__ for presenting a statement/question that the user should write a response to.
    * __TimePeriod__ for selecting a time span by choosing an upper (inclusive) and a lower (inclusive) bound for the dates.
* __optional__: If the question is mandatory this should be zero but if it is not mandatory it should be non-zero.
* __question__: The question/statement that the user should respond to.
* __option0__: The first option (only relevant if using single- or multiple-choise question).
* __option1__: The second option (only relevant if using single- or multiple-choise question).
* __option2__: The third option (only relevant if using single- or multiple-choise question).
* __max\_val__: The maximum input value for the question (only relevant if the user should input a numerical value).
* __min\_val__: The minimum input value for the question (only relevant if the user should input a numerical value).

Note that the database template only has room for 3 options, but this can be extended without modifying the code.