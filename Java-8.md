New Features Introduced in Java 8!!

1. **forEach() method in Iterable interface** : Provides an easier way to iterate through a collection. The list API further provides an handle for streaming the output, like filtering output based on criteria. The For Each method accepts an object type action(Consumer for list and BiConsumer for Map type), which allows us to separate the business logic from the iteration logic. <BR>See example - **Java8ForEachExample.java**

1. **default and static methods in Interfaces** : In order to add the stream method (or any others) to the core Collections API, Java needed another new feature, Default methods (also known as Defender Methods or Virtual Extension methods). This way they could add new methods to the List interface for example without breaking all the existing implementations (backwards compatibility). Default methods can be added to any interface. Like the name implies, any class that implements the interface but does not override the method will get the default implementation. In the unlikely case that your class implements two or more interfaces that define the same default method, Java will throw a compilation error. You will need to override the method and choose from one of the methods.<br>
Although not strictly related to default methods, the ability to add static methods to interfaces is a similar change to the Java language.However the static methods are not inherited by the implementing classes.<BR>See example - **com.edu.abhi.java8.defaultmethod**

3. **Functional Interfaces**: An interface with exactly one abstract method becomes Functional Interface. We don’t need to use @FunctionalInterface annotation to mark an interface as Functional Interface. @FunctionalInterface annotation is a facility to avoid accidental addition of abstract methods in the functional interfaces. One of the major benefits of functional interface is the possibility to use lambda expressions to instantiate them. <BR>See example - **com.edu.abhi.java8.functionalInterface**


1. **Java Stream API for Bulk Data Operations on Collections**: The Stream interface is located in the java.util.stream package. It represents a sequence of objects somewhat like the Iterator interface. However, unlike the Iterator, it supports parallel execution. The Stream interface supports the map/filter/reduce pattern and executes lazily, forming the basis (along with lambdas) for functional-style programming in Java 8.<BR>
The most obvious way to create a stream is from a Collection.<BR>
The Collection interface has two default methods on it for creating streams:
 
          stream(): Returns a sequential Stream with the collection as its source.

          parallelStream(): Returns a possibly parallel Stream with the collection as its source.
The ordering of the Stream relies on the underlying collection just like an Iterator. <BR>See example - **Java8StreamExample.java**

1. **Java Time API**: Java 8 comes with the java.time package that will streamline handling of time in Java. It has some sub-packages java.time.format that provides classes to print and parse dates and times and java.time.zone provides support for time-zones and their rules. <BR>Examples : https://dzone.com/articles/deeper-look-java-8-date-and

1. **Collection API improvements** <BR>
--> forEachRemaining(Consumer action) To perform the given action for each remaining element until all elements have been processed or the action throws an exception. The forEachRemaining() method takes an action on each element of the collection that has not been accessed by the iterator yet. Valid only for an Iterator<BR>
--> removeIf(Predicate filter) To remove all of the elements of this collection that satisfy the given predicate. Valid only for a list.<BR>
--> spliterator() Spliterator can be used to split given element set into multiple sets so that we can perform some kind of operations/calculations on each set in different threads independently, possibly taking advantage of parallelism. It is designed as parallel analogue of Iterator. The method returning Spliterator instance that can be used to traverse elements sequentially or parallel.<BR>
--> replaceAll(), compute(), merge()<BR>
--> See Example **Java8CollectionsAPI.java** 

1. **Concurrency API improvements**

1. **Java IO improvements**

1. **Miscellaneous Core API improvements**

1. **Parallel operations**

1. **Java + JavaScript = ❤**

1. **Concurrent accumulators**

https://www.tutorialspoint.com/java8/java8_overview.htm

https://leanpub.com/whatsnewinjava8/read

http://www.journaldev.com/2389/java-8-features-with-examples




