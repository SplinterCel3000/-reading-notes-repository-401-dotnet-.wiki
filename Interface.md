**Interface**

- The basic problem an interface is trying to solve is to separate how we use something from how it is implemented.

Why do we want to separate the use from the implementation?

 - So that we can write code that can work with a variety of different implementations of some set of responsibilities without having to specifically handle each implementation.

**Interfaces are contracts**

- Interfaces allow us to specify that a particular class meets certain expectations that other classes can rely on.

- If a class uses an interface it can be assumed it will also use all the interface methods. 

- Concrete inheritance says Car is an Automobile, while an interface says Car implements the Drivable interface.

- A class can implement multiple interfaces because each interface only talks about a particular contract that class is able to fulfill.

- Interfaces are kind of a shortcut that allows us to get rid of having lots of dependencies in a class.



