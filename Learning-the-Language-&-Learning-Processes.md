## Learning the Language & Learning Processes

Most of our learning was done using the C# course on [CodeAcademy](https://www.codecademy.com/learn). 
We have also used the tutorials from Microsoft Documentation on C#. 
Exercism has also been used by some team members to understand the concepts of TDD, and this has been fed back to the team.

## Our Learning Process so far on our previous project...

* Working independently on learning the basic fundamentals of C# using Code Academy, Microsoft Documentation and Exercism.
* After the team felt they had a basic understanding of the fundamentals of C# the team shared their knowledge. Specifically, Alex ran a session detailing TDD within Visual Studio and what he had learnt from completing the exercise of making FizzBuzz within Visual Studio. This proved helpful to the team.
* Our approach to learning a new language was to break down the programming language into smaller pieces, by using our previous knowledge of Ruby and JavaScript. It was easier to interpret the code and apply reverse engineering using this method (see list below). Additionally this helped in allowing us to experiment with the new syntax found in C#.
* It has been helpful to have a structured approach to tasks and roles as well as setting times for stand ups and retrospectives. By having this approach, we consider that the pace of work and the output has been more efficient. We have also made sure to make time to discuss and reflect on progress and code knowledge as well as share it among the team. This has helped minimise the potential for any gaps in learning and understanding.
* We are using a 'Driver, Navigator, Navigator' pairing style when needed, for example we are using this while designed the MVC and creating our 'Hello World' application so that we all have a good understanding of the file structure of our future Acebook project. We will have 20 minutes sessions each as a 'Driver'.

## Model-View-Controller

The Model-View-Controller (MVC) architectural pattern separates an app into three main components: Model, View, and Controller. The MVC pattern helps you create apps that are more testable and easier to update than traditional monolithic apps. MVC-based apps contain:

`Models:` Classes that represent the data of the app. The model classes use validation logic to enforce business rules for that data. Typically, model objects retrieve and store model state in a database. In this tutorial, a Movie model retrieves movie data from a database, provides it to the view or updates it. Updated data is written to a database.

`Views:` Views are the components that display the app’s user interface (UI). Generally, this UI displays the model data.

`Controllers:` Classes that handle browser requests. They retrieve model data and call view templates that return a response. In an MVC app, the view only displays information; the controller handles and responds to user input and interaction. For example, the controller handles route data and query-string values, and passes these values to the model. The model might use these values to query the database. For example, https://localhost:5001/Home/About has route data of Home (the controller) and About (the action method to call on the home controller). https://localhost:5001/Movies/Edit/5 is a request to edit the movie with ID=5 using the movie controller. Route data is explained later in the tutorial.

The MVC pattern helps you create apps that separate the different aspects of the app (input logic, business logic, and UI logic), while providing a loose coupling between these elements. The pattern specifies where each kind of logic should be located in the app. The UI logic belongs in the view. Input logic belongs in the controller. Business logic belongs in the model. This separation helps you manage complexity when you build an app, because it enables you to work on one aspect of the implementation at a time without impacting the code of another. For example, you can work on the view code without depending on the business logic code.

Please see below for evidence of our learning by following the links:

 * [Printing to the Console](https://github.com/StefEmp/WhatsInTheFridge/wiki/Printing-to-the-console)
 * [Data Types and Variables](https://github.com/StefEmp/WhatsInTheFridge/wiki/Data-Types-and-Variables)
 * [Logic and Conditionals](https://github.com/StefEmp/WhatsInTheFridge/wiki/Logic-and-Conditionals)
 * [Methods](https://github.com/StefEmp/WhatsInTheFridge/wiki/Methods)
 * [Arrays](https://github.com/StefEmp/WhatsInTheFridge/wiki/Arrays)
 * [Loops](https://github.com/StefEmp/WhatsInTheFridge/wiki/Loops)
 * [Classes and Objects](https://github.com/StefEmp/WhatsInTheFridge/wiki/Classes-and-Objects)
 * [Meaning of Static, Private and Public](https://github.com/StefEmp/WhatsInTheFridge/wiki/Meaning-of-Static,-Private-and-Public)