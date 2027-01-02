## Must Prepare

#### 1. What are the four pillars of OOP? Explain each with a real-world example.

1. Encapsulation means wrapping data and methods into a single unit and restricting direct access to data.
2. Inheritance allows one class to acquire the properties and methods of another class.
3. Polymorphism means one thing can take multiple forms. In Java, it is achieved through method overloading and method overriding.
4. Abstraction means hiding implementation details and showing only essential functionality.

---

#### 2. What is the difference between abstraction and encapsulation?

Abstraction focuses on hiding implementation details and showing only essential functionality, whereas encapsulation focuses on wrapping data and methods into a single unit and controlling access to the data.

---

#### 3. What is encapsulation, and how do you achieve it in Java?

Encapsulation is an OOP principle that combines data and methods into a single unit and restricts direct access to the data.
<br>
In Java, we achieve encapsulation by declaring variables as private and providing public getters and setters to access or modify them.

---

#### 4. What is a constructor?

A constructor is a special member of a class that is used to initialize an object. It has the same name as the class and does not have a return type.

---

#### 5. When is a constructor called?

A constructor is called automatically when an object is created using the `new` keyword. It is used to initialize the object's state.

---

#### 6. What are the different types of constructors in Java?

There are two main types of constructors in Java: default constructors and parameterized constructors.
<br>
A default constructor is provided by the compiler when we do not define any constructor in a class. A parameterized constructor accepts parameters to initialize an object with specific values.

---

#### 7. Can a constructor be overloaded?

Yes, a constructor can be overloaded by defining multiple constructors with different parameter lists in the same class.

---

#### 8. Can a constructor be inherited or overridden?

No, constructors cannot be inherited or overridden in Java

---

#### 9. Can a constructor be private?

Yes, a constructor can be private. It is used to restrict object creation from outside the class.

---

#### 10. Can we call one constructor from another constructor?

Yes, we can call one constructor from another constructor using this().

---

#### 11. What is the difference between a constructor and a method?

A constructor is used to initialize an object and has the same name as the class. A method is used to perform a specific task and can have any valid name. A constructor has no return type, whereas a method can have a return type or `void`.

---

#### 12. what is `this` keyword?

In Java, the `this` keyword refers to the current object. It is used to access the current object's instance variables and methods, and to call another constructor of the same class using `this()`.

---

#### 13. Why doesn't Java support multiple inheritance with classes?

Java does not support multiple inheritance with classes to avoid ambiguity, especially the diamond problem.

---

#### 14. What is the diamond problem ?

In Java, the diamond problem with interfaces occurs when a class implements two interfaces that have the same default method. The class must override that method to resolve the ambiguity.

---

#### 15. What is the 'super' keyword?

In Java, the `super` keyword is used to refer to the immediate parent class object. It is used to access parent class variables and methods, and to call the parent class constructor using `super()`.

---

#### 16. What is the difference between method overloading and method overriding?

Method overloading means defining multiple methods with the same name but different parameter lists in the same class. It is also a compile-time polymorphism.
<br>
Method overriding occurs when a child class provides its own implementation of a method inherited from the parent class, using the same method signature. It is also called runtime polymorphism.

---

#### 17. What is the difference between Compile Time Polymorphism and Run Time Polymorphism?

Compile-time polymorphism is resolved by the compiler and is achieved through method overloading. Runtime polymorphism is resolved at runtime and is achieved through method overriding.

#### 18. What are the rules for method overriding?

The method must have the same name and parameters, and its return type must be the same or compatible. The child method cannot have more restrictive access than the parent method.

#### 19. Can you override `static`, `private`, or `final` methods?

We cannot override static methods because they are hidden, not overridden. We cannot override private methods because they are not inherited, and we cannot override final methods final keyword prevents methods to being overridden.

---

#### 20. What is the difference between an abstract class and an interface, and when would you choose each?

An abstract class can have both abstract and concrete methods, instance variables, and constructors, whereas an interface defines a contract that a class must follow and can also have default and static methods.
<br>
I would choose an abstract class when related classes share common state and behavior. I would choose an interface when different classes need to follow the same contract.

---

#### 21. What are `default` and `static` methods in interfaces?

A default method in an interface is a method that has a body and provides a default implementation.
<br>
static method in an interface also has a body, but it belongs to the interface itself and is called using the interface name.

---

#### 22. What are the four access modifiers in Java?

The four access modifiers in Java are `public`, `protected`, default, and `private`. They control the visibility and accessibility of classes, methods, variables, and constructors.

---

#### 23. what are the mean of each access modifier?

