# Table of Contents
+ [[Introduction|Extending the questionnaire#introduction]]
+ [[Using default implementation|Extending the questionnaire#using-the-default-implementation]]
    + [[Adding questions to the database|Extending the questionnaire#adding-question-to-database]]
    + [[Adding new question types|Extending the questionnaire#adding-new-question-types]]
+ [[Using your own implementation|Extending the questionnaire#using-your-own-implementation]]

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

## Adding new question types
Before attempting to create new question types you should first consider:
+ If the `questionnaire` table in the database needs to be extended to store information that the question might need (adding more options does not require any changes to the code) you also need to do the following:
    + The `QuestionContainer` class located in `core.containers` needs a new or extended constructor that can handle the extra arguments.
    + The `Question` class located in `core.containters.QuestionContainer` also needs to have its constructor extended as well as variables and preferably getters for the new variables.

Adding new types of questions to the database is a in a way a super set of [[creating new form types|Create-forms#create-new-form-data-types]]. After you have followed the steps to create new form types you need to do the following:
+ If needed, verify that `loadQuestions(QuestionContainer)` in the database implementation loads relevant data.
+ In `getContainerClass(String)` method in the database implementation you need to add the _type_ of the question, as it appears in the `questionnaire` table in the database. This allows `getContainerClass` to create a class identifier which will be used when the question's data container is created.
+ In the `Question` class located in `core.containers.QuestionContainer` there is a method `getContainer(void)` that creates a new data container based on the class identifier. Use `if (MyNewContainer.class.isAssignableFrom(type)) { ... }` to identify the class from the identifier. If your new container class extends an existing container find `if (MyParentContainer.class.isAssignableFrom(type)) { ... }` and add `if (MyNewContainer.class.isAssignableFrom(type)) { ... }` before anything related to the parent container is done.
+ In the `QDBFormat` class located in `implementation.MySQL_Database` you need to modify the method `getDBFormat(FormContainer)` and `getQFormat(String)` to be able to convert between the answers as they appear in the database and as they appear in the java code. Since `getQFormat` needs to be able to work out how to convert the answer using only the answer itself, it can be a good idea to prepend some kind of identifier string. For example: answers from a multiple option question is stored as "[optionN,optionN,...,optionN]" where N is the id of the selected option. This tells `getQFormat` that the answers contains multiple answers in a comma-separated list and that each entry is an option and that the id of the option comes after the 'option' part.

## Using your own implementation
If you have written your own implementation you should already know how to extend your database and convert questions and answers as they appear in the database and as they appear in the code.
In order to create new form entries you should look at [[creating forms|Create-forms#create-new-form-data-types]].

Even if this program is designed to be modular there are still some parts of the core code that needs to be modified when you add new questions:
+ In the `Question` class located in `core.containers.QuestionContainer` there is a method `getContainer(void)` that creates a new data container based on the class identifier. Use `if (MyNewContainer.class.isAssignableFrom(type)) { ... }` to identify the class from the identifier. If your new container class extends an existing container find `if (MyParentContainer.class.isAssignableFrom(type)) { ... }` and add `if (MyNewContainer.class.isAssignableFrom(type)) { ... }` before anything related to the parent container is done.