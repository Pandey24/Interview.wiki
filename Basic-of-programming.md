### Difference between association, aggregation, and composition.
reference: [association-and-composition](https://www.tutorialsteacher.com/csharp/association-and-composition)
Association, Aggregation, and Composition are three concepts in object-oriented programming that describe relationships between classes and objects. They define how one class is related to another and how instances of classes interact with each other. Here's an overview of the differences between these concepts:

### Association 
Association relationship is referred to as **"uses a"** relationship where a class uses another class to perform some operation. In association, both classes can exist independently where nobody is the owner of another.It represents bi-directional relationship between two classes 
Multiplicity: It describes the number of objects participating in the association and their cardinality (e.g.,** one-to-one, one-to-many, many-to-many**).
Example: Consider two classes, Student and Course. An association between them could represent the fact that students are enrolled in courses.

```c#
// Association Example
public class Student
{
    public string Name { get; set; }
    // Other properties and methods...

    // Reference to another class
    public Course EnrolledCourse { get; set; }
}

public class Course
{
    public string CourseName { get; set; }
    // Other properties and methods...
}

// Usage
var student = new Student { Name = "John Doe" };
var course = new Course { CourseName = "Programming 101" };

// Establishing association
student.EnrolledCourse = course;
```
### Aggregation
Aggregation is another category of **"has a"** relationship where a class can contain other classes as properties but those classes can exist independently.
aggregation is a special form of association where **one class is part of another class but one part can exist independently of the whole**.
Multiplicity: Similar to association, it defines the cardinality of the relationship.
Ownership: The aggregated class does not own the objects it is associated with. They can exist independently.
Example: A university Department may have multiple Professors. Professors can exist independently of the department.
```c#
// Aggregation Example
public class Department
{
    public string DepartmentName { get; set; }
    // Other properties and methods...

    // Collection of Professors
    public List<Professor> Professors { get; set; } = new List<Professor>();
}

public class Professor
{
    public string Name { get; set; }
    // Other properties and methods...
}

// Usage
var department = new Department { DepartmentName = "Computer Science" };
var professor1 = new Professor { Name = "Dr. Smith" };
var professor2 = new Professor { Name = "Dr. Johnson" };

// Establishing aggregation
department.Professors.Add(professor1);
department.Professors.Add(professor2);

```
### Composition
Composition is referred to as** "has a" **relationship. Composition relationship is formed when a class has a reference to another class as an instance property.
In the composition relationships, a class that contains the reference to another class is the parent (owner) of that child class. The child class without parent class doesn't exist.
Definition: Composition is a stronger form of aggregation where the lifetime of the part is dependent on the whole. **If the whole is destroyed, all its parts are also destroyed.**
Multiplicity: Like aggregation, composition also defines the cardinality of the relationship.
Ownership: The composed class owns the objects it is associated with, and they cannot exist independently.
Example: Consider a Car composed of an Engine and Wheels. If the car is destroyed, the engine and wheels are also destroyed.
```C#
// Composition Example
public class Car
{
    public Engine CarEngine { get; private set; }
    public List<Wheel> Wheels { get; private set; }

    // Constructor to initialize the composed parts
    public Car()
    {
        CarEngine = new Engine();
        Wheels = new List<Wheel> { new Wheel(), new Wheel(), new Wheel(), new Wheel() };
    }
}

public class Engine
{
    // Engine properties and methods...
}

public class Wheel
{
    // Wheel properties and methods...
}

// Usage
var myCar = new Car();
// The Car owns the Engine and Wheels, and they cannot exist independently.

```

#### Cohesion
<html>
<body>
<!--StartFragment--><html><head></head><body><p>Excellent question — <strong>cohesion</strong> is a fundamental software design principle that directly affects <strong>maintainability</strong>, <strong>readability</strong>, and <strong>testability</strong> of your code.</p>
<hr>
<h2>🔷 What is <strong>Cohesion</strong>?</h2>
<p><strong>Cohesion</strong> refers to <strong>how closely related and focused</strong> the responsibilities of a single class or module are.</p>
<hr>
<h2>🔹 High Cohesion</h2>
<ul>
<li>
<p>A class <strong>has one clear responsibility</strong>.</p>
</li>
<li>
<p>All its methods and data are <strong>closely related</strong> to that responsibility.</p>
</li>
<li>
<p>Easier to maintain, understand, reuse, and test.</p>
</li>
</ul>
<p>✅ <strong>Desirable</strong> in software design.</p>
<hr>
<h2>🔹 Low Cohesion</h2>
<ul>
<li>
<p>A class <strong>tries to do too many unrelated things</strong>.</p>
</li>
<li>
<p>Methods are not related to each other conceptually.</p>
</li>
<li>
<p>Harder to maintain, debug, and extend.</p>
</li>
</ul>
<p>❌ <strong>Should be avoided</strong> — violates the <strong>Single Responsibility Principle</strong> (SRP) from SOLID.</p>
<hr>
<h2>🔷 Difference Between High and Low Cohesion</h2>

Aspect | High Cohesion | Low Cohesion
-- | -- | --
Purpose | Focused and related functionality | Scattered and unrelated responsibilities
Maintainability | Easy | Difficult
Reusability | High | Low
Testability | High | Low
Follows SRP | ✅ Yes | ❌ No


<hr>

High Cohesion Example (✅ Good Design)
```c#
public class InvoicePrinter
{
    public void PrintInvoice(Invoice invoice)
    {
        // Only responsible for printing invoice
        Console.WriteLine($"Invoice Amount: {invoice.Amount}");
    }
}
```
Low Cohesion Example (❌ Bad Design)
```c#
public class InvoiceManager
{
    public void SaveInvoice(Invoice invoice)
    {
        // Save to database
    }

    public void PrintInvoice(Invoice invoice)
    {
        // Print logic
    }

    public void SendInvoiceEmail(Invoice invoice)
    {
        // Email logic
    }
}
```
Explanation:
This class does too many things:

Saves data,

Prints invoices,

Sends emails.

➤ These tasks are unrelated and should be in separate classes. This class has low cohesion and violates SRP.
 How to Achieve High Cohesion
Follow Single Responsibility Principle.

Group related behavior in the same class or module.

Move unrelated behavior into separate classes or services.

Use naming to make intent clear (e.g., InvoiceEmailSender, InvoiceRepository, etc.).


<!--StartFragment--><html><head></head><body>
  | High Cohesion | Low Cohesion
-- | -- | --
Responsibility | One clear task | Many unrelated tasks
Maintenance | Easy | Hard
Testability | High | Low
Example | InvoicePrinter | InvoiceManager (doing printing, emailing, saving)


<p>Would you like me to help refactor a real class from your codebase to improve cohesion?</p></body></html><!--EndFragment-->
</body>
</html>

### Coupling and Cohesion - Software Engineering
Coupling refers to the degree of interdependence between software modules. High coupling means that modules are closely connected and changes in one module may affect other modules. Low coupling means that modules are independent, and changes in one module have little impact on other modules.
Cohesion refers to the degree to which elements within a module work together to fulfill a single, well-defined purpose. High cohesion means that elements are closely related and focused on a single purpose, while low cohesion means that elements are loosely related and serve multiple purposes.

https://www.geeksforgeeks.org/software-engineering/software-engineering-coupling-and-cohesion/