Public members can be accessed from anywhere, private members can be accessed only within the same class, and default members can be accessed only within the same package. Protected members can be accessed within the same package and also from subclasses in different packages.

---

#### 24. What does the `static` keyword mean?

The static keyword means that a variable or method belongs to the class rather than an object.

---

#### 25. How is the `final` keyword used with variables, methods, and classes?

The final keyword is used in three ways in Java. When we use final with a variable, we cannot reassign its value after initialization. When we use it with a method, the method cannot be overridden by a child class. When we use it with a class, the class cannot be inherited.

---

#### 26. What is the difference between `==` and `equals()`?

The equals() method is used to compare the content of objects, The == operator compares values for primitive data types, but for objects, it compares their references.

---

#### 27. What are upcasting and downcasting?

Upcasting is converting a subclass reference to a superclass reference. It happens automatically in Java.
<br>
Downcasting is converting a superclass reference to a subclass reference. It requires explicit casting

---

#### 28. What is the difference between composition and inheritance?

Inheritance represents an “is-a” relationship, where a child class inherits properties and methods from a parent class. Composition represents a “has-a” relationship, where a class contains an object of another class. For example, a Dog is an Animal, so we can use inheritance. A Car has an Engine, so we can use composition. Composition is often preferred because it provides more flexibility, reduces tight coupling between classes.

---

#### 29. What is a static block?

In Java, a static block is a block of code that executes only once when the class is loaded. It is mainly used to initialize static variables.

---

#### 30. How do you create an immutable class in Java?

To create an immutable class in Java, we declare the class as `final`, make all fields `private` and `final`, initialize them through a constructor, and provide no setter methods. We should also make defensive copies of mutable objects to prevent their state from being changed.

---

#### 31. What do you mean by defensive copies ?

Defensive copies are copies of mutable objects created to protect an object's internal state from external modifications.

#### 32. What is an inner class in java?

An inner class in Java is a non-static class declared inside another class. It can access all members of the outer class, including its private members.

---

#### 33. What are the types of inner classes in Java?

There are four types of nested classes in Java:

1. **Member Inner Class:** A non-static class declared inside another class.
2. **Static Nested Class:** A static class declared inside another class.
3. **Local Inner Class:** A class declared inside a method or block.
4. **Anonymous Inner Class:** A class without a name that is declared and instantiated at the same time.

#### 34. What is an anonymous class?

An anonymous class in Java is a class without a name that is declared and instantiated at the same time. It is used to provide a one-time implementation of an interface or an abstract class.

---

#### 35. What is the difference between `final`, `finally`, and `finalize`?

**final:** A keyword used with variables, methods, and classes. A final variable cannot be reassigned, a final method cannot be overridden, and a final class cannot be inherited.
<br>
**finally:** A block used with exception handling. It generally executes whether an exception occurs or not.
<br>
**finalize():** A method that was traditionally called by the garbage collector before reclaiming an object. It is deprecated and should not be used in modern Java.

---

#### 36. What is method hiding?

Method hiding occurs in Java when a subclass defines a static method with the same name and signature as a static method in its parent class. The subclass method hides the parent class method rather than overriding it.

---

#### 37. What is the relationship between equals() and hashCode()?

In Java, equals() and hashCode() are related methods used to compare objects. If two objects are equal according to equals(), they must have the same hash code. However, two objects with the same hash code are not necessarily equal.

---

#### 38. Is java 100% Object Oriented?

No, Java is not 100% object-oriented because it supports primitive data types like `int`, `char`, `boolean`, and `double`, which are not objects. Java also supports static members that belong to a class rather than individual objects.

---

#### 39. Execution's order: static block, instance block, constructor

1. Static block: Executes once when the class is loaded.
2. Instance initialization block: Executes every time an object is created.
3. Constructor: Executes after the instance initialization block.

---

#### 40. Can we overload a method only changing by return type?

No, we cannot overload a method by changing only its return type. Method overloading requires a different parameter list, such as a different number, type, or order of parameters.

---

#### 41. What is Object class?

The Object class is the root class. Every class in Java directly or indirectly inherits from the Object class. It provides common methods such as toString(), equals(), hashCode(), and getClass().

---

#### 42. What is toString()?

In Java, toString() is a method of the Object class that returns the string representation of an object.

---

#### 43. What is getClass()?

In Java, `getClass()` is a method of the `Object` class that returns the runtime class of an object. It is used to get information about the object's actual class at runtime.

---

#### 44. What is hashCode()?

In Java, `hashCode()` is a method of the `Object` class that returns an integer value called the hash code of an object. It is mainly used by hash-based collections like `HashMap` and `HashSet` to organize and locate objects efficiently.

---

#### 45. What is the difference between Association, aggregation and composition?

Association, aggregation and composition are three types of relationships between objects. The main difference is how much one object depends on the other.
<br>
Association means One object uses or knows another object, but both can live independently. For example, a teacher and a student.
<br>
Aggregation is a "has-a" relationship. One object contains another object but both can live independently. For example, a department has teachers. If the department is closed, the teachers still exist.
<br>
Composition is also a "has-a" relationship. One object contains another object but both can't live independently. For example, a car and engine.

---

#### 46. What are types of inheritance?

There are five types of inheritance in object-oriented programming:

1. **Single Inheritance:** One child class inherits from one parent class.
2. **Multilevel Inheritance:** A class inherits from a child class, forming a chain of inheritance.
3. **Hierarchical Inheritance:** Multiple child classes inherit from one parent class.
4. **Multiple Inheritance:** One child class inherits from multiple parent classes.
5. **Hybrid Inheritance:** A combination of two or more types of inheritance.

Java supports single, multilevel, and hierarchical inheritance through classes. Multiple and hybrid inheritance can be achieved using interfaces, but not through classes alone.

---

#### 47. Why interface allowed for multiple inheritance?

Java allows multiple inheritance through interfaces because interfaces mainly define contracts rather than storing object data.

---

#### 48. What is an object-oriented paradigm?

Object-oriented paradigm is a programming approach in which we design applications using classes and objects.

---

#### 49. What is Class in Java?

A class in Java is a blueprint or template used to create objects. It defines the properties and behaviours of objects using variables and methods.

---

#### 50. What is an Object?

An object in Java is an instance of a class.

---

#### 51. What is the difference between Procedural Programming and OOP?

Procedural programming is a programming approach that focuses on functions and step-by-step instructions to perform tasks.
<br>
Object-oriented programming focuses on classes and objects, where data and methods are combined together.

---

#### 52. What is an interface?

An interface in Java is a contract. It specifies what methods a class should provide.
<br>
We use the interface keyword to declare an interface and the implements keyword to implement it.

---

#### 53. How much memory does a class occupy?

There is no fixed memory size for a class in Java. It depends on the class definition and its metadata.

---

#### 54. Is it always necessary to create objects from class?

No, it is not always necessary to create an object from a class in Java. We can access static variables and static methods directly using the class name without creating an object.

---

#### 55. What is the difference between shallow copy and deep copy?

Shallow copy creates a new object, but the nested objects are shared between the original object and the new object.
<br>
Deep copy creates a new object along with separate copies of its nested objects.

---

#### 56. What is the purpose of a default constructor?

The purpose of a default constructor is to initialize an object when it is created without passing any arguments.
<br>
If we don't define any constructor in a class, the Java compiler automatically provides a default constructor.
<br>
It initializes instance variables with their default values.

---

#### 57. What do you understand by copy constructor in Java?

A copy constructor is a constructor that accepts an object of the same class as an argument and creates a new object by copying its data.
<br>
Java does not provide a built-in copy constructor. We have to define it manually.

---

#### 58. Where and how can you use a private constructor?

A private constructor is used to restrict object creation from outside the class.
<br>
It is commonly used in the Singleton Design Pattern to ensure that only one object is created.
<br>
It is also used in utility classes where we only need static methods and don't want anyone to create objects of that class.

---

#### 59. Give some features of the Interface.

Some important features of an interface in Java are:

1. It provides abstraction.
2. A class can implement multiple interfaces.
3. It can contain abstract, default, static, and private methods.
4. Variables in an interface are public, static, and final by default.
5. We cannot create objects of an interface directly.

---

#### 60. What is a marker interface?

A marker interface is an interface that does not contain any methods or fields. It is used to provide special information about a class to the JVM. For example Serializable and Cloneable are marker interfaces.

---

#### 61. What is the ‘IS-A‘ relationship in OOPs Java?

IS-A relationship represents inheritance in Java. It means one class is a type of another class. For example, Dog IS-A Animal. We achieve this relationship using the extends keyword.

---

#### 62. Can the constructor be inherited?

No, constructors cannot be inherited in Java.
<br>
However, a child class constructor can call the parent class constructor using the super() keyword.

---

#### 63. Can we change the scope of the overridden method in the subclass?

Yes, we can change the access level of an overridden method in a subclass, but we cannot reduce its visibility.
<br>
We can keep the same access level or increase its visibility.
