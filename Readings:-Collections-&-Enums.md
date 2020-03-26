**Collections (C#)**

 - Collections provide a more flexible way to work with groups of objects.

-  the group of objects you work with can grow and shrink dynamically as the needs of the application change.

-  For some collections, you can assign a key to any object that you put into the collection so that you can quickly retrieve the object by using the key.

- A collection is a class, so you must declare an instance of the class before you can add elements to that collection.

- A generic collection enforces type safety so that no other data type can be added to it

- When you retrieve an element from a generic collection, you do not have to determine its data type or convert it.

**Enums**

- An enumeration type (or enum type) is a value type defined by a set of named constants of the underlying integral numeric type.

- use the enum keyword and specify the names of enum members:

`enum Season`
`{`
    `Spring,`
    `Summer,`
    `Autumn,`
    `Winter`
`}`

- By default, the associated constant values of enum members are of type int;

- they start with zero and increase by one following the definition text order.

- You can explicitly specify any other integral numeric type as an underlying type of an enumeration type.

 `enum ErrorCode : ushort`
`{`
    `None = 0,`
    `Unknown = 1,`
    `ConnectionLost = 100,`
    `OutlierReading = 200`
`}`

- You cannot define a method inside the definition of an enumeration type.

- 