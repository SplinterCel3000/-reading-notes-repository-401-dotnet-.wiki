**Dependency Injection**


A dependency is any object that another object requires.

**Things it does**

- keeps things loosely coupled 
- lets you switch out dependency
- separate out controllers from the services
- class depends on outside information/dependency 


**what is it**
Dependency injection makes it easy to create loosely coupled components, which typically mean that components consume functionality defined by interfaces without having any first hand knowledge. 

**Are there alternatives**
You dont have to use it in your own code. But it is helpful to know how it works because it is used by MVC to provide features to devs

**SOLID**

The Single Responsibility Principal (SRP) - is the idea that every method or class in your application should have exactly one reason to change.

The Open/Close Principle (OCP) - is very closely related to the previously discussed topics of Encapsulation and Inheritance.

The Liskov Substitution Principle (LSP) - states that an object in your application should be able to be replaced with a type derived from it without breaking the application.

The Interface Segregation Principle - states that clients should not be forced to rely on interfaces they do not use.

The Dependency Inversion Principle - Coupling and binding in software is a fact of life. For all or our efforts to eliminate the need for binding, at the end of the day our classes have to bind to something to be usable.


