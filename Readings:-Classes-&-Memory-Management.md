**Classes**

- Reference types
  - A type that is defined as a class is a reference type.
  - When the object is created, enough memory is allocated on the managed heap for that specific object
  - A class defines a type of object, but it is not an object itself.

  **EXAMPLE**


`//Declaring an object of type MyClass.`
`MyClass mc = new MyClass();`

`//Declaring another object of the same type, assigning it the value of the first object.`
`MyClass mc2 = mc;`

**Declaring Classes**
- Classes are declared by using the class keyword followed by a unique identifier, as shown in the following example:

`  //[access modifier] - [class] - [identifier]`
`public class Customer`
`{`
   `// Fields, properties, methods and events go here...`
`}`

  - The class keyword is preceded by the access level. 
  - The name of the class must be a valid C# identifier name. 
  - The remainder of the definition is the class body, where the behavior and data are defined.
  - Fields, properties, methods, and events on a class are collectively referred to as class members

**Creating objects**
  - a class and an object are different things.
  -  An object is a concrete entity based on a class
  - sometimes referred to as an instance of a class
  
  
Objects can be created by using the new keyword followed by the name of the class that the object will be based on, like this:
`Customer object1 = new Customer();`

**Class inheritance**

- Classes fully support inheritance, a fundamental characteristic of object-oriented programming.
- Inheritance is accomplished by using a derivation, which means a class is declared by using a base class from which it inherits data and behavior.

`public class Manager : Employee`
`{`
    `// Employee fields, properties, methods and events are inherited`
    `// New Manager fields, properties, methods and events go here...`
`}`

  - When a class declares a base class, it inherits all the members of the base class except the constructors.
  - C# can only directly inherit from one base class.
  - However, because a base class may itself inherit from another class, a class may indirectly inherit multiple base classes
  - A class can be declared abstract. An abstract class contains abstract methods that have a signature definition but no implementation.
  

