**Singleton** - Singleton pattern restricts the instantiation of a class and ensures that only one instance of the class exists in the java virtual machine.
- Basic
- ThreadSafe
- As Enum
- Thread Safe with Holder static class.

**Adaptor** - An adapter allows two incompatible interfaces to work together. This is the real-world definition for an adapter. Interfaces may be incompatible, but the inner functionality should suit the need. The Adapter design pattern allows otherwise incompatible classes to work together by converting the interface of one class into an interface expected by the clients.

**Chain of Responsibility** - Each processing object contains logic that defines the types of command objects that it can handle; the rest are passed to the next processing object in the chain.

**Facade** - A facade is an object that provides a simplified interface to a larger body of code.

**Factory** - A creational pattern that uses factory methods to deal with the problem of creating objects without having to specify the exact class of the object that will be created.

**Abstract Factory** - The essence of the Abstract Factory Pattern is to "Provide an interface for creating families of related or dependent objects without specifying their concrete classes.

**Decorator** - 

**Observer** - 

**Strategy** - 

### Must Remember

- Favor Composition over Inheritance - 
- Encapsulate what varies - principle of making variable and methods private by default and increasing access step by step e.g. from private to protected and not public.
- Open Closed principle  - Classes, methods or functions should be Open for extension (new functionality) and Closed for modification. In Simple language Open closed design principles says that new functionality should be added by introducing new classes, methods or fields instead of modifying already tried and tested code. One of the way to achieve this is Inheritance where class is extended to introduce new functionality on top of inherited basic features.
- Single Responsibility Principle - There should not be more than one reason for a class to change or a class should always handle single functionality. 
- Programming for Interface not implementation - Always program for interface and not for implementation this will lead to flexible code which can work with any new implementation of interface. So use interface type on variables, return types of method or argument type of methods in Java. 
- Delegation principle  - Don’t do all stuff by yourself, delegate it to respective class.
