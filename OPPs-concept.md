**OOP (Object-Oriented Programming)**

**Q. What is OOP?**  
A. Object-Oriented Programming (OOP) is a programming paradigm that is based on the concept of classes and objects.

**Q. Why do we need OOP?**  
A. OOP helps us think in terms of real-world examples. It provides a clear structure to programs, which facilitates understanding and enhances collaboration among developers. For example, think of a hospital setting with patients, doctors, and their relationships.

**Advantages of OOP:**  
- Reusability of code through inheritance  
- Flexibility of code via polymorphism  
- Security through encapsulation  
- Easy scalability from small to large applications  
- Simplified troubleshooting  

**Q. What are the main features/principles/pillars of OOP?**  
A. The principles of OOP can be summarized as A.P.I.E:  
1. **Abstraction:** Hides unnecessary details and shows only what is essential.  
2. **Polymorphism:** One name can have multiple forms or behaviors.  
3. **Inheritance:** Represents a parent-child relationship between classes.  
4. **Encapsulation:** Hides complexity by wrapping code and data together.

**Q. What is a class and what is an object?**  
A. A class is a blueprint or logical structure that defines a type of object. An object is an instance of a class that represents the properties defined by the class and occupies space in memory.

**Types of Inheritance:**  
- **Single Inheritance:** Involves one base class and one derived class.  
- **Multilevel Inheritance:** A class is derived from another derived class.  
- **Multiple Inheritance:** A derived class inherits from multiple base classes.  
- **Hierarchical Inheritance:** One base class has multiple derived classes.

 ![image](https://github.com/user-attachments/assets/d18b191f-2c5c-4da0-98bd-c824fb9e5562)

**Q. What is the difference between encapsulation and abstraction?**  
A. Abstraction occurs during the design phase, focusing on showing only what is necessary to the outside world, while encapsulation takes place at the execution level. We use encapsulation (through private, public, and protected access modifiers) to implement abstraction. 

- **Encapsulation:** Combines code and data into a single unit, hiding certain variables or implementations that may change frequently in a class to prevent direct access by outsiders. It addresses problems at the implementation level.  
- **Abstraction:** Emphasizes showing only the essential functionalities while hiding the internal workings (e.g., .NET string functions). It focuses more on what an object does rather than how it does it, providing a generalized view of classes and solving problems at the design level.

**Q. What are the different types of polymorphism? Explain each.**  
A. Polymorphism means "one name, many forms."  
Types of polymorphism include:  
1. **Static/Compile-time Polymorphism:** Resolved at compile time, typically implemented using method overloading.  
2. **Dynamic/Run-time Polymorphism:** Resolved at runtime, typically implemented using method overriding.  

### Difference between

Difference between Encapsulation and Abstraction

Aspect | Encapsulation | Abstraction
-- | -- | --
Purpose | To hide internal state and protect data | To hide complexity and show only relevant details
Focus | How the object does something | What the object does
Access | Achieved using access modifiers (private, public, protected) | Achieved using abstract classes, interfaces, or methods
Example | Keeping variables private, exposing them via get/set | Hiding implementation details and exposing behavior via interface or abstract class

Similarity
Both are about hiding things:

Encapsulation hides data/internal implementation.

Abstraction hides complexity/logic.

Both contribute to loose coupling, maintainability, and security in code.

Overloading and  Overriding

![image](https://github.com/user-attachments/assets/2c93a02e-6bec-4c99-bd9a-9569db4c7cff)

Overriding and Hiding

![image](https://github.com/user-attachments/assets/faa330c5-0454-4e45-9ce9-785895970052)

 New, Override and virtual keyword
![image](https://github.com/user-attachments/assets/d858cf6f-2722-4391-a422-f3b158e63f58)


Virtual, Abstract and override method

![image](https://github.com/user-attachments/assets/fa373ed2-291e-4169-b7c1-e0c03bada39a)

Abstract and interface are different 

![image](https://github.com/user-attachments/assets/4001373f-db56-4157-8212-de2d8b86e1db)

***

### difference between Interface & abstract class
reference [abstraction](https://www.tutorialsteacher.com/csharp/abstraction)
[difference-between-abstract-class-and-interface](https://www.geeksforgeeks.org/difference-between-abstract-class-and-interface-in-c-sharp/)

The dictionary meaning of abstraction is "existing as an idea, feeling, or quality, not as a material object.
### Abstract class
An abstract class is a class that cannot be instantiated on its own.
It may contain abstract methods (methods without a body) that must be implemented by derived classes.
It can also have concrete methods with a defined implementation.
Abstract classes can have fields (variables) that store data.
They may also have constructors, properties, and methods with or without implementation.
Abstract classes support both abstraction and encapsulation.
They provide a way to define a common base class for related classes.

**Use Cases:**
When you want to provide a common base class with some default functionality.**
When you want to use fields in your base class.
When there is a "is-a" relationship between the base class and its derived classes.
### Interface:
An interface is a contract that defines a set of methods and properties that a class must implement.
Interfaces cannot have fields, constructors, or any implementation details.
Interfaces do not store any data. They only define the structure that implementing classes must follow.
Interfaces support multiple inheritances. A class can implement multiple interfaces.
They enforce a clear separation of concerns, as they only declare method signatures without providing any implementation.

**Use Cases:**
When you want to define a contract that multiple unrelated classes can implement.
When you want to achieve a higher level of abstraction.
When there is a "can-do" relationship, indicating what a class can do rather than what it is.
When to Use Each:
Use an abstract class when you have a common base class with shared functionality and when there is an "is-a" relationship.
Use an interface when you want to enforce a contract without providing any implementation details and when there is a "can-do" relationship.
**Key Differences:**

"Is-a" Relationship:
Represents an inheritance hierarchy.
Implies a more general to specific relationship (e.g., Animal -> Mammal -> Dog).
Typically achieved through class inheritance.

"Can-do" Relationship:
Represents a set of capabilities or behaviors.
Focuses on what an object can do rather than what it is.
Achieved through interfaces, allowing unrelated classes to share common functionality.
```c#
//Example of Is a relation
class Car { /*...*/ }
class SportsCar : Car { /*...*/ }

//Example of Can do relation
interface IFlyable { void Fly(); }

class Bird : IFlyable { public void Fly() { /*...*/ } }
class Airplane : IFlyable { public void Fly() { /*...*/ } }

```













 

 
