### C# programming interview questions

 * Set order of { 1, 0, 1, 0, 0, 1 } without using pre-built function, using a while loop  - 2025 in LTIMindTree
```c#
// using swap in same loop
using System;

public class Program
{
    public static void Main(string[] args)
    {
        int[] array = { 1, 0, 1, 0, 0, 1 };
        int right = array.Length - 1;
        int left = 0;

        while (right > left)
        {
            if (array[left] == 1 && array[right] == 0)
            {
                // Correct swap
                int temp = array[left];
                array[left] = array[right];
                array[right] = temp;

                left++;
                right--;
            }
            else if (array[left] == 0)
            {
                left++;
            }
            else if (array[right] == 1)
            {
                right--;
            }
        }

        foreach (int i in array)
        {
            Console.WriteLine(i);
        }
    }
}

```
* Reverse String (manual loop)
```c#
public class Program
{
    public static void Main()
    {
        string input = "Hello";
        string reversed = "";

        // Loop from end to start
        for (int i = input.Length - 1; i >= 0; i--)
        {
            reversed += input[i];   // append character
        }

        Console.WriteLine(reversed);  // Output: "olleH"
    }
}
```
* Extension Method Example

```
// Step 1: Create a static class
public static class StringExtensions
{
    // Step 2: Define a static method with 'this' before first parameter
    public static bool IsCapitalized(this string str)
    {
        if (string.IsNullOrEmpty(str)) return false;
        return char.IsUpper(str[0]);
    }
}

```
* Create a generic class for crud
```c#
// Domain classes
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
}

public class Product
{
    public int Id { get; set; }
    public string Title { get; set; }
}

// DbContext → knows all tables
public class AppDbContext : DbContext
{
    public DbSet<Employee> Employees { get; set; }
    public DbSet<Product> Products { get; set; }

    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
}

// Generic Repository
public class Repository<T> where T : class
{
    private readonly AppDbContext _context;
    private readonly DbSet<T> _dbSet;

    public Repository(AppDbContext context)
    {
        _context = context;
        _dbSet = _context.Set<T>();   // <-- EF knows which table based on T
    }

    public void Add(T entity)
    {
        _dbSet.Add(entity);
        _context.SaveChanges();
    }

    public void Update(T entity)
    {
        _dbSet.Update(entity);
        _context.SaveChanges();
    }

    public IEnumerable<T> GetAll()
    {
        return _dbSet.ToList();
    }
}

```
* create a simple queue when we add data it process the data(while adding it processed)
```c#
using System;
using System.Collections.Generic;

class Program
{
    // Queue to hold data
    static Queue<string> myQueue = new Queue<string>();

    static void Main()
    {
        // Add items (each will be processed immediately)
        AddAndProcess("Task 1");
        AddAndProcess("Task 2");
        AddAndProcess("Task 3");
    }

    // Function to add item and process it
    static void AddAndProcess(string item)
    {
        myQueue.Enqueue(item);
        Console.WriteLine($"Added: {item}");

        // Process immediately
        ProcessItem(myQueue.Dequeue());
    }

    static void ProcessItem(string item)
    {
        Console.WriteLine($"Processing: {item}");
    }
}

```

* Execution order of static and instance constructor
```c#
using System;

class Demo
{
    // Static constructor
    static Demo()
    {
        Console.WriteLine("Static Constructor Called");
    }

    // Instance constructor
    public Demo()
    {
        Console.WriteLine("Instance Constructor Called");
    }

    // Instance method
    public void Show()
    {
        Console.WriteLine("Show Method Called");
    }
}

class Program
{
    static void Main()
    {
        Console.WriteLine("Main Started");

        // First object
        Demo obj1 = new Demo();
        obj1.Show();

        // Second object
        Demo obj2 = new Demo();
        obj2.Show();

        Console.WriteLine("Main Ended");
    }
}

```
![image](https://github.com/user-attachments/assets/8d68fffd-444a-41e8-b5d9-88a29c291c30)

#### Output of below program (method hiding)  - Tech mahindra 2025
 
```c#
class baseclass
{
    public void func1() {}             // normal method
    public virtual void func2() {}     // virtual (can override)
    public virtual void func3() {}     // virtual (can override)
}

class derivedclass : baseclass
{
    new public void func1() {}         // hides base func1
    public override void func2() {}    // overrides base func2
    public new void func3() {}         // hides base func3 (NOT override!)
}

class Program
{
    static void Main(string[] args)
    {
        baseclass b = new derivedclass();
        b.func1();   // ?
        b.func2();   // ?
        b.func3();   // ?
    }
}
```
