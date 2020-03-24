**Inheritance**

- enables you to create new classes that reuse, extend, and modify the behavior defined in other classes.

- The class whose members are inherited is called the base class, and the class that inherits those members is called the derived class.

- A derived class can have only one direct base class.
 - inheritance is transitive.


**Abstract and Sealed**

- The abstract keyword enables you to create classes and class members that are incomplete and must be implemented in a derived class.

- The sealed keyword enables you to prevent the inheritance of a class or certain class members that were previously marked virtual.

**how to make a class abstract**
public abstract class A
{
    // Class members here.
}

- An abstract class cannot be instantiated.
 
- Sealed classes prevent derivation.
public class D : C
{
    public sealed override void DoWork() { }
}


**Polymorphism**


two distinct aspects:

  - At run time, objects of a derived class may be treated as objects of a base class in places such as method parameters and collections or arrays. When this polymorphism occurs, the object's declared type is no longer identical to its run-time type.

  - Base classes may define and implement virtual methods, and derived classes can override them, which means they provide their own definition and implementation. At run-time, when client code calls the method, the CLR looks up the run-time type of the object, and invokes that override of the virtual method. In your source code you can call a method on a base class, and cause a derived class's version of the method to be executed.

- Virtual methods enable you to work with groups of related objects in a uniform way.

 - The derived class may override virtual members in the base class, defining new behavior.
 - The derived class inherit the closest base class method without overriding it, preserving the existing behavior but enabling further derived classes to override the method.
 - The derived class may define new non-virtual implementation of those members that hide the base class implementations.

