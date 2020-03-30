**ASP.NET Core MVC is a rich framework for building web apps and APIs using the Model-View-Controller design pattern.**

**What is the MVC pattern?**

- The Model-View-Controller (MVC) architectural pattern separates an application into three main groups of components: Models, Views, and Controllers.



**Model Responsibilities**

- The Model in an MVC application represents the state of the application and any business logic or operations that should be performed by it.

- Business logic should be encapsulated in the model

- with any implementation logic for persisting the state of the application

- Strongly-typed views typically use ViewModel types designed to contain the data to display on that view

- The controller creates and populates these ViewModel instances from the model

**View Responsibilities**

- Views are responsible for presenting content through the user interface

- They use the Razor view engine to embed .NET code in HTML markup

- There should be minimal logic within views, and any logic in them should relate to presenting content

**Controller Responsibilities**

- Controllers are the components that handle user interaction, work with the model, and ultimately select a view to render

- MVC application, the view only displays information

- the controller handles and responds to user input and interaction

- controller is the initial entry point, and is responsible for selecting which model types to work with and which view to render

**What is ASP.NET Core MVC**

- The ASP.NET Core MVC framework is a lightweight, open source, highly testable presentation framework optimized for use with ASP.NET Core.


