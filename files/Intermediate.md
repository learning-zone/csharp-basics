# C# Basics

> *Click &#9733; if you like the project. Your contributions are heartily ♡ welcome.*

<br>

## Related Topics

* *[ADO.NET](https://github.com/learning-zone/csharp-basics/blob/main/ado.net.md)*
* *[ASP.NET Core](https://github.com/learning-zone/csharp-basics/blob/main/asp-net-core.md)*
* *[C# Multiple Choice Questions](https://github.com/learning-zone/csharp-basics/blob/main/dotnet-mcq.md)*
* *[C# Unit Testing](https://github.com/learning-zone/csharp-basics/blob/main/csharp-unit-test.md)*
* *[C# Design Patterns](https://github.com/learning-zone/csharp-basics/blob/main/csharp-dp.md)*
* *[C# Data Structures and Algorithms](https://github.com/learning-zone/csharp-basics/blob/main/csharp-ds.md)*
* *[React Basics](https://github.com/learning-zone/react-basics)*
* *[SQL Basics](https://github.com/learning-zone/sql-basics)*

<br>

## Table of Contents

## [L1: Fundamental (Entry-Level / Junior)](Fundamental.md)
Focus: Syntax, basic language constructs, and core type system.

* **Fundamentals**: Data types, variables, type system, and basic `C#` syntax.
* **Operators**: Arithmetic, comparison, logical, bitwise, and null-coalescing operators.
* **Control Flow**: Conditional statements (if/else, switch expressions) and loops (for, foreach, while).

## [L2: Intermediate (Junior-Mid / Developer)](Intermediate.md)
Focus: Object-oriented programming, collections, and common language features.

* [Classes and Structs](#-4-classes-and-structs): Fields, properties, constructors, methods, access modifiers, and records.
* [Inheritance and OOP](#-5-inheritance-and-oop): Base/derived classes, abstract classes, interfaces, and polymorphism.
* [Collections and Generics](#-6-collections-and-generics): List, Dictionary, HashSet, Stack, Queue, and IEnumerable.
* [File Handling](#-7-file-handling): StreamReader/Writer, File, Path, and Directory APIs.
* [Regular Expression](#-8-regular-expression): Regex patterns, matching, groups, and replacements.
* [Exception Handling](#-9-exception-handling): try/catch/finally, custom exceptions, and best practices.

## [L3: Advanced (Mid-Senior / Lead)](Advanced.md)
Focus: Concurrency, memory management, and advanced language features.

* **Delegates and Events**: Delegates, multicast delegates, events, and EventHandler patterns.
* **Lambda Expressions**: Func, Action, Predicate, expression trees, and closures.
* **Language Integrated Query (LINQ)**: LINQ operators, deferred execution, query syntax, and method chaining.
* **Asynchronous Programming and Multithreading**: Thread, Task, async/await, Parallel, and synchronization primitives.
* **Memory Management and Garbage Collection**: GC generations, IDisposable, finalizers, and memory pressure.

## [L4: Expert (Senior / Architect)](Expert.md)
Focus: Architecture, scalability, performance, and deployment strategies.

* **Advanced C# Features**: Reflection, source generators, unsafe code, and dynamic programming.
* **Performance and Optimization**: `Span<T>`, `Memory<T>`, object pooling, benchmarking, and profiling.
* **Microservices and Distributed Systems**: Service decomposition, gRPC, message brokers, and distributed patterns.
* **Architecture and Design Patterns**: Clean Architecture, CQRS, DDD, and enterprise integration patterns.
* **Deployment**: CI/CD pipelines, containerization, publishing profiles, and environment config.
* **.NET Core**: Middleware, DI container, configuration, hosted services, and ASP.NET Core internals.
* **Miscellaneous**: Reflection, attributes, source generators, and advanced `C#` patterns.

<br>

## # 4. CLASSES AND STRUCTS

<br>

## Q. What is object-oriented programming in C#?

**Object-Oriented Programming (OOP)** in C# is a programming paradigm that organizes code into **objects** and **classes**, making applications easier to develop, maintain, reuse, and scale. C# is a fully object-oriented language and supports that four core OOP principles: **Encapsulation**, **Abstraction**, **Inheritance** and **Polymorphism**. 

**Key principles:**

**1. Encapsulation (Data Hiding)** 

Bundles data and methods that operate on the data into a single unit called a class, and restricts direct access to some of the object\'s components. C# uses Access Modifiers to control access to object members and Properties to shield private variables.

```cs
public class Employee
{
    private decimal _salary; // Private field cannot be accessed directly outside

    public decimal Salary // Public property acts as a guard
    {
        get => _salary;
        set => _salary = value > 0 ? value : 0; // Validation logic
    }
}
```

- **Key C# Keywords**: `public`, `private`, `protected`, `internal`, `get`, `set`.

**2. Inheritance (Code Reuse)** 

Allows a class to inherit members (fields, methods, properties) from another class, promoting code reuse. C# allows a child class to inherit fields, properties, and methods from a single parent class using the `:` syntax.

```cs
public class User 
{ 
    public string Username { get; set; } 
}

// Admin inherits everything from User and adds a new field
public class Admin : User 
{ 
    public string AdminToken { get; set; } 
}
```

- **Key C# Keywords**: `base` (used to call parent constructor or parent methods).

**3. Polymorphism (Multi-Form Behaviors)**

Enables objects to be treated as instances of their parent class rather than their actual class, allowing for flexible and interchangeable code. C# supports Runtime Polymorphism via method overriding and Compile-time Polymorphism via method overloading.

```cs
public class Printer
{
    // Method Overloading (Compile-time)
    public void Print(string text) => Console.WriteLine(text);
    public int Print(int number) => number;

    // Method Overriding preparation (Runtime)
    public virtual void GetStatus() => Console.WriteLine("Online");
}

public class AdvancedPrinter : Printer
{
    // Overriding parent behavior
    public override void GetStatus() => Console.WriteLine("Online: Toner 80%");
}
```

- **Key C# Keywords**: `virtual`, `override`, `new` (to hide base members).

**4. Abstraction (Hiding Complexity)**

Hides complex implementation details and exposes only the necessary features of an object. C# hides complex internal mechanics by using Interfaces (pure structural design templates) and Abstract Classes (partial object structures)

```cs
public interface ISmartDevice
{
    void TurnOn(); // No implementation details allowed here
}

public class Smartphone : ISmartDevice
{
    public void TurnOn() => Console.WriteLine("Screen booting up...");
}
```

- **Key C# Keywords**: `interface`, `abstract`.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is a constructor in C# and what are its different types?

A **constructor** is a special method that is automatically called when an object of a class is created. Its primary purpose is to initialize the object\'s state (**fields/properties**). A constructor has the same name as the class and does not have a return type.

**Types of Constructors**

**1. Default (Parameterless) Constructor:**

A constructor that accepts no parameters. It initializes all internal fields to their default values (e.g., integers to `0`, booleans to `false`, references to `null`).

**Example:**

```cs
using System;

namespace CarApplication
{
    // 1. Define the class structure here
    public class Car
    {
        public string Model { get; set; }

        // Default Constructor
        public Car()
        {
            Model = "Unknown";
        }

        // Overriding ToString tells Console.WriteLine exactly what to print
        public override string ToString()
        {
            return $"Car Model: {Model}";
        }
    }

    // 2. Put executable code inside a Program class / Main method
    public class Program
    {
        public static void Main(string[] args)
        {
            Car c = new Car(); // Triggers the default constructor
            
            Console.WriteLine(c); // Output: Car Model: Unknown
        }
    }
}
```

**2. Parameterized Constructor:**

A constructor that accepts arguments. This allows you to pass specific data values to the object at the exact moment you create it.

**Example:**

```cs
using System;

namespace CarApplication
{
    public class Car
    {
        public string Model { get; set; }

        // Parameterized Constructor
        public Car(string modelName)
        {
            Model = modelName;
        }

        // Overriding ToString tells Console.WriteLine exactly what to print
        public override string ToString()
        {
            return $"Car Model: {Model}";
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            // Triggers the parameterized constructor, NOT default
            Car c = new Car("Sedan"); 
            
            // The actual console output will match your passed argument
            Console.WriteLine(c); // Actual Output: Car Model: Sedan
        }
    }
}
```

**3. Copy Constructor:**

C# does not have a native copy constructor keyword, but you create this pattern by passing an instance of the same class as a parameter to duplicate its data into a new instance.

**Example:**

```cs
using System;

namespace CarApplication
{
    public class Car
    {
        public string Model { get; set; }

        // 1. Parameterized Constructor (Needed to create the initial car1 object)
        public Car(string model)
        {
            Model = model;
        }

        // 2. Your Copy Constructor (Duplicates data from car1 into car2)
        public Car(Car standardCar)
        {
            Model = standardCar.Model;
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            // Triggers the Parameterized Constructor
            Car car1 = new Car("SUV");
            
            // Triggers your Copy Constructor
            Car car2 = new Car(car1); 

            // Verify both objects hold the same data independently
            Console.WriteLine($"car1 model: {car1.Model}"); // Output: SUV
            Console.WriteLine($"car2 model: {car2.Model}"); // Output: SUV
        }
    }
}
```

**4. Private Constructor:**

A constructor marked with the `private` access modifier. It prevents external code from creating instances of the class using the `new` keyword. This is heavily used in the **Singleton Design Pattern** or for utility classes containing only static methods.

**Example:**

```cs
public class DatabaseConnection
{
    // Private Constructor
    private DatabaseConnection() { }

    public static void Connect() => Console.WriteLine("Connected");
}
// Usage: DatabaseConnection db = new DatabaseConnection(); // ERROR: Inaccessible
```

**5. Static Constructor:**

A unique constructor used to initialize `static` data fields or perform actions that only need to happen once. It is executed automatically by the runtime **before** the very first instance is created or any static members are accessed. It cannot take access modifiers (`public`/`private`) and cannot take parameters.

**Example:**

```cs
public class Configuration
{
    public static string ConnectionString { get; set; }

    // Static Constructor
    static Configuration()
    {
        ConnectionString = "Server=MyServer;Database=MyDB;";
    }
}
```

**6. Constructor Chaining (`this()` / `base()`):**

Constructor Chaining in C# is a technique where one constructor calls another constructor within the same class (or from a parent class) using the `this` keyword. This eliminates duplicate code by centralizing initialization logic into a single constructor.

**Example:**

```cs
using System;

namespace ConstructorChaining
{
    public class Car
    {
        public string Model { get; set; }
        public string Color { get; set; }

        // 1. The Master Constructor (Handles the actual work)
        public Car(string model, string color)
        {
            Model = model;
            Color = color;
        }

        // 2. The Chained Constructor (Passes a default color "White" automatically)
        public Car(string model) : this(model, "White")
        {
            // No extra code needed here! Data is already sent to the master above.
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            // Only provide a model name; the chain fills in "White" automatically
            Car myCar = new Car("SUV");

            Console.WriteLine($"Model: {myCar.Model}, Color: {myCar.Color}");
            // Output: Model: SUV, Color: White
        }
    }
}
```

**7. Primary Constructors:**

Introduced in C# 12, Primary Constructors allow you to declare your constructor parameters directly in the class header line. This completely eliminates the boilerplate code of writing fields and assignments inside curly braces.

**Example:**

```cs
using System;

namespace PrimaryConstructorDemo
{
    public class Car
    {
        // 1. Declare standard properties
        public string Model { get; set; }
        public string Color { get; set; }

        // 2. Fall back to a traditional Parameterized Constructor
        public Car(string model, string color)
        {
            Model = model;
            Color = color;
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            Car myCar = new Car("SUV", "Black");

            Console.WriteLine($"Model: {myCar.Model}, Color: {myCar.Color}");
            // Output: Model: SUV, Color: Black
        }
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Explain the use of the "this" keyword in C#?

In C#, the `this` keyword refers to the **current instance** of the class. It is commonly used inside instance methods, constructors, and properties to access the current object\'s members.

**Common Uses of `this`**

**1. Disambiguating Field and Parameter Names**

The most common use of this is to hide conflict when a method or constructor parameter has the exact same name as a class field

**Example:**

```cs
public class Employee
{
    private string name;

    public Employee(string name)
    {
        // "this.name" refers to the class field
        // "name" refers to the constructor parameter
        this.name = name; 
    }
}
```

**2. Constructor Chaining**

You can use `this` to call another constructor within the same class. This helps eliminate duplicate initialization code.

**Example:**

```cs
public class Car
{
    public string Model { get; set; }
    public int Year { get; set; }

    // Main constructor
    public Car(string model, int year)
    {
        this.Model = model;
        this.Year = year;
    }

    // This constructor calls the main constructor above
    public Car(string model) : this(model, 2026) 
    {
    }
}
```

**3. Creating Extension Methods**

To write an extension method in C#, you must use the this keyword before the first parameter of a static method. This tells the compiler which type the method is extending

**Example:**

```cs
public static class StringExtensions
{
    // The "this" keyword attaches this method to the string class
    public static bool IsNumeric(this string value)
    {
        return double.TryParse(value, out _);
    }
}

// Usage:
// string text = "123";
// bool result = text.IsNumeric();
```

**4. Passing the Current Object as a Parameter**

If an object needs to pass itself into a method of another class, it uses this as the argument.

**Example:**

```cs
public class TaxCalculator
{
    public void CalculateTax(Order order) { /* ... */ }
}

public class Order
{
    public void Process()
    {
        TaxCalculator calc = new TaxCalculator();
        calc.CalculateTax(this); // Passes this entire specific order object
    }
}
```

**5. Declaring Indexers**

Indexers allow instances of a class or struct to be indexed just like arrays. You use the `this` keyword to define them.

**Example:**

```cs
public class DataCollection
{
    private string[] arr = new string[10];

    // Indexer declaration using "this"
    public string this[int index]
    {
        get => arr[index];
        set => arr[index] = value;
    }
}
```

**Note:**

You cannot use `this` inside a `static` method, property, or constructor. Static members belong to the class itself, not to any specific object instance, so the "current instance" does not exist.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How are static constructors executed in a Parent/Child class hierarchy?

In C#, static constructors are executed from the Child class first, down to the Parent class, which is the exact opposite of how instance constructors work. Static constructors are **type-initializers** — each runs exactly once, the first time its own class is used (accessed or instantiated).

**Example:**

```cs
using System;

public class Parent
{
    static Parent() => Console.WriteLine("1. Parent Static Constructor");
    public Parent() => Console.WriteLine("3. Parent Instance Constructor");
}

public class Child : Parent
{
    static Child() => Console.WriteLine("2. Child Static Constructor");
    public Child() => Console.WriteLine("4. Child Instance Constructor");
}

// Execution:
// Child c = new Child();
```

**Output:**
```
2. Child Static Constructor
1. Parent Static Constructor
3. Parent Instance Constructor
4. Child Instance Constructor
```

**Key Trigger Rules:**

- **Strictly Once**: A static constructor runs exactly once per application domain lifetime.

- **Lazy Evaluation**: It triggers automatically right before the very first instance is created, or before any static member (field, method) of that specific class is accessed.

- **No Implicit Chains**: Unlike instance constructors, the compiler does not explicitly pass a call from the child static constructor to the parent static constructor. They are triggered independently by the runtime system as each type is referenced.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. If a base class has overloaded constructors, can you enforce a call from an inherited constructor to a specific base constructor?

Yes, you can enforce a call to a specific base constructor by using the `base` keyword right after the child constructor\'s signature.

If you do not explicitly use `base`, C# will always try to call the parameterless constructor of the parent class by default.

**Example:**

```cs
public class Parent
{
    // Constructor 1: Parameterless
    public Parent() 
    {
        System.Console.WriteLine("Parent default called");
    }

    // Constructor 2: Overloaded with parameters
    public Parent(string message, int code) 
    {
        System.Console.WriteLine($"Parent overloaded called: {message} ({code})");
    }
}

public class Child : Parent
{
    // Enforcing a call to Constructor 2 using the "base" keyword
    public Child(string text) : base(text, 100)
    {
        System.Console.WriteLine("Child constructor called");
    }
}

// Execution:
// Child c = new Child("Hello World!");
```

**Output:**
```
Parent overloaded called: Hello World (100)
Child constructor called
```

**Key Execution Rules:**

- **Explicit Targeting**: The arguments inside `base(text, 100)` must match the exact data types and order of the parent constructor you want to trigger.

- **Order of Execution**: The chosen `base` constructor executes completely before the code block inside the child constructor runs.

- **Compilation Errors**: If the parent class only has overloaded constructors with parameters, and you do not use the `base` keyword in the child class, the code will fail to compile.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Explain the difference between a static and an instance method in C#?

The primary difference is that a static method belongs to the class itself, while an instance method belongs to a specific object created from that class.

| | Static Method | Instance Method |
|-|--------------|----------------|
| **Belongs to** | The type itself | An instance (object) of the type |
| **Access** | Called via `ClassName.Method()` | Called via `objectRef.Method()` |
| **`this` keyword** | Not available | Available — refers to the current object |
| **Instance members** | Cannot access directly | Can access all instance members |
| **Static members** | Can access | Can access |
| **Memory** | One copy per type | Logically one per instance (code shared, state per instance) |
| **Overridable** | Cannot be `virtual`/`override` | Can be `virtual`, `abstract`, `override` |

**Example:**

```cs
using System;

public class BankAccount
{
    // Instance field (Unique to each bank account object)
    public decimal Balance;

    // Static field (Shared across ALL bank accounts)
    public static decimal InterestRate = 0.05m;

    // 1. Instance Method: Operates on a specific account
    public void Deposit(decimal amount)
    {
        Balance += amount; // Can access the instance field 'Balance'
    }

    // 2. Static Method: Operates globally, independent of any account
    public static void UpdateInterestRate(decimal newRate)
    {
        InterestRate = newRate; // Can only access static fields
        // Balance = 0; // Error! Static methods cannot access instance fields
    }
}

public class Program
{
    public static void Main()
    {
        // Calling the STATIC method directly using the Class Name
        BankAccount.UpdateInterestRate(0.06m);

        // Creating instances to call the INSTANCE method
        BankAccount account1 = new BankAccount();
        account1.Deposit(500); // Modifies account1\'s balance

        BankAccount account2 = new BankAccount();
        account2.Deposit(1000); // Modifies account2\'s balance
    }
}
```

**When to choose:**

- Use a **static method** when the code performs a generic utility calculation that does not rely on any state data from an object (e.g., `Math.Sqrt()`, `Int32.Parse()`).
- Use an **instance method** when the action reads or modifies data belonging exclusively to a single object instance (e.g., changing a specific user\'s email address).

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is an abstract class in C# and when is it used?

An **abstract class** is a special type of class in C# that cannot be instantiated directly. It is designed purely to act as a base blueprint for other classes to inherit from.

It allows you to provide a mix of pre-written code (concrete methods) and incomplete code (abstract methods) that child classes *must* implement.

**Key characteristics:**

- Declared with the `abstract` keyword.
- Can contain both abstract methods (no body) and concrete methods (with body).
- Can have constructors, fields, properties, and access modifiers.
- A derived class must implement all abstract members unless it is also abstract.

**Example:**

```cs
using System;

// The abstract base class - defines the blueprint for all payment types
public abstract class PaymentProcessor
{
    // Abstract method - each payment system captures funds differently
    public abstract void ProcessPayment(decimal amount);

    // Concrete method - all payment methods print receipts the exact same way
    public void PrintReceipt(decimal amount)
    {
        Console.WriteLine($"Receipt: Paid ${amount} successfully.");
    }
}

// Concrete child class
public class CreditCardProcessor : PaymentProcessor
{
    // Providing the specific implementation for Credit Cards
    public override void ProcessPayment(decimal amount)
    {
        Console.WriteLine($"Connecting to Visa/Mastercard network... Charged ${amount}");
    }
}

public class Program
{
    public static void Main()
    {
        CreditCardProcessor cardProcessor = new CreditCardProcessor();
        
        cardProcessor.ProcessPayment(45.99m); // Outputs: Connecting to Visa/Mastercard network... Charged $45.99
        cardProcessor.PrintReceipt(45.99m);   // Outputs: Receipt: Paid $45.99 successfully.
    }
}

```

**When to use abstract classes:**

- When multiple related classes share a common base implementation.
- When you want to enforce a contract (abstract members) while providing shared code.
- When you need constructors, state (fields), or access modifiers — things interfaces cannot provide.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between an abstract class and an interface?

The fundamental difference is that an abstract class defines what an **object is** (identity), while an interface defines what an **object can** do (capability). 

A class can inherit from only one abstract class, but it can implement multiple interfaces.

| Feature                 | Abstract Class                      | Interface         |
|-------------------------|-------------------------------------|-------------------|
| Inheritance             | A class can inherit from only one abstract class. | A class can implement multiple interfaces  |
| Fields / State          | Can contain instance fields, properties, and constants.  | Cannot contain instance fields (cannot hold object state). |
| Constructors            | Can have constructors (used by child classes). | Cannot have constructors    |
| Access modifiers        | Supports all modifiers              | Members public by default              |
| Default implementations | Yes (concrete methods)              | Yes                                    |
| Static members          | Yes                                 | Yes                                    |
| Use case                | Shared base for related types       | Capability contract (unrelated types)  |

**Example:** Abstract Class

```cs
using System;

// 1. Abstract Class (The Base Blueprint)
public abstract class Payment
{
    public decimal Amount { get; set; } // Shared Variable

    public abstract void Process();     // Must be written by child classes

    public void PrintReceipt()          // Shared Code (written only once)
    {
        Console.WriteLine($"Receipt paid: {Amount}");
    }
}

// 2. Child Class 1
public class Cash : Payment
{
    public override void Process()
    {
        Console.WriteLine($"Processing cash payment of {Amount}");
    }
}

// 3. Child Class 2
public class Card : Payment
{
    public override void Process()
    {
        Console.WriteLine($"Processing card payment of {Amount}");
    }
}

// 4. Usage
class Program
{
    static void Main()
    {
        Payment payment1 = new Cash() { Amount = 10 };
        Payment payment2 = new Card() { Amount = 20 };

        payment1.Process(); // Unique action
        payment2.Process(); // Unique action

        payment1.PrintReceipt(); // Reused action
        payment2.PrintReceipt(); // Reused action
    }
}
```

**Example:** Interface with default implementation

```cs
using System;

// 1. The Interface (The Rule)
public interface ILoggable
{
    void Log(); // Just a checklist item. No code allowed.
}

// 2. Class 1 obeys the rule
public class File : ILoggable
{
    public void Log() 
    {
        Console.WriteLine("Writing to a file...");
    }
}

// 3. Class 2 obeys the rule
public class Database : ILoggable
{
    public void Log() 
    {
        Console.WriteLine("Writing to a database...");
    }
}

// 4. Usage
class Program
{
    static void Main()
    {
        ILoggable tool1 = new File();
        ILoggable tool2 = new Database();

        tool1.Log(); // Outputs: Writing to a file...
        tool2.Log(); // Outputs: Writing to a database...
    }
}
```

**Note:** 

- Use an **interface** to define a capability shared across unrelated types. 
- Use an **abstract class** when related types share code and state.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is reflection in .NET and how would you use it?

**Reflection** is the ability to inspect and interact with type metadata (classes, methods, properties, attributes) at runtime using the `System.Reflection` namespace. It enables dynamic loading, instantiation, and invocation without knowing types at compile time.

**Common uses:** Serialization frameworks, dependency injection containers, ORMs, test runners, and source generators.

**1. Inspecting Type Metadata**

**Example:**

```cs
using System;
using System.Reflection;

public class Person
{
    public string Name { get; set; }
    public void SayHello() => Console.WriteLine($"Hello, I'm {Name}");
}

class Program
{
    static void Main()
    {
        // Obtain the Type object
        Type type = typeof(Person);
        Console.WriteLine($"Class Name: {type.Name}");

        // Inspect properties
        Console.WriteLine("Properties:");
        foreach (PropertyInfo prop in type.GetProperties())
        {
            Console.WriteLine($" - {prop.PropertyType.Name} {prop.Name}");
        }
    }
}
```

**2. Creating Instances Dynamically (Late Binding)**

If you only know the type name at runtime (e.g., from a config file or user input), you can instantiate it using `Activator.CreateInstance`.

**Example:**

```cs
Type type = typeof(Person);

// Create an instance dynamically at runtime
object personInstance = Activator.CreateInstance(type);

// Set a property value dynamically
PropertyInfo propInfo = type.GetProperty("Name");
propInfo.SetValue(personInstance, "Pradeep");
```

**3. Invoking Methods Dynamically**

You can dynamically trigger a method using `MethodInfo.Invoke`

**Example:**

```cs
MethodInfo methodInfo = type.GetMethod("SayHello");

// Invokes SayHello() on our personInstance
methodInfo.Invoke(personInstance, null); 
```

**4. Reading Custom Attributes**

Reflection is essential for parsing custom behavior or validation frameworks driven by metadata tags.

**Example:**

```cs
[Serializable]
public class DataModel { }

// Check if the attribute exists
Type type = typeof(DataModel);
bool isSerializable = type.IsDefined(typeof(SerializableAttribute), true);
```

**Common Real-World Use Cases**

Reflection is heavily utilized by the .NET ecosystem to build flexible framework architectures:

- **Extensible Plugin Architectures**: Dynamically scanning a folder for `.dll` files, loading them via `Assembly.LoadFrom`, finding classes implementing an `IPlugin` interface, and executing them.

- **Serialization/Deserialization Libraries**: Tools like `Newtonsoft.Json` parse an object\'s properties at runtime to translate them into JSON or XML format.

- **Object-Relational Mapping (ORMs)**: Entity Framework reads entity properties to match code models directly to database tables and columns.

- **Unit Testing Frameworks**: Tools like NUnit or xUnit use reflection to look for classes with `[Test]` or `[Fact]` attributes and automatically run those specific methods.


<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is a sealed class in C# and why is it used?

A **sealed class** in C# is a class that cannot be inherited by any other class. You define a sealed class by placing the `sealed` keyword before the class definition. While you cannot use a sealed class as a base/parent class, you can still instantiate it normally using the `new` keyword to create objects and call its members.

**Why Use a Sealed Class**?

- **Preventing Unintended Inheritance**: It locks down a class definition so other developers (or users of your class library) cannot extend or alter its structural behavior.

- **Security and Predictability**: If a class contains security-sensitive logic or relies on a precise internal state, preventing subclasses ensures that protected or virtual members cannot be manipulated or overridden maliciously.

- **Performance Optimizations**: Because the JIT (Just-In-Time) compiler knows a sealed class has no derived classes, it can safely optimize and convert virtual method invocations on that class\'s instances into faster, non-virtual (direct) function calls.

- **Designing Utility/Helper Classes**: When a class groups related functionality that is complete on its own and has no logical "parent-child" relationship requirement, sealing it clearly communicates design intent.

**Example:**

```cs
using System;

// Declaring a sealed class
public sealed class Logger
{
    public void LogMessage(string message)
    {
        Console.WriteLine($"Log: {message}");
    }
}

// Attempting to inherit from Logger will cause a compile-time error:
// "cannot derive from sealed type 'Logger'"
// public class DetailedLogger : Logger { }

class Program
{
    static void Main()
    {
        // Instantiation works just like a normal class
        Logger logger = new Logger();
        logger.LogMessage("System started.");
    }
}
```

**Note:** In .NET, many BCL types like `string`, `StringBuilder`, and `HttpClient` are `sealed` for performance and security.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Is it possible for a sealed class to be used as a base class in C#?

**No.** A `sealed` class cannot be used as a base class. Attempting to inherit from it produces a compile-time error.

The primary purpose of the `sealed` keyword is to prevent inheritance. If you attempt to derive another class from a sealed class, the C# compiler will block it and throw a compile-time error (CS0509).

```cs
public sealed class Logger
{
    public void Log(string message) => Console.WriteLine(message);
}

// Compile error: 'FileLogger' cannot derive from sealed type 'Logger'
// public class FileLogger : Logger { }
```

**Why:** The entire purpose of `sealed` is to prevent inheritance. The compiler enforces this as an error, not a warning.

**Workaround — use composition instead of inheritance:**

```cs
public class FileLogger
{
    private readonly Logger _logger = new Logger(); // compose, don\'t inherit

    public void Log(string path, string message)
    {
        File.AppendAllText(path, message + Environment.NewLine);
        _logger.Log(message); // delegate to sealed class
    }
}
```

**Note:** 

Many .NET BCL types are sealed for this reason — `string`, `StringBuilder`, `HttpClient`, `DateTime`. You extend their behavior via extension methods or wrapper classes, not inheritance.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How can abstract classes be used to implement the Template Method design pattern?

The Template Method pattern defines a skeleton algorithm in a base class, letting subclasses fill in specific steps without changing the overall structure.

**How it works:**

- Abstract base class defines the **template method** (the algorithm skeleton) — usually sealed or non-virtual
- Abstract methods mark the **variable steps** subclasses must implement
- Virtual methods provide **optional hook steps** subclasses can override

**Example — Report generation pipeline**

```cs
public abstract class ReportGenerator
{
    // Template method — defines the fixed algorithm skeleton
    public void Generate()
    {
        FetchData();
        FormatData();
        Render();
        SendReport();
    }

    protected abstract void FetchData();   // must be implemented
    protected abstract void FormatData();  // must be implemented
    protected abstract void Render();      // must be implemented

    // Optional hook with default behaviour
    protected virtual void SendReport()
        => Console.WriteLine("Report saved locally.");
}
```
```cs
public class PdfReportGenerator : ReportGenerator
{
    protected override void FetchData()   => Console.WriteLine("Fetching data from SQL...");
    protected override void FormatData()  => Console.WriteLine("Formatting as PDF...");
    protected override void Render()      => Console.WriteLine("Rendering PDF...");
    protected override void SendReport()  => Console.WriteLine("Emailing PDF report.");
}

public class ExcelReportGenerator : ReportGenerator
{
    protected override void FetchData()  => Console.WriteLine("Fetching data from API...");
    protected override void FormatData() => Console.WriteLine("Formatting as Excel...");
    protected override void Render()     => Console.WriteLine("Rendering Excel file...");
    // Uses default SendReport() — saved locally
}

// Usage
ReportGenerator pdf = new PdfReportGenerator();
pdf.Generate();
Console.WriteLine();

ReportGenerator excel = new ExcelReportGenerator();
excel.Generate();
```

**Output:**
```
Fetching data from SQL...
Formatting as PDF...
Rendering PDF...
Emailing PDF report.

Fetching data from API...
Formatting as Excel...
Rendering Excel file...
Report saved locally.
```

**Key Points:**

|Concept  |Role   |
|---------|-------|
|`abstract` base class| Holds the template method and enforces the contract|
|`abstract` methods| Steps subclasses **must** implement|
|`virtual` methods| Optional hooks subclasses **may** override|
|Private/non-virtual methods|	Invariant steps that never change|

The abstract class is essential here — it can hold the template method\'s implementation while still forcing subclasses to provide the missing pieces, which an interface alone cannot do.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are the SOLID principles in C#?

The **SOLID** principles are five essential object-oriented design guidelines that help to write clean, maintainable, and highly flexible C# code. Originally introduced by Robert C. Martin, they prevent software architecture from becoming rigid, fragile, and difficult to test.

**1. S — Single Responsibility Principle (SRP)**

A class should have only one reason to change.

```cs
// Bad: one class does everything
public class Report { public void Generate() {} public void Save() {} public void Print() {} }

// Good: separate responsibilities
public class ReportGenerator { public string Generate() => "Report data"; }
public class ReportSaver { public void Save(string data, string path) => File.WriteAllText(path, data); }
```

**2. O — Open/Closed Principle (OCP)**

Code should be open for extension, closed for modification. Add behavior via inheritance/interfaces, not by editing existing code.

```cs
public abstract class Discount { public abstract decimal Apply(decimal price); }
public class SeasonalDiscount : Discount { public override decimal Apply(decimal p) => p * 0.9m; }
public class LoyaltyDiscount : Discount { public override decimal Apply(decimal p) => p * 0.85m; }
```

**3. L — Liskov Substitution Principle (LSP)**

Subclasses must be fully substitutable for their base classes.

```cs
public class Bird { public virtual void Fly() => Console.WriteLine("Flying"); }
public class Eagle : Bird { public override void Fly() => Console.WriteLine("Eagle soaring"); }
// Penguin cannot fly — violates LSP if it inherits Bird with Fly()
```

**4. I — Interface Segregation Principle (ISP)**

Clients shouldn\'t be forced to implement methods they don\'t use. Prefer small, focused interfaces.

```cs
public interface IPrintable { void Print(); }
public interface IScannable { void Scan(); }

// Implement only what you need
public class SimplePrinter : IPrintable { public void Print() => Console.WriteLine("Printing..."); }
public class AllInOne : IPrintable, IScannable
{
    public void Print() => Console.WriteLine("Printing...");
    public void Scan() => Console.WriteLine("Scanning...");
}
```

**5. D — Dependency Inversion Principle (DIP)**

High-level modules should not depend on low-level modules. Both should depend on abstractions.

```cs
public interface IEmailSender { void Send(string to, string body); }
public class SmtpEmailSender : IEmailSender
{
    public void Send(string to, string body) => Console.WriteLine($"SMTP: {to} -> {body}");
}

public class OrderService(IEmailSender emailSender) // DI via primary constructor
{
    public void PlaceOrder(string item)
    {
        Console.WriteLine($"Order placed: {item}");
        emailSender.Send("customer@email.com", $"Your {item} is confirmed!");
    }
}

// Usage (.NET DI container)
// services.AddScoped<IEmailSender, SmtpEmailSender>();
// services.AddScoped<OrderService>();
```

**Quick Summary**

| Principle| Meaning       |
|----------|--------------|
| Single Responsibility Principle | One class, one responsibility |
| Open/Closed Principle | open for extension, closed for modification |
| Liskov Substitution Principle | Subclasses should be replaceable for base classes |
| Interface Segregation Principle | Clients should not be forced to depend on interfaces they don\'t use.|
| Dependency Inversion Principle| High-level modules should depend on abstractions, not concrete implementations.|

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between an abstract class and a concrete class in C#, and how does this relate to the Open-Closed principle?

An **abstract class** is a blueprint that cannot be instantiated on its own and often contains incomplete members that must be implemented by derived classes, whereas a concrete class is a complete, fully implemented class that can be instantiated directly using the `new` keyword.

**Relationship to Open-Closed Principle (OCP):** 

The Open-Closed Principle—the "O" in SOLID principles—states that software entities should be open for extension but closed for modification.

- **Closed for Modification**: An abstract class acts as a stable contract. When new behavior is needed, you do not modify the existing source code of the abstract class or the core engine running it.

- **Open for Extension**: You extend the system by creating new concrete classes that inherit from the abstract base class and implement the required behavior.

**Example:**

```cs
// Abstract base — CLOSED for modification
public abstract class TaxCalculator
{
    public abstract decimal GetRate();        // must override
    public decimal Calculate(decimal price) => price * GetRate(); // fixed template
}

// Concrete classes — OPEN for extension (add without touching base)
public class UkTaxCalculator   : TaxCalculator { public override decimal GetRate() => 0.20m; }
public class UsTaxCalculator   : TaxCalculator { public override decimal GetRate() => 0.15m; }
public class IndianTaxCalculator : TaxCalculator { public override decimal GetRate() => 0.18m; }

// Usage
TaxCalculator[] calculators = [new UkTaxCalculator(), new UsTaxCalculator(), new IndianTaxCalculator()];
foreach (var c in calculators)
    Console.WriteLine($"{c.GetType().Name}: {c.Calculate(1000m):C}");

// Output:
// UkTaxCalculator: £200.00 ... etc.
```

Adding a `CanadaTaxCalculator` requires **no changes** to `TaxCalculator` or existing classes — that is OCP in action.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Is it possible to declare abstract methods as private in C#?

**No.** Abstract methods cannot be `private`. An abstract method must be overridden by a derived class, but a `private` member is not visible to derived classes — making it impossible to override.

The compiler enforces this with an error:

```
error CS0621: 'MyClass.Method()': virtual or abstract members cannot be private
```

**Valid access modifiers for abstract methods:**

| Modifier             | Allowed on abstract method? |
|----------------------|-----------------------------|
| `public`             | … Yes                      |
| `protected`          | … Yes (most common)        |
| `internal`           | … Yes                      |
| `protected internal` | … Yes                      |
| `private`            |  No — compile error       |
| `private protected`  |  No — compile error       |

**Example:**

```cs
public abstract class Shape
{
    public abstract double Area();       // … public
    protected abstract string Describe(); // … protected
    // private abstract void Init();    //  compile error
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Is it possible for an abstract class to contain a main method in C#?

Yes, it is possible for an abstract class to contain a Main method in C#. Because the `Main` method is a `static` method, it belongs to the class itself rather than an instance of the class. Since `abstract` classes can contain `static` members, the C# compiler can safely execute the `Main` method without ever needing to instantiate the abstract class.

**Example:**

```cs
public abstract class ApplicationBase
{
    // Abstract instance member — cannot instantiate ApplicationBase directly
    public abstract string GetAppName();

    // Concrete shared logic
    protected void PrintBanner()
        => Console.WriteLine($"=== {GetAppName()} ===");

    // Entry point — perfectly valid on an abstract class
    public static void Main(string[] args)
    {
        // Cannot do: new ApplicationBase() — it\'s abstract
        // But we can instantiate a concrete subclass:
        ApplicationBase app = new ConsoleApp();
        app.PrintBanner();
        Console.WriteLine("Main running in abstract class.");
    }
}

public class ConsoleApp : ApplicationBase
{
    public override string GetAppName() => "MyConsoleApp";
}
// Output:
// === MyConsoleApp ===
// Main running in abstract class.
```

**Note:** In modern .NET (C# 9+), top-level statements (`Program.cs` with no class) are the preferred entry point — you rarely put `Main` in any class, abstract or not.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Is it possible in C# that a class inherit from multiple abstract classes?

**No.** C# does not support multiple class inheritance — a class can inherit from **only one** base class (abstract or concrete). This is by design to avoid the "diamond problem".

```cs
public abstract class Logger    { public abstract void Log(string msg); }
public abstract class Formatter { public abstract string Format(string msg); }

// Compile error: 'MyService' cannot have multiple base classes
// public class MyService : Logger, Formatter { }
```

**Workaround — use multiple interfaces:**

Interfaces (including default interface method implementations in C# 8+) allow a class to implement multiple contracts:

```cs
public interface ILogger    { void Log(string msg); }
public interface IFormatter { string Format(string msg); }

public class MyService : ILogger, IFormatter
{
    public void Log(string msg) => Console.WriteLine($"[LOG] {msg}");
    public string Format(string msg) => msg.ToUpperInvariant();
}

var svc = new MyService();
svc.Log(svc.Format("hello")); // Output: [LOG] HELLO
```

**Summary:** Single class inheritance + multiple interface implementation is the C# pattern for combining multiple contracts.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Why simple base class replace Abstract class?

A simple (concrete) base class **can** replace an abstract class when:

- Every method has a sensible default implementation (no unimplemented contract needed).
- You want to allow instantiation of the base class itself.
- Derived classes are optional extensions, not mandatory completions.

**When to prefer a simple base class:**

```cs
// All methods have defaults — no abstract needed
public class Logger
{
    public virtual void Log(string msg) => Console.WriteLine($"[INFO] {msg}");
    public virtual void Error(string msg) => Console.WriteLine($"[ERROR] {msg}");
}

public class FileLogger : Logger
{
    public override void Log(string msg) =>
        File.AppendAllText("app.log", msg + Environment.NewLine);
}

// Base class is usable on its own — fine as concrete
var log = new Logger();
log.Log("Starting app");
```

**When abstract is the right choice:** Use `abstract` when the base class cannot meaningfully function on its own and derived classes *must* provide implementation (e.g., `Area()` on `Shape`).

**Rule of thumb:** If the base class can stand alone and all methods have reasonable defaults concrete base class. If the base class is incomplete without subclasses abstract class.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are nested classes and when to use them?

A **nested class** is a class declared inside another class. It is used to logically group related types, improve encapsulation, hide implementation details, and provide helper functionality that is only relevant to the containing class. Common example includes TreeNode classes, builders, iterators, and singleton helpers.

**When to use:**

- The nested type is an implementation detail of the outer class only.
- The nested type only makes sense in the context of the outer class (e.g., `Node` inside `LinkedList<T>`).
- Builder or helper types that assist the outer class.

**Core Mechanics & Access Rules**

Nested classes have unique privileges and limitations that set them apart from standard classes:

- **Access to Private Members**: A nested class has direct access to all members of its outer class, including `private` and `protected` fields, methods, or properties.

- **Default Visibility**: Unlike top-level classes which default to `internal`, nested classes default to `private`.

- **Full Modifiers**: A nested class inside a parent class can be marked as `public`, `protected`, `internal`, `private`, `protected internal`, or `private protected`.

- **Instantiation**: To instantiate a `public` nested class from outside the outer class, you must use the outer class name as a qualifier.

**Example:**

```cs
public class LinkedList<T>
{
    private Node? _head;

    // Nested class — only LinkedList needs to know about Node
    private class Node
    {
        public T Value;
        public Node? Next;
        public Node(T value) { Value = value; }
    }

    public void Add(T value)
    {
        var node = new Node(value);
        node.Next = _head;
        _head = node;
    }

    public void Print()
    {
        for (var n = _head; n != null; n = n.Next)
            Console.Write($"{n.Value} ");
        Console.WriteLine();
    }
}

var list = new LinkedList<int>();
list.Add(1); list.Add(2); list.Add(3);
list.Print(); // Output: 3 2 1
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Where is a protected class-level variable available?

A `protected` class-level variable in C# is available inside the class where it is declared and within any classes derived from that class. It restricts access purely along the inheritance chain, preventing any external or unrelated classes from reading or modifying the data.

**Scope of Availability**

- **Within the base class**: Any method, property, or inner nested class inside the declaring class can access it.

- **Within derived classes**: Any child class that inherits from the base class can access it directly, regardless of which assembly (project) the child class lives in.

- **Unavailable to instances**: It cannot be accessed via an instance object variable (e.g., myObject.ProtectedVariable will fail to compile).

- **Unavailable to unrelated classes**: Even if another class is in the same namespace or assembly, it cannot access the variable unless it inherits from the base class.

It is **not** accessible from unrelated classes or from outside the inheritance hierarchy.

**Example:**

```cs
public class BaseClass
{
    // Available here and to any child classes
    protected int currentHealth = 100; 
}

public class DerivedClass : BaseClass
{
    public void TakeDamage(int damage)
    {
        // ALLOWED: DerivedClass inherits currentHealth
        currentHealth -= damage; 
    }
}

public class UnrelatedClass
{
    public void Test()
    {
        BaseClass baseObj = new BaseClass();
        // COMPILER ERROR: 'BaseClass.currentHealth' is inaccessible due to its protection level
        // baseObj.currentHealth = 50; 
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Which class is at the top of .NET class hierarchy?

`System.Object` (`object` in C#) is at the root of the .NET class hierarchy. Every type in .NET including classes, structs, enums, delegates and interfaces (through their implementations), ultimately derives from **System.Object**, either directly or indirectly.

**Common Methods Provided by System.Object**

Every type in C# inherits these methods:

```cs
ToString()
Equals()
GetHashCode()
GetType()
ReferenceEquals()
```

**Example:**

```cs
// All of these inherit from System.Object:
object o    = new object();
string s    = "hello";     // string ’ object
int boxed   = 42;          // int ’ ValueType ’ object (when boxed)
object arr  = new int[5];  // Array ’ object

Console.WriteLine(typeof(string).BaseType);     // System.Object
Console.WriteLine(typeof(Exception).BaseType);  // System.Object
Console.WriteLine(42.GetType().BaseType);       // System.ValueType

// object provides: Equals(), GetHashCode(), ToString(), GetType(), MemberwiseClone()
Console.WriteLine(o.GetType()); // System.Object
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the .NET collection class that allows an element to be accessed using a unique key?

`Dictionary<TKey, TValue>` is the primary .NET collection class used to access elements using a unique key. It belongs to the `System.Collections.Generic` namespace and is implemented as a hash table, meaning lookups, additions, and removals are extremely fast. It provides `O(1)` average-time lookups.

**Example:**

```cs
var capitals = new Dictionary<string, string>
{
    ["India"]   = "New Delhi",
    ["France"]  = "Paris",
    ["Japan"]   = "Tokyo",
};

// Access by key
Console.WriteLine(capitals["India"]); // Output: New Delhi

// Safe access
if (capitals.TryGetValue("France", out string? capital))
    Console.WriteLine(capital); // Output: Paris

// Iterate
foreach (var (country, city) in capitals)
    Console.WriteLine($"{country}: {city}");
```

**Other key-based collections in .NET:**

| Type                         | Use case                                   |
|------------------------------|--------------------------------------------|
| `Dictionary<K,V>`            | General mutable key-value store            |
| `ConcurrentDictionary<K,V>`  | Thread-safe key-value store                |
| `FrozenDictionary<K,V>` (.NET 8+) | Immutable, read-optimized dictionary  |
| `SortedDictionary<K,V>`      | Keys kept in sorted order                  |
| `Hashtable`                  | Non-generic legacy (avoid in new code)     |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Explain the three services model commonly known as a three-tier application?

A three-tier application architecture organizes software into three separate physical or logical layers: **Presentation**, **Business Logic**, and **Data Access**.

In C# development, this structure decouples your user interface from your database operations. This separation ensures that changing your UI technology (e.g., switching from a desktop app to a web app) or changing your database engine will not break your core business calculations.

```
+-------------------------------------------------------+
|                Presentation Tier (UI)                 |
|   (ASP.NET Core MVC / Blazor / WPF / WinForms)        |
+---------------------------+---------------------------+
                            |
                            v
+-------------------------------------------------------+
|             Business Logic Tier (BLL)                 |
|            (C# Class Library / Services)              |
+---------------------------+---------------------------+
                            |
                            v
+-------------------------------------------------------+
|              Data Access Tier (DAL)                   |
|         (Entity Framework Core / Dapper / ADO.NET)    |
+-------------------------------------------------------+
```

**Example — ASP.NET Core Web API:**

```cs
// 1. Data Access Layer (DAL)
public interface IProductRepository
{
    Task<Product?> GetByIdAsync(int id);
}

public class ProductRepository(AppDbContext db) : IProductRepository
{
    public async Task<Product?> GetByIdAsync(int id)
        => await db.Products.FindAsync(id);
}
```
```cs
// 2. Business Logic Layer (BLL)
public class ProductService(IProductRepository repo)
{
    public async Task<string> GetProductNameAsync(int id)
    {
        var product = await repo.GetByIdAsync(id)
            ?? throw new KeyNotFoundException($"Product {id} not found");
        return product.Name.ToUpperInvariant(); // business rule
    }
}
```
```cs
// 3. Presentation Layer (Controller / API endpoint)
[ApiController, Route("api/products")]
public class ProductsController(ProductService service) : ControllerBase
{
    [HttpGet("{id}")]
    public async Task<IActionResult> Get(int id)
    {
        var name = await service.GetProductNameAsync(id);
        return Ok(new { Name = name });
    }
}
```

**Benefits:** Independent scalability, testability, and maintainability of each tier.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Can you allow a class to be inherited, but prevent the method from being over-ridden?

**Yes**, you can allow a class to be inherited while preventing specific methods from being overridden by using the `sealed` keyword on those methods.

However, in C#, methods are **not virtual by default**. This means you only need to use the `sealed` modifier if you are stopping a method that was already marked as `virtual` or `override` higher up in the inheritance chain.

**Example:**

```cs
public class BaseLogger
{
    public virtual void Log(string msg) => Console.WriteLine($"Base: {msg}");
    public virtual void Error(string msg) => Console.WriteLine($"Error: {msg}");
}

public class FileLogger : BaseLogger
{
    // sealed override: subclasses of FileLogger cannot override Log()
    public sealed override void Log(string msg)
        => File.AppendAllText("app.log", msg + Environment.NewLine);

    // Error() is NOT sealed — can be overridden further
    public override void Error(string msg)
        => File.AppendAllText("error.log", msg + Environment.NewLine);
}

public class AdvancedFileLogger : FileLogger
{
    // public override void Log(string msg) { } //  compile error — sealed
    public override void Error(string msg) => Console.WriteLine($"ALERT: {msg}"); // …
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. When do you absolutely have to declare a class as abstract?

You **must** declare a class `abstract` when it contains one or more `abstract` members (methods, properties, indexers, or events with no implementation). 

Because an abstract member has no implementation code (no body), the containing class cannot be instantiated. Therefore, C# enforces a strict rule: the class type itself must be marked as `abstract`.

**Example:**

```cs
// Must be abstract — it has an abstract member
public abstract class Shape
{
    public abstract double Area(); // no body — derived class MUST implement
    public void Describe() => Console.WriteLine($"Area = {Area():F2}");
}

// Compile error if not abstract but contains abstract member:
// public class BadShape { public abstract double Area(); } // 
```

**Other scenarios where abstract is the right choice (design decision, not enforced):**

- The class represents a concept that has no meaningful standalone instance (e.g., `Animal`, `Vehicle`).
- You want to enforce a contract while providing shared implementation.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the implicit name of the parameter that gets passed into the set method/property of a class?

The implicit name of the parameter passed into a property `set` accessor in C# is `value`. The compiler automatically creates this variable behind the scenes. It matches the data type of the property itself and holds the incoming data being assigned to the property.

**Example:**

```cs
public class Person
{
    private string _name = string.Empty;

    public string Name
    {
        get => _name;
        set
        {
            // 'value' is the implicit parameter — holds what the caller assigns
            if (string.IsNullOrWhiteSpace(value))
                throw new ArgumentException("Name cannot be empty.");
            _name = value.Trim();
        }
    }
}

var p = new Person();
p.Name = "  Pradeep  "; // 'value' = "  Pradeep  "
Console.WriteLine(p.Name); // Output: Pradeep
```

In C# 13+, the `field` keyword is also available inside property accessors to reference the auto-generated backing field directly, but `value` remains the parameter name for the setter.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the default Access Modifier for the members of the class?

The default access modifier for **class members** (fields, methods, properties, etc.) is **`private`**.

The default for the **class itself** (when declared directly in a namespace) is **`internal`**.

**Example:**

```cs
namespace MyApp;

class MyClass          // default: internal (visible only within the assembly)
{
    int _field;         // default: private
    void Method() { }  // default: private
    string Prop { get; set; } // default: private

    public int PublicField = 0; // explicitly public
}
```

| Context                    | Default modifier |
|----------------------------|-----------------|
| Class in namespace         | `internal`      |
| Class member               | `private`       |
| Interface member (C# 8+)   | `public`        |
| Enum member                | `public`        |
| Struct member              | `private`       |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How would you implement multiple interfaces with the same method name in the same class?

In C#, it allows to implement multiple interfaces with the same method name using **Explicit Interface Implementation**. This technique allows you to provide completely separate logic for each interface method and prevents conflicts in your class.

**Example:**

```cs
using System;

public interface IDrawable 
{ 
    void Draw(); 
}

public interface IPrintable 
{ 
    void Draw(); // same method name
} 
```
```cs
// The class implements both interfaces
public class Document : IDrawable, IPrintable
{
    // Explicit implementation — called only via the interface reference
    void IDrawable.Draw()  => Console.WriteLine("Drawing to screen");
    void IPrintable.Draw() => Console.WriteLine("Printing to paper");

    // Optional: a public method calling one of them
    public void Render() => ((IDrawable)this).Draw();
}

var doc = new Document();
doc.Render(); // Output: Drawing to screen

// Call via interface reference
IDrawable  drawable  = doc;
IPrintable printable = doc;

drawable.Draw();  // Output: Drawing to screen
printable.Draw(); // Output: Printing to paper
```

**Note:** Explicitly implemented members are not accessible directly on the class instance — only via a cast to the interface type.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How can you create a derived class object from a base class?

In C#, you cannot directly create a derived-class object from an existing base-class object unless the object is already an instance of the derived type. Inheritance allows a derived class to be assigned to a base-class reference, but not the other way around.

**Example:**

```cs
public abstract class Animal
{
    public abstract string Sound();
}

public class Dog : Animal
{
    public override string Sound() => "Woof";
}

// Base class reference pointing to derived class object
Animal animal = new Dog(); // … upcasting (implicit)
Console.WriteLine(animal.Sound()); // Output: Woof

// Downcast when you need derived-specific members
if (animal is Dog dog)
    Console.WriteLine($"Dog instance: {dog.Sound()}");
```

**With factory / virtual constructor pattern:**

**Example:**

```cs
public abstract class Shape
{
    public abstract double Area();
    public static Shape CreateCircle(double r) => new Circle(r);
}

public sealed class Circle(double r) : Shape
{
    public override double Area() => Math.PI * r * r;
}

Shape s = Shape.CreateCircle(5);
Console.WriteLine(s.Area()); // Output: 78.54...
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you implement a custom attribute in C#?

In C#, a custom attribute is a class that inherits from **System.Attribute**. Attributes allow you to attach **metadata** to classes, methods, properties, parameters, and other program elements.

**1. Create the Custom Attribute Class**

By convention, custom attribute class names should always end with the suffix Attribute. C# allows you to omit this suffix when you apply the attribute to your code.

```cs
using System;

// Limit where the attribute can be applied (e.g., Classes or Methods)
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method, AllowMultiple = false)]
public class DeveloperInfoAttribute : Attribute
{
    // Positional parameter (Required)
    public string DeveloperName { get; }

    // Named parameter (Optional)
    public string ProjectVersion { get; set; } = "1.0";

    // Constructor defines the required positional parameters
    public DeveloperInfoAttribute(string developerName)
    {
        DeveloperName = developerName;
    }
}
```

**2. Apply the Attribute to Your Code**

You can now decorate classes, methods, or other elements with your new attribute. You pass the required constructor arguments first, followed by any optional named properties.

```cs
// "DeveloperInfoAttribute" can be abbreviated to "DeveloperInfo"
[DeveloperInfo("Pradeep Kumar", ProjectVersion = "2.4")]
public class AccountService
{
    [DeveloperInfo("Alex Jones")]
    public void ProcessPayment()
    {
        // Payment logic here
    }
}
```

**3. Read the Attribute Using Reflection**

Attributes are passive metadata. To make them functional, you must read them at runtime using Reflection.

```cs
using System;
using System.Reflection;

class Program
{
    static void Main()
    {
        // Get the type of the target class
        Type type = typeof(AccountService);

        // Fetch the custom attribute from the class
        var classAttribute = type.GetCustomAttribute<DeveloperInfoAttribute>();

        if (classAttribute != null)
        {
            Console.WriteLine($"Class Developer: {classAttribute.DeveloperName}");
            Console.WriteLine($"Class Version: {classAttribute.ProjectVersion}");
        }

        // Fetch the custom attribute from a specific method
        MethodInfo method = type.GetMethod("ProcessPayment");
        var methodAttribute = method.GetCustomAttribute<DeveloperInfoAttribute>();

        if (methodAttribute != null)
        {
            Console.WriteLine($"Method Developer: {methodAttribute.DeveloperName}");
            Console.WriteLine($"Method Version: {methodAttribute.ProjectVersion}"); // Defaults to 1.0
        }
    }
}
```

**Key Properties of `[AttributeUsage]`**

When defining your attribute, the `[AttributeUsage]` decorator controls its behavior via three parameters:

* `AttributeTargets`: An enum specifying which code elements (e.g., `Class`, `Method`, `Property`, `Field`, `All`) the attribute can target.
* `AllowMultiple`: A boolean determining whether the same attribute can be applied more than once to a single code target. (Defaults to `false`).
* `Inherited`: A boolean determining whether classes derived from your target class automatically inherit this attribute metadata. (Defaults to true).

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are the `System.String` and `System.Text.StringBuilder` classes?

**System.String** and **System.Text.StringBuilder** are two core types in C# used to handle text, but they handle memory and modifications differently.

**1. System.String**

* **Definition**: A sequence of Unicode characters representing text. The C# keyword `string` is an alias for the `System.String` class.
* **Mutability**: Immutable. Once created, its value cannot be changed. Any modification (like concatenation or replacement) creates a brand-new string object in memory and leaves the old one for garbage collection.
* **Namespace**: `System`
* **Best Use**: Short, fixed, or rarely changed text where simplicity matters most.

**2. System.Text.StringBuilder**

* **Definition**: A dynamic object that represents a mutable sequence of characters.
* **Mutability**: Mutable. It uses an internal buffer (an array of characters) to perform additions, updates, or removals directly on the existing object without allocating new memory for every change.
* **Namespace**: `System.Text`
* **Best Use**: Large amounts of text or repetitive string manipulations inside loops.

**Comparison** 

| Feature            | `System.String`                 | `System.Text.StringBuilder`          |
|--------------------|---------------------------------|--------------------------------------|
| Mutability         | **Immutable** — every change creates a new object | **Mutable** — modifies in place |
| Thread safety      | Inherently safe (immutable)     | Not thread-safe                      |
| Performance        | Fine for few concatenations     | Efficient for many concatenations    |
| Memory             | New allocation per modification | Single buffer, grows as needed       |
| Namespace          | `System`                        | `System.Text`                        |

**Example:** String

```cs
string s = "Hello";
s += " World"; // creates a new string object
Console.WriteLine(s); // Hello World
```

**Example:** StringBuilder

```cs
using System.Text;

var sb = new StringBuilder();
for (int i = 0; i < 5; i++)
    sb.Append($"Line {i}\n");

string result = sb.ToString();
Console.WriteLine(result);
```

**Note:** 

Use `string` for a small number of operations. Use `StringBuilder` for loops or building large strings dynamically.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are I/O classes in C#?

The Input/Output (I/O) classes in C# are classes in the **System.IO namespace** that allow your application to read data from and write data to files, directories, memory, streams, network resources, and other sources.

**Common I/O classes:**

| Class             | Purpose                                      |
|-------------------|----------------------------------------------|
| `File`            | Static methods for file operations           |
| `FileInfo`        | Instance-based file metadata and operations  |
| `Directory`       | Static methods for directory operations      |
| `StreamReader`/`StreamWriter` | Read/Write text from a stream    |
| `FileStream`      | Read/Write bytes from files                  |
| `MemoryStream`    | Store data in memory instead of a file       |
| `BinaryReader/BinaryWriter` | Read/write primitive types as binary   |
| `Path`            | Manipulate file and directory paths          |
| `BufferedStream`  | Improves I/O performance using buffering     |
| `DriveInfo`  | Get drive information (free space, disk type, etc.) |

**Example:** File Class

```cs
using System.IO;

File.WriteAllText("file.txt", "Hello World");

string content = File.ReadAllText("file.txt");

Console.WriteLine(content); // Hello World
```

**Example:** StreamReader and StreamWriter

```cs
using System.IO;

using(StreamWriter writer = new StreamWriter("log.txt"))
{
    write.WriteLine("Application Started");
}

using(StreamReader reader = new StreamReader("log.txt"))
{
    Console.WriteLine(reader.ReadToEnd());
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Can you add extension methods to an existing static class?

**No** — you cannot add extension methods *to* a static class (i.e., you cannot extend a static class\'s API with new instance-style methods, because static classes cannot be used as a type that has instances or be referenced via `this`).

However, you can **create extension methods in a static class** to extend other types (including non-static classes):

**Example:**

```cs
// Extension methods LIVE IN a static class, but they extend OTHER types
public static class StringExtensions
{
    // Extends 'string' — not the static class itself
    public static bool IsPalindrome(this string s)
    {
        var reversed = new string(s.Reverse().ToArray());
        return s.Equals(reversed, StringComparison.OrdinalIgnoreCase);
    }
}

Console.WriteLine("racecar".IsPalindrome()); // True
Console.WriteLine("hello".IsPalindrome());   // False
```

**Attempting to extend a static class itself:**

```cs
public static class MathHelper { }

//  Cannot write: public static void NewMethod(this MathHelper m) { }
// MathHelper has no instances — 'this MathHelper' is meaningless
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Can you inherit multiple interfaces?

**Yes.** C# allows multiple interface inheritance, even though it does not support multiple class inheritance. A class can implement any number of interfaces.

**Example:**

```cs
/**
 * A Class Implementing Multiple Interfaces
 */
public interface IReadable  { string Read(); }
public interface IWritable  { void Write(string data); }
public interface ICloseable { void Close(); }

public class FileHandler : IReadable, IWritable, ICloseable
{
    private readonly List<string> _buffer = [];

    public string Read()           => string.Join("\n", _buffer);
    public void Write(string data) => _buffer.Add(data);
    public void Close()            => _buffer.Clear();
}

var fh = new FileHandler();
fh.Write("Hello");
fh.Write("World");
Console.WriteLine(fh.Read()); // Hello\nWorld
fh.Close();
```

An interface can also inherit from multiple interfaces:

```cs
public interface IReadWritable : IReadable, IWritable { }
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What interface should your data structure implement to make the "`.Where()`" method work?

To make the `.Where()` method work on your data structure via LINQ, your collection must implement the `IEnumerable<T>` interface. The `.Where()` method is an extension method defined on `IEnumerable<T>` inside the `System.Linq` namespace.

**Example:**

```cs
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq; // Required for .Where()

public class MyCustomCollection<T> : IEnumerable<T>
{
    private List<T> _internalList = new List<T>();

    public void Add(T item) => _internalList.Add(item);

    // 1. Implement the generic GetEnumerator (Required for LINQ)
    public IEnumerator<T> GetEnumerator()
    {
        return _internalList.GetEnumerator();
    }

    // 2. Implement the non-generic GetEnumerator (Required by the interface)
    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }
}

// Usage:
class Program
{
    static void Main()
    {
        var numbers = new MyCustomCollection<int> { 1, 2, 3, 4, 5 };

        // .Where() now works automatically!
        var evenNumbers = numbers.Where(n => n % 2 == 0); 
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Can we define methods as private in interface?

**Yes** — since **C# 8**, interfaces can define `private` methods. Private interface methods can only be called from within the interface itself (typically from default implementations) and cannot be overridden by implementing classes.

**Example:**

```cs
public interface IGreeter
{
    void Greet(string name);

    // Private helper — only callable within this interface
    private string FormatName(string name)
        => name.Trim().ToUpperInvariant();

    // Default implementation calls the private helper
    void GreetFormal(string name)
        => Console.WriteLine($"Good day, {FormatName(name)}.");
}

public class EnglishGreeter : IGreeter
{
    public void Greet(string name) => Console.WriteLine($"Hello, {name}!");
    // GreetFormal comes from the default implementation
}

IGreeter g = new EnglishGreeter();
g.Greet("pradeep");        // Output: Hello, pradeep!
g.GreetFormal("pradeep");  // Output: Good day, PRADEEP.
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. If I want to change an interface, what\'s the best practice?

Changing a published interface is a **breaking change** — all implementing classes must be updated. The safest strategies:

**1. Default interface methods (C# 8+) — non-breaking addition:**

Add new methods with a default implementation. Existing implementors don\'t need to change.

```cs
public interface ILogger
{
    void Log(string message);

    // New method added without breaking existing implementations
    void LogWarning(string message) => Log($"[WARNING] {message}");
}
```

**2. Interface versioning — create a new interface:**

```cs
public interface ILogger    { void Log(string message); }
public interface ILogger2 : ILogger { void LogWarning(string message); }

// New implementations use ILogger2; old ones still work with ILogger
```

**3. Use an abstract base class for extensible contracts:**

If you anticipate change, an abstract class with virtual methods is easier to evolve without breaking consumers.

**4. Avoid changing interface signatures:**  if the interface is in a public NuGet package or shared library — use extension methods or wrapper interfaces instead.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Explain the differences between covariance and contravariance in C# for delegates and interfaces.

Covariance and Contravariance are **variance concepts** in C# that allow more flexible assignments between related types while maintaining type safety. They are primarily used with **generic interfaces** and **delegates**.

- **Covariance** allows a more derived type to be used where a less derived type is expected (output positions — return types).  
- **Contravariance** allows a less derived type to be used where a more derived type is expected (input positions — parameter types).

**1. Covariance (`out`)**

Covariance allows you to use a **more derived type** where a **base type** is expected.

```cs
public class Animal { }
public class Dog : Animal { }

// IEnumerable<T> is covariant (out T)
IEnumerable<Dog> dogs = new List<Dog> { new Dog() };
IEnumerable<Animal> animals = dogs; // … Dog is more derived than Animal

// Func<T> is covariant in TResult
Func<Dog> getDog = () => new Dog();
Func<Animal> getAnimal = getDog; // … covariant
```

**2. Contravariance (`in`)**

Contravariance allow you to use a **less derived (more general) type** where a **more derived type** is expected.

```cs
// Action<T> is contravariant (in T)
Action<Animal> processAnimal = a => Console.WriteLine("Processing animal");
Action<Dog> processDog = processAnimal; // … contravariant — can handle Dog via Animal handler

processDog(new Dog()); // Output: Processing animal
```

**Custom covariant interface:**

```cs
public interface IProducer<out T> { T Produce(); }

public class DogProducer : IProducer<Dog>
{
    public Dog Produce() => new Dog();
}

IProducer<Animal> producer = new DogProducer(); // … covariant
```

**Common .NET Example**

| Type | Variance | Reason |
|--------|---------|--------|
|`IEnumerable<out T>`|Covariant|Produces values|
|`IReadOnlyCollection<out T>`|Covariant|Read-only output|
|`IComparer<in T>`|Contravariant|Consumes values|
|`IEqualityComparer<in T>`|Contravariant|Consumes values|
|`Func<out TResult>`|Covariant|Returns value|
|`Action<in T>`|Contravariant|Accepts parameter|

**Summary:**

| Keyword | Type parameter | Allowed direction | Example                       |
|---------|---------------|-------------------|-------------------------------|
| `out`   | Return type    | More derived ’ base | `IEnumerable<Dog>` ’ `IEnumerable<Animal>` |
| `in`    | Parameter type | Base ’ more derived | `Action<Animal>` ’ `Action<Dog>` |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is an abstraction?

**Abstraction** in C# is a foundational object-oriented programming (OOP) principle that hides complex internal implementation details and exposes only the essential features to the user. It allows a developer to focus on *what* an object does rather than *how* it does it, reducing code complexity and enhancing overall security.

In C#, abstraction is achieved through:

- **Abstract classes** - partial implementation, enforced contract
- **Interfaces** - pure contract, no implementation
- **Access modifiers** - hide internal details

**Example:**

```cs
// Abstraction: caller uses IPayment without knowing Stripe or PayPal internals
public interface IPayment
{
    Task<bool> ChargeAsync(decimal amount, string token);
}

public class StripePayment : IPayment
{
    public async Task<bool> ChargeAsync(decimal amount, string token)
    {
        // Complex Stripe API logic hidden here
        Console.WriteLine($"Stripe: charging {amount:C} with token {token}");
        await Task.Delay(10); // simulate async call
        return true;
    }
}

// High-level code only knows IPayment — abstracted from Stripe details
public class CheckoutService(IPayment payment)
{
    public async Task Checkout(decimal total)
    {
        bool success = await payment.ChargeAsync(total, "tok_123");
        Console.WriteLine(success ? "Payment succeeded" : "Payment failed");
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Is it compulsory to implement Abstract methods?

**Yes**, it is compulsory to implement abstract methods in C#, but only if the inheriting class is a concrete (non-abstract) class. If the derived class is also declared as an abstract class, it does not have to implement them.

**Example:**

```cs
public abstract class Shape
{
    public abstract double Area();    // must be implemented
    public abstract double Perimeter(); // must be implemented
    public virtual void Print() => Console.WriteLine($"Area={Area():F2}"); // optional
}

// Compile error — Area() and Perimeter() are not implemented:
// public class BadShape : Shape { }

// OK — all abstract members implemented:
public class Square(double side) : Shape
{
    public override double Area()      => side * side;
    public override double Perimeter() => 4 * side;
}

var sq = new Square(5);
sq.Print(); // Output: Area=25.00
```

**Exception:** If a derived class is itself `abstract`, it does not need to implement the abstract methods — the responsibility is passed to the next concrete class in the chain.

```cs
public abstract class AbstractDerived : Shape
{
    // Still abstract — no need to implement Area() or Perimeter() yet
    public abstract string Name();
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the method MemberwiseClone() doing?

In C#, the `MemberwiseClone()` method creates a shallow copy of the current object. It is a **protected** method inherited by every class from the base `System.Object` class, and it creates a new object instance and then copies the non-static fields of the current object to the new object.

**Shallow Copy Behavior**

A "shallow copy" means that the method handles value types and reference types differently:

- **Value Types (`int`, `bool`, `struct`, etc.)**: The method performs a bit-by-bit copy of the data. Changes to these values in the new object do not affect the original object.

- **Reference Types (classes, arrays, etc.)**: The method copies the **reference (the memory address)**, not the actual target object. Both the original and cloned objects will point to the exact same object in memory. If you modify a reference property on the clone, the original object changes too.

**Example:**

```cs
public class Address
{
    public string City = "Mumbai";
}

public class Person
{
    public string Name = "Pradeep";
    public int Age = 30;
    public Address Location = new Address();

    public Person ShallowCopy() => (Person)MemberwiseClone();
}

var original = new Person();
var copy     = original.ShallowCopy();

// Value types are independent copies
copy.Name = "Ravi";
copy.Age  = 25;

// Reference types point to the SAME object (shallow copy!)
copy.Location.City = "Delhi";

Console.WriteLine(original.Name);          // Pradeep (independent copy)
Console.WriteLine(original.Location.City); // Delhi (shared reference!)
```

**For a deep copy**, implement `ICloneable` or manually copy each reference-type field.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Explain the difference between destructor, dispose and finalize method?

In C#, `Destructor`, `Finalize`, and `Dispose` are all used to clean up resources, but they handle memory management and unmanaged resources (like file handles, database connections, or COM objects) in fundamentally different ways.

The biggest distinction is that `Destructor` and `Finalize` are the exact same thing under the hood, whereas Dispose is an entirely separate mechanism.

| Feature        | Destructor(~ClassName)   | Finalize()         | Dispose()                           |
|----------------|--------------------------|--------------------|-------------------------------------|
| Purpose        | Cleanup unmanaged resources | Actual running cleanup method called by GC | Deterministic release of resources  |
| Called By      | Garbage Collector        | Garbage Collector | Developer/Used code                  |
| Can be called explicitly? |No             | No                |Yes                                   |
| Execution Time | Non-deterministic        | Non-deterministic | Deterministic                        |
| Used for       | Unmanaged resources      | Unmanaged resources |  Managed and unmanaged resources   |
| Performance    | Slower                   | Slower            | Faster                               |
| Interface Required | No                   | No                | IDisposable                          |



**Destructor / Finalize** (non-deterministic — GC decides when):

```cs
public class ResourceHolder
{
    ~ResourceHolder() // Destructor — compiles to override Finalize()
    {
        Console.WriteLine("Finalizer called by GC");
        // Release unmanaged resources
    }
}
```

**IDisposable / Dispose** (deterministic — called explicitly or via `using`):

```cs
public class FileHandler : IDisposable
{
    private FileStream? _stream;
    private bool _disposed;

    public FileHandler(string path)
        => _stream = new FileStream(path, FileMode.OpenOrCreate);

    public void Dispose()
    {
        if (!_disposed)
        {
            _stream?.Dispose();
            _stream = null;
            _disposed = true;
            GC.SuppressFinalize(this); // prevent double-cleanup
        }
    }

    ~FileHandler() => Dispose(); // fallback if Dispose() not called
}

// Deterministic cleanup with using:
using var fh = new FileHandler("data.txt");
// Dispose() called automatically at end of scope
```

**Best practice:** 

Implement `IDisposable` for deterministic cleanup. Use `IAsyncDisposable` + `await using` for async resources. Always call `GC.SuppressFinalize(this)` in `Dispose()` if you have a finalizer.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Explain the difference between Func vs. Action vs. Predicate?

**Func** is used when a method returns a value, **Action** is used when a method performs an operation and returns nothing (void), and **Predicate** is a specialized delegate that takes one parameter and returns a `bool` for condition checking or filtering.

All three are built-in generic delegate types in `System`:

| Type          | Signature                          | Returns    | Use case                            |
|---------------|------------------------------------|------------|-------------------------------------|
| `Action<T>`   | `void (T arg)`                     | `void`     | Perform an action, no return value  |
| `Func<T, R>`  | `R (T arg)`                        | `R`        | Transform/compute, returns a value  |
| `Predicate<T>`| `bool (T arg)`                     | `bool`     | Test a condition (subset of Func)   |

**1. Func**

Use Func when your method calculates or retrieves something and needs to return that value. The last generic type parameter always specifies the return type.

* **Syntax**: `Func<input_types, return_type>`
* **Example**: A method that takes two integers and returns their sum.

```cs
// Definition: Takes two ints, returns an int
Func<int, int, int> add = (a, b) => a + b;
int result = add(5, 3); // result is 8
```

**2. Action**

Use Action when your method performs an operation but does not return any data (it returns void).

* **Syntax**: `Action<input_types>`
* **Example**: A method that prints a message to the console.

```cs
// Definition: Takes a string, returns void
Action<string> printMessage = message => Console.WriteLine(message);

printMessage("Hello World!"); // Prints to console
```

**3. Predicate**

Use Predicate when you need to test a condition on a single object. It is a specialized version of `Func<T, bool>`, meaning `Predicate<int>` behaves exactly the same as `Func<int, bool>`. It is heavily used in LINQ methods like `.FindAll()` or `.Exists()`.

* **Syntax**: `Predicate<input_type>`
* **Example**: A method that checks if a number is even.

```cs
// Definition: Takes an int, returns true or false
Predicate<int> isEven = number => number % 2 == 0;
bool check = isEven(4); // check is true
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is a namespace and is it compulsory?

A **namespace** is a logical container that organizes types (classes, interfaces, enums, etc.) and prevents naming conflicts between different libraries or code areas.

**Example:**

```cs
namespace MyApp.Services;  // file-scoped namespace (C# 10+)

public class OrderService { }
public class ProductService { }
```

**Is it compulsory?** No. Types declared without a namespace go into the **global namespace** and can be accessed without qualification. However, omitting namespaces is strongly discouraged in production code because:

- Name collisions become likely as a project grows.
- IntelliSense, tooling, and `using` directives rely on namespaces.

**Usage:**

```cs
using MyApp.Services;

var svc = new OrderService(); // resolved via namespace
```

**Global namespace access** (when needed):

```cs
global::System.Console.WriteLine("Using global namespace");
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What do you think about empty destructor?

An **empty destructor** (officially called a **finalizer** in C#) is a major anti-pattern and should be avoided. Even with no code, it has a negative performance impact:

**Why it\'s harmful:**

- The GC moves objects with finalizers to the **finalization queue**, requiring an extra GC cycle to collect them.
- An empty destructor causes this overhead without any benefit.
- Objects survive an extra GC generation, increasing memory pressure.

**Example:**

```cs
// BAD — empty destructor adds GC overhead with zero benefit
public class MyClass
{
    ~MyClass() { } //  Remove this
}

// GOOD — no destructor needed if there are no unmanaged resources
public class MyClass
{
    // No destructor — GC collects it efficiently in one cycle
}
```

**Note:** 

Only add a destructor/finalizer if the class **directly owns unmanaged resources** (e.g., native handles, COM objects). And if you have a finalizer, always also implement `IDisposable` and call `GC.SuppressFinalize(this)` in `Dispose()`.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are the different types of "USING/HAS-A" relationship?

The different types of "USING" or "HAS-A" relationships in Object-Oriented Programming (OOP) are **Association**, **Aggregation**, and **Composition**. These relationships define how objects interact, contain, or manage the lifecycle of other objects instead of inheriting behavior through an "IS-A" (inheritance) relationship.

**1. Association (Uses-A, Loose Ownership)**

Association is a generic term for any relationship between objects, but in this specific context, it represents a structural relationship where objects work together without establishing a parent-child ownership. They simply pass messages or call methods on each other.

```cs
// Teacher knows about a Student but doesn\'t own it
public class Teacher { public void Teach(Student s) => Console.WriteLine($"Teaching {s.Name}"); }
public class Student { public string Name { get; set; } = ""; }
```

**2. Aggregation (Has-A, Weak Ownership)**

In an aggregation relationship, the child object can exist independently of the parent container. If the parent object is destroyed, the child object continues to exist elsewhere in the application lifecycle.

```cs
// Department contains Employees, but Employees can exist without a Department
public class Employee { public string Name { get; set; } = ""; }
public class Department
{
    private readonly List<Employee> _employees = [];
    public void Add(Employee e) => _employees.Add(e);
}
```

**3. Composition (Has-A, Strong Ownership)** 

In a composition relationship, the contained object cannot exist independently of its parent container. The parent object is responsible for creating and destroying the child object.

```cs
// Engine only exists as part of a Car — created and destroyed with it
public class Car
{
    private readonly Engine _engine = new Engine(); // Car owns Engine\'s lifecycle

    public void Start() => _engine.Start();
}

public class Engine { public void Start() => Console.WriteLine("Engine started"); }
```

**Summary:**

| Relationship  | Lifecycle dependency     | Example              |
|---------------|--------------------------|----------------------|
| Association   | Independent              | Teacher  Student    |
| Aggregation   | Part survives whole      | Department ’ Employee|
| Composition   | Part dies with whole     | Car ’ Engine         |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Differentiate between Composition vs Aggregation vs Association?

These are three types of **"has-a" relationships** between classes, differing in ownership and lifetime coupling.

**1. Association**

A general relationship where objects know about each other, but neither owns the other. Both live independently.

```cs
class Doctor {
    public Patient Patient { get; set; }  // Doctor knows about Patient
}

class Patient {
    public Doctor Doctor { get; set; }  // Patient knows about Doctor
}
// Doctor and Patient exist independently — one can exist without the other
```

**Key**: No ownership. Loosest coupling.

**2. Aggregation**

A "whole-part" relationship where the part can exist without the whole. The child\'s lifetime is independent.

```cs
class Department {
    public List<Employee> Employees { get; set; }  // Department has Employees
}

class Employee { }

// If Department is deleted, Employees still exist
var emp = new Employee();
var dept = new Department { Employees = new List<Employee> { emp } };
// dept goes away — emp survives
```

**Key**: Part can live without the whole. Shared ownership possible.

**3. Composition**

The part cannot exist without the whole. The whole creates and destroys its parts.

```cs
class House {
    private readonly Room _room;

    public House() {
        _room = new Room();  // House creates Room — owns it completely
    }
}

class Room { }

// If House is destroyed, Room is destroyed with it
// Room has no meaning outside of a House
```

**Key**: Part\'s lifetime is tied to the whole. Exclusive ownership.

**Quick Comparison**

|            |Association|	Aggregation	|Composition|
|------------|------------|-------------|-----------|
|Ownership	 |None	      |Weak (shared)|	Strong (exclusive)|
|Lifetime dependency | Independent	|Independent	|Part dies with whole|
|Relationship |"uses-a"	|"has-a"|	"owns-a"|
|Example	|Doctor ↔ Patient | Department → Employee|	House → Room|

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are circular references?

A circular reference in C# occurs when two or more resources depend on each other directly or indirectly, creating an endless loop of dependencies. In C#, circular references generally manifest in three different layers: **Object Level (Memory)**, **Architecture Level (Projects)**, and **Dependency Injection (DI)**.

The .NET Garbage Collector handle object-level circular references, project-level circular dependencies cause compilation issues and typically indicate tight coupling. They are usually resolved interfaces, dependency inversion, or better architectural design.

**1. Object-Level Circular References**

This occurs in code when class instances hold references to each other. A classic example is a Parent-Child relationship or a doubly-linked list node

```cs
public class Parent 
{
    public Child MyChild { get; set; }
}

public class Child 
{
    public Parent MyParent { get; set; }
}

// Usage
Parent parent = new Parent();
Child child = new Child();

parent.child = child;
child.Parent = parent;
```

```
Parent ----> Child
  ^             |
  |             |
  |             v
  +-------------+
```

**2. Project-Level Circular References (Build Errors)**

This happens when Project A references Project B, and Project B tries to reference Project A.

```
ProjectA ---> ProjectB
ProjectB ---> ProjectA
```

This creates a build-time circular dependency and the compiler cannot resolve it.

**3. Dependency Injection Circular References**

This happens when you configure your application\'s DI container (like the native .NET IServiceCollection) to resolve services that mutually require each other in their constructors.

```cs
public class ServiceA(IServiceB serviceB) { }
public class ServiceB(IServiceA serviceA) { }
```

**How to Avoid Circular Dependencies**

**1. User Interfaces**

```cs
public interface IParent
{
    string Name { get; }
}

public class Parent : IParent 
{

}

Public class Child 
{
    public IParent Parent { get; set; }
}
```

This reduces coupling and follows the Dependency Inversion Principle (DIP).

**2. Refactor the Design**

If two classes constantly need each other, it may indicate a design issue. Consider introducing a mediator, service, or shared abstraction.

**3. Use a Shared Contract Library**

For project-level circular dependencies:

```
     Contracts
     ^        ^
     |        |
  ProjectA ProjectB
```

Move common interfaces/models into a separate project referenced by both.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Explain weak and strong references?

**1. Strong References**

A strong reference tells the Garbage Collector that the object is currently in use. As long as a strong reference to an object exists, the GC is strictly forbidden from collecting it.

```cs
// This is a strong reference
MyClass obj = new MyClass(); 
```

**2. Weak References**

A weak reference allows you to access an object, but it does not protect the object from the Garbage Collector. If the GC runs and finds that an object only has weak references pointing to it, it will destroy the object and reclaim the memory anyway.

```cs
// Creating a weak reference
var obj = new MyClass();
var weak = new WeakReference<MyClass>(obj);

obj = null; // remove strong reference — GC may now collect it

// Always use TryGetTarget — the object may be gone
if (weak.TryGetTarget(out var target))
{
    target.DoSomething(); // still alive
}
else
{
    // collected — recreate or handle accordingly
}
```

**When to use weak references**

- **Caches** - Avoid holding memory when system is under pressure
- **Event handlers** - Prevent memory leaks when subscriber outlives publisher
- **Large objects you can recreate** - Pay memory cost only when needed

**Note:** 

As long as at least one **strong reference** exists, the GC will not collect the object. When all strong references are removed, the GC may collect it — and any `WeakReference<T>` pointing to it will return `false` from `TryGetTarget`.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How can you use Interfaces in C# to reduce coupling and improve maintainability?

Interfaces reduce coupling by allowing classes to depend on abstractions rather than concrete implementations. This makes the code more flexible, testable and maintainable because implementation can be changed, extended, or mocked without modifying the consuming classes. Interface also support Dependency Injection and help achieve the Open/Close principle.

Interfaces reduce coupling and improve maintainability by acting as a strict behavioral contract between components, ensuring that a class depends on *what* an object can do rather than *how* it does it

**Coupling**

Coupling refers to how dependent one class in on another

**Example:**

```cs
// Tightly Coupled Code

public class EmailService
{
    public void Send(string message)
    {
        Console.WriteLine($"Email Sent: {message}");
    }
}

public class NotificationManager
{
    private EmailService _emailService = new EmailService();

    public void Notification(string message)
    {
        _emailService.Send(message);
    }
}
```

**Problems:**

* NotificationManager depends directly on EmailService.
* Difficult to replace with SMS or WhatsApp notifications.
* Hard to unit test because the dependency is fixed.

**Using Interface to Reduce Coupling**

**Step 1:** Create an Interface

```cs
public interface INotificationService
{
    void Send(string message);
}
```

**Step 2:** Implement the Interface

```cs
public class EmailService : INotificationService
{
    public void Send(string message)
    {
        Console.WriteLine($"Email Sent: {message}");
    }
}

public class SmsService : INotificationService 
{
    public void Send(string message) 
    {
        Console.WriteLine($"SMS Sent: {message}");
    }
}
```

**Step 3:** Depend on the Interface

```cs
public class NotificationManager 
{
    private readonly INotificationService _notificationService;

    public NotificationManager(INotificationService notificationService)
    {
        _notificationService = notificationService;
    }

    public void Notification(string message) 
    {
        _notificationService.Send(message);
    }
}
```

**Usage**

```cs
// Email Service
INotificationService service = new EmailService();
NotificationManager manager = new NotificationManager(service);

manager.Notification("Email Notification Message!");

// SMS Service
INotificationService smsService = new SmsService();
manager = new NotificationManager(smsService);

manager.Notification("SMS Notification Message!");
```

**Benefits**

* **Reduced Coupling**: Classes depend on abstractions, not concrete classes
* **Better Maintainability**: Implementations can change independently
* **Extensibility**: New implementations can be added easily
* **Testability**: Mock implementations can be injected
* **Dependency Injection**: Works seamlessly with ASP.NET Core DI
* **Open/Close Principle**: Extend behavior without modifying existing code 

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the purpose of the `volatile` keyword in C#?

The `volatile` keyword in C# is used in **multithreading programming** to indicate that a field\'s value may be modified by multiple threads concurrently. It tells the compiler and runtime not to optimize access to that field in a way that could cause one thread to see a stale value.

It prevents certain compiler and CPU optimizations but does not provide atomicity or full thread safety. For complex synchronization, `lock` or `Interlocked` should be used instead.

**Why do we need volatile**

Normally, for performance reasons, a CPU or compiler may:

* Cache a variable\'s value in a register
* Reorder memory read/write operations.

In a multithreaded application, this can cause one thread to see an outdated value. Marking a filed as **volatile** helps ensure that reads and writes occur directly against memory with appropriate visibility guarantees.

**Example:**

```cs
public class SharedState
{
    private volatile bool _running = true; // ensures all threads see the latest value

    public void Stop() => _running = false;

    public void WorkLoop()
    {
        while (_running) // each iteration re-reads from memory
        {
            // do work
        }
        Console.WriteLine("Loop stopped.");
    }
}

var state = new SharedState();
var worker = Task.Run(state.WorkLoop);

await Task.Delay(100);
state.Stop(); // another thread sets _running = false
await worker;
```

**When to use:** Simple flag variables read/written by multiple threads where full `lock` or `Interlocked` is overkill. For compound operations or incrementing, use `Interlocked` instead.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the purpose of the `checked` keyword in C#?

The `checked` keyword in C# is used to **enable overflow checking** for integral numeric operations and conversions. When an arithmetic exceeds the range of the target data type, a `System.OverflowException` is thrown instead of silently wrapping around.

**Example:**

```cs
int max = int.MaxValue; // 2,147,483,647

// Unchecked (default) — wraps around silently
int overflowed = max + 1;
Console.WriteLine(overflowed); // Output: -2147483648 (wrong!)
```
```cs
// 1. Expression Form 
try
{
    int max = int.MaxValue;
    int result = checked(max + 1); 
}
catch (OverflowException ex)
{
    Console.WriteLine(ex.Message); // Arithmetic operation resulted in an overflow
}
```
```cs
// 2. Statement Block Form
checked
{
    int a = int.MaxValue;
    int b = a + 1; //  throws OverflowException
}
```

**2. `unchecked` keyword** 

The unchecked keyword in C# is used to suppress overflow checking for integral-type arithmetic operations and conversions. When an overflow occurs, C# does not throw an exception. Instead, the value wraps around and any excess bits are discarded.

```cs
int hash = unchecked(int.MaxValue + 1); // -2147483648 — intentional wrap
```

**checked vs unchecked**

|Feature  | checked | unchecked |
|---------|--------|-----------|
|Overflow detection | Yes | No |
|Overflow behavior | Throw OverflowException | Wraps/truncates value|
|Data safety | High | Lower |
|Performance | Slight overhead | Faster |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the purpose of the `base` keyword in C#?

The **base** keyword in C# is used in a derived class to access members of its parent class. It is primarily used to call base class constructors, involve overridden base class methods, and access hidden base class members. 

**1. Call a base class method that has been overridden**

When a derived class overrides a method, you can still invoke the original implementation using **base**.

**Example:**

```cs
class Animal
{
    public virtual void Speak()
    {
        Console.WriteLine("Animal Speaks");
    }
}

class Dog : Animal 
{
    public override void Speak()
    {
        base.Speak(); // Calls Animal.Speak();
        Console.WriteLine("Dog barks");
    }
}
```

**2. Call a base class constructor**

Use **base(...)** to explicitly invoke a constructor of the parent class. This is commonly used when the base class requires parameters.

```cs
class Person
{
    public Person(string name) 
    {
        Console.WriteLine($"Name: {name}");
    }
}

class Employee : Person 
{
    public Employee(string name) : base(name)
    {
        Console.WriteLine("Employee Created");
    }
}
```

**3. Access Hidden Base Class Members**

If a derived class defines a member with the same name as the base class member, base lets you access the parent\'s version.

```cs
class Parent
{
    public string Name = "Parent";
}

class Child : Parent
{
    public string Name = "Child";
    public void Display() 
    {
        Console.WriteLine(base.Name); //Parent
        Console.WriteLine(Name); // Child
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the purpose of the `params` keyword in C#?

The **params** keyword in C# enables a method to accept a variable number of arguments of the same type. It simplifies method calls by allowing multiple values to be passed without explicitly creating an array. The **param** parameter must be be the last parameter in the method and only one **params** parameter is allowed per method.

**Example:**

```cs
public static void DisplayNumbers(params int[] numbers)
{
    foreach(int number in numbers)
    {
        Console.WriteLine(number);
    }
}

// Usage
DisplayNumbers(10, 20, 30);
DisplayNumbers(1, 2, 3, 4, 5);
DisplayNumbers(); // Valid
```

**Note:**

- Only one `params` parameter per method.
- Must be the last parameter.
- Cannot be combined with `ref`/`out`.
- **C# 13 enhancement:** `params` now works with any collection type (`IEnumerable<T>`, `Span<T>`, `ReadOnlySpan<T>`, `List<T>`, etc.) — not just arrays.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the `async` and `await` keyword in C#?

In C#, `async` and `await` are keywords used to write asynchronous code, allowing you to perform long-running tasks like database queries, network requests, or file I/O without freezing the main thread. This ensures your user interfaces remain responsive and server applications utilize resources efficiently.  

* **async keyword**: Placed in a method signature to signal that the method is asynchronous and enables the use of the await keyword inside it. An async method runs synchronously until it hits its first await expression.  

* **await keyword**: Suspends the execution of the method and yields control back to the caller while the underlying task executes in the background. Once the task finishes, execution resumes right where it left off. 

**Example:**

```cs
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main() 
    {
        Console.WriteLine("Start");

        await WaitAsync();

        Console.WriteLine("End");
    }

    static async Task WaitAsync()
    {
        await Task.Delay(3000); //Wait for 3 seconds asynchronously
    }
}

// Output

// Start
// (waits 3 seconds)
// End 
```

**Common Usage:**

* Database Queries (**ToListAsync**, **ExecuteReaderAsync**)
* HTTP/API Calls (**GetAsync**, **PostAsync**)
* File Operations (**ReadAllTextAsync**, **WriteAllTextAsync**)
* Azure Storage/Service Bus Operations
* Long-running I/O Operations

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between `override` and `new` keywords?

In C#, the `override` keyword replaces a **virtual** base class method to achieve runtime polymorphism, whereas the `new` keyword **hides** a base class method without participating in polymorphism and uses compile-time resolution.

**1. `override` Keyword**

Use override when you want the derived class to provide a new implementation of a virtual, abstract, or already overridden method.

**Example:**

```cs
public class Animal
{
    public virtual void Speak()
    {
        Console.WriteLine("Animal speaks");
    }
}

public class Dog : Animal
{
    public override void Speak() 
    {
        Console.WriteLine("Dog barks");
    }
}

Animal obj = new Dog();
Console.WriteLine(obj.Speak()); // Output: Dog barks
```

Key Points

* Base method must be marked **virtual**, **abstract**, or **override**.
* Supports **runtime polymorphism**.
* Method called depends on the **actual object type**, not the reference type.
* Recommended when extending inheritance hierarchies.

**2. `new` Keyword:**

Use **new** when you intentionally want to **hide** a member inherited from the base class.

**Example:**

```cs
public class Animal
{
    public void Speak()
    {
        Console.WriteLine("Animal speaks");
    }
}

public class Dog : Animal
{
    public new void Speak() 
    {
        Console.WriteLine("Dog barks");
    }
}

Animal obj = new Dog();
Console.WriteLine(obj.Speak()); // Output: Animal speaks
```

**Comparison Table**

| Feature             | `override`                     | `new`                     |
|---------------------|--------------------------------|---------------------------|
| Purpose             | Replaces base implementation   | Hide base implementation  |
| Polymorphism        | Runtime                        | Compile-time              |
| Method chosen by    | Object type                    | Reference type            |
| Typical Use         | Extending inherited behavior   | Intentional method hiding |

**Key takeaway:** Use `override` for true polymorphism. Use `new` only when you intentionally want to hide a base member without polymorphic dispatch — and document why.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Why do we need the `out` keyword?

In C#, the `out` keyword is primarily used to pass arguments to methods by reference, allowing a method to return multiple values from a single method call. While a standard method can only return one value via the `return` statement, `out` parameters let you pass additional variables into the method that the method must populate before it exits.

**1. Returning Multiple Values**

**Example:** 

```cs
void GetCoordinates(out int x, out int y)
{
    x = 10; // Must be assigned
    y = 20; // Must be assigned
}

// Usage
GetCoordinates(out int currentX, out int currentY);
Console.WriteLine($"X: {currentX}, Y: {currentY}");

```

**2. Try-Parse Pattern:**

The `int.TryParse` return a `bool` (whether the operation succeeded or failed) and use an `out` parameter to give you the actual parsed value if it succeeded.

**Example:** 

```cs
string input = "12345";

// If parsing succeeds, 'result' holds 12345 and the method returns true
if (int.TryParse(input, out int result))
{
    Console.WriteLine($"Success! Number is {result}");
}
else
{
    Console.WriteLine("Invalid number.");
}
```

**Tuples (Modern Alternatives):**

In modern C#, you can often use **Tuples** instead of `out` parameters to return multiple values, which results in cleaner, more readable code:

**Example:** 

```cs
// Using a Tuple instead of out parameters
(int x, int y) GetCoordinates() 
{
    return (10, 20);
}

var (x, y) = GetCoordinates();
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the purpose of the `yield` keyword in C#? Provide an example of using it with an iterator?

The `yield` keyword in C# is used to create an iterator. It allows you to return elements one at a time from a collection without creating and storing the entire collection in memory. Instead, values are generated lazily (on demand) when the caller enumerates them.

The C# compiler converts the iterator method into a state machine that implements `IEnumerable<T>` and `IEnumerator<T>`. The compiler automatically handles:

* Current position
* Resume point
* MoveNext()
* State tracking

**Key benefits:**

- **Lazy evaluation**: elements are generated on demand, not all at once.
- **Memory efficient**: no need to build a full collection in memory.
- Works with `foreach`, LINQ, and `await foreach` (when returning `IAsyncEnumerable<T>`).

**Example — synchronous iterator:**

```cs
using System;
using System.Collection.Generic;

class Program
{
    static IEnumerable<int> GetNumbers()
    {
        yield return 1;
        yield return 2;
        yield return 3;
    }
    static void Main()
    {
        foreach(int number in GetNumbers())
        {
            Console.WriteLine(number);
        }
    }
}

// Output
// 1
// 2
// 3
```

**Example — infinite sequence with `yield`:**

```cs
public IEnumerable<int> Fibonacci()
{
    int a = 0, b = 1;
    while (true)
    {
        yield return a;
        (a, b) = (b, a + b);
    }
}

var first10 = Fibonacci().Take(10).ToList();
Console.WriteLine(string.Join(", ", first10));
// Output: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34
```

**Example — async iterator:**

```cs
public async IAsyncEnumerable<string> ReadLinesAsync(string path)
{
    await foreach (var line in File.ReadLinesAsync(path))
    {
        yield return line.ToUpperInvariant();
    }       
}

await foreach (var line in ReadLinesAsync("data.txt"))
{
    Console.WriteLine(line);
}
```

**When should use yield**

* Reading large files line by line
* Streaming database/query results
* Tree/graph traversal
* Generating sequences
* Custom collections
* LINQ-style data processing

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between `ref` and `out` keywords?

The `ref` requires the variable to be initialized before being passed and allows the method to both read and modify the value. `out` does not require initialization before the call, but the method must assign a value before returning. `ref` is used for input/output parameters, whereas `out` is typically used to return additional values from a method.

**Difference**

| Aspect | `ref` | `out` |
|--------|-------|-------|
| Must be initialized before call | **Yes** — caller must assign first | **No** — can be uninitialized |
| Method must assign before return | No — method may or may not modify it | **Yes** — method must assign before returning |
| Primary use | Two-way data exchange | Return multiple values from a method |
| Inline declaration | No | Yes — `out int result` |
| Discard allowed | No | Yes — `out _` |

**Example:** `ref`**

```cs
/**
 * The variable must already have a value
 */
class Program
{
    static void Double(ref int number)
    {
        number *= 2;
    }
    static void Main()
    {
        int x = 10
        Double(ref x);
        
        Console.WriteLine(x); // 20
    }
}
```

**Example:** `out`

```cs
/*
 * The variable does not need to be initialized
 */
class Program
{
    static void GetValues(out in result) 
    {
        result = 10; // Mandatory
    }
    static void Main()
    {
        int x; // Not initialized

        GetValues(out x);
        Console.WriteLine(x); // 10
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is a `partial` class in C#?

A **partial class** allows a class definition to be split across multiple files using the **partial** keyword. The compiler combines all parts into a single class at compile time. It is commonly used to separate auto-generated code from custom code and to improve maintainability of large classes.

**Use cases:**

- Machine-generated code (e.g., source generators, designers, scaffolding) in one file + human-written logic in another.
- Large classes split for organizational clarity.

**Example:**

```cs
// File: EmployeeName.cs
public partial class Employee
{
    public string Name { get; set; }

    public void PrintName()
    {
        Console.WriteLine($"Employee Name: {Name}");
    }
}
```
```cs
// File: EmployeeAddress.cs
public partial class Employee
{
    public string Address { get; set; }

    public void PrintAddress()
    {
        Console.WriteLine($"Employee Address: {Address}");
    }
}
```
```cs
// Main Program: Program.cs
Employee emp = new Employee
{
    Name = "Pradeep",
    Address = "Bengaluru"
};

emp.PrintName();
emp.PrintAddress();
```

**Partial Methods:**

**Partial Methods** in C# are special methods that can be declared in one part of a partial `class`/`struct` and optionally implemented in another part. They are mainly used to provide extension points in generated code without impacting performance.

**Example:**

```cs
using System;

// 1. File A: The setup (Declaration)
public partial class DataProcessor
{
    partial void OnDataLoaded(string data);

    public void Load(string data)
    {
        // Calling the hook
        OnDataLoaded(data); 
    }
}

// 2. File B: The action (Implementation)
public partial class DataProcessor
{
    partial void OnDataLoaded(string data)
    {
        Console.WriteLine($"Loaded: {data}");
    }
}

// 3. Execution
class Program
{
    static void Main()
    {
        DataProcessor processor = new DataProcessor();
        processor.Load("Sample Data"); // Outputs: Loaded: Sample Data
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is a `static` class in C#?

A **static class** in C# is a class declared with the **static** keyword. It cannot be instantiated, can contain only static members, and is accessed using the class name rather than an object. Static classes are typically used for utility or helper methods, such as the .NET **Math** class.

**Key Characteristics**

- **No Instantiation**: You cannot create an object of a static class.

- **No Inheritance**: A static class is implicitly `sealed`. It cannot be used as a base class for other classes, and it can only inherit from `System.Object`.

- **Static Members Only**: It cannot contain instance fields, methods, or constructors. Adding a non-static member triggers a compile-time error.

- **Static Constructor**: It can feature a single static constructor to initialize static state. The .NET runtime automatically executes this constructor before the class is first accessed.

**Use cases:**

- Utility/helper methods (e.g., `Math`, `File`, `Path`).
- Extension method containers.
- Factory methods or constants shared globally.

**Example:**

```cs
/**
 * Static Class 
 */
public static class MathHelper
{
    public const double GoldenRatio = 1.6180339887;

    public static double CircleArea(double radius) {
        return Math.PI * radius * radius;
    } 

    public static int Clamp(int value, int min, int max) 
    {
        return Math.Max(min, Math.Min(max, value));
    }     
}

Console.WriteLine(MathHelper.CircleArea(5));   // Output: 78.53...
Console.WriteLine(MathHelper.Clamp(15, 0, 10)); // Output: 10
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are the different types of classes in C#?

In C#, a **class** is a blueprint for creating objects. C# supports several types of classes, each designed for a specific purpose.

**1. Concrete Class**

This is the standard, most common type of class. It can be instantiated using the `new` keyword and supports full object-oriented features like encapsulation, inheritance, and polymorphism.

```cs
public class Employee
{
    public string Name { get; set; }
}

Employee emp = new Employee();
```

**2. Abstract Class**

An abstract class acts as a partial blueprint meant only to be inherited by other subclasses. It cannot be instantiated directly. It can contain both fully implemented methods and unimplemented "abstract" methods that derived classes are strictly required to override.

```cs
public abstract class Animal
{
    public abstract void MakeSound();
}

public class Dog : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Bark");
    }
}
```

**3. Sealed Class**

A sealed class is the exact opposite of an abstract class; it cannot be inherited by any other class. Developers use the sealed modifier to prevent other programmers from overriding or altering the intended behavior of a critical system component.

```cs
public sealed class Logger 
{
    public void Log(string message)
    {
        Console.WriteLine(message);
    }
}
```

**4. Static Class**

A static class cannot be instantiated or inherited. It serves purely as a container for utility or helper methods. Every member inside it (methods, properties, fields) must also be declared as `static`, and they are accessed directly using the class name.

```cs
public static class MathHelper
{
    public static int Add(int a, int b)
    {
        return a + b;
    }
}

// Usage
int sum = MathHelper.Add(10, 20);
```

**5. Partial Class**

A partial class allows you to split a single class definition across multiple `.cs` files. When the application compiles, the .NET compiler merges these files into one seamless class. This is highly useful for organizing massive codebases or separating human-written logic from auto-generated UI code.

```cs
// Person1.cs
public partial class Person
{
    public string FirstName { get; set; }
}
```

```cs
// Person2.cs
public partial class Person
{
    public string LastName { get; set; }
}
```

**6. Nested Class**

A nested class is a class declared entirely inside another class. It is typically used to hide helper components that are only relevant to the operation of the outer class, thus enhancing encapsulation.

```cs
public class Outer
{
    public class Inner 
    {
        public void Display()
        {
            Console.WriteLine("Nested Class");
        }
    }
}
```

**7. Generic Class**

Generic classes allow you to define a class with type placeholders (`<T>`). Instead of hardcoding a specific data type (like int or string), the specific type is defined dynamically when the object is created. This maximizes code reusability and type safety.

```cs
public class Repository<T>
{
    public T Data { get; set; }
}

// Usage
Repository<string> repo = new Repository<string>();
```

**8. Record Class**

A record class is a modern C# feature designed specifically for immutable data modeling rather than operational logic. Records provide built-in functionality for value-based equality checking and concise syntax.

```cs
public record Employee(int Id, string Name);
```

**Summary Comparison**

| Class type         | Can Create Object? | Can Inherit? | Common Use         |
|--------------------|--------------------|--------------|--------------------|
| **Concrete class** | Yes                | Yes          | Regular classes    |
| **Abstract class** | No                 | Yes          | Base classes       |     
| **Sealed class**   | Yes                | No           | Prevent inheritance|
| **Static class**   | No                 | No           | Utility methods    |
| **Partial class**  | Yes                | Yes          | Split class across files|
| **Generic class**  | Yes                | Yes          | Reusable type-safe code|
| **Record class**   | Yes                | Yes          | Immutable data models|
| **Nested class**   | Yes                | Yes          | Helper classes      |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Are private class members inherited to the derived class?

Yes — private members are inherited (they exist in memory), but they are not directly accessible in derived classes.

The derived class contains the private members of the base class as part of its object layout, but the compiler prevents direct access to them from derived class code.

**Example:**

```cs
public class BaseClass
{
    // Inherited, but NOT accessible by DerivedClass
    private int _secretCode = 12345; 

    // Inherited AND accessible. Provides an indirect way to access the private field.
    public int GetSecretCode() 
    {
        return _secretCode; 
    }
}

public class DerivedClass : BaseClass
{
    public void Display()
    {
        // Console.WriteLine(_secretCode); // Compile Error: '_secretCode' is inaccessible due to its protection level.
        
        Console.WriteLine(GetSecretCode()); //  Works! Accesses the inherited private field via an inherited public method.
    }
}
```

**Summary:**

| Access Modifier | Inherited | Accessible in Derived Class |
|-------------|-----|-----|
| `public`    | Yes | Yes |
| `protected` | Yes | Yes |
| `internal`  | Yes (same assembly) | Yes (same assembly) |
| `private`   | Yes | No  |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between a struct and a class in C#?

A `class` is a reference type stored on the heap and supports inheritance, polymorphism, and shared references. A `struct` is value type that stores data by value, creates copies during assignment, cannot participate in class inheritance, and is best suited for small, immutable data structures like Point, DateTime etc.

| Feature                 | `class`                              | `struct`                              |
|-------------------------|--------------------------------------|---------------------------------------|
| Type                    | Reference Type                       | Value Type                            |
| Memory Allocation       | Heap                                 | Stack (typically) or inline            |
| Nullability             | Can be `null`                        | Cannot be `null` (unless `Nullable<T>`)|
| Assignment              | Copies the reference                 | Copies the entire value               |
| Inheritance             | Supports full inheritance            | Cannot inherit (only interfaces)      |
| Default Constructor     | Compiler generates one               | Auto-provided; custom allowed (C# 10+)|
| `record` syntax         | `record class` (C# 9+)              | `record struct` (C# 10+)             |
| Performance             | Better for large objects            | Better for small lightweight objects    |
| Destructor              | Supported                           | Not Supported                           |

**Example:** Class (Reference Type)

```cs
public class PointClass 
{ 
    public int X; 
}

var a = new PointClass { X = 10 };
var b = a;       // b references the same object
b.X = 20;

Console.WriteLine(a.X); // Output: 20 (same object)
```

**Example:** Struct (Value Type):

```cs
public struct PointStruct 
{ 
    public int X; 
}

var a = new PointStruct { X = 10 };
var b = a;       // b is a copy
b.X = 20;

Console.WriteLine(a.X); // Output: 10 (original unchanged)
```

**Guidelines:**
- Use `class` for complex objects with behavior, identity, or mutable state.
- Use `struct` for small, immutable, frequently copied data (e.g., coordinates, colors, currency).
- Prefer `readonly record struct` for immutable value objects in modern .NET.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between `public`, `private`, `protected`, and `internal` access modifiers?

Access modifiers control the visibility and accessibility of types and members in C#.

| Access Modifier       | Accessible from                                      |
|-----------------------|------------------------------------------------------|
| `public`              | Anywhere (same assembly + other assemblies)          |
| `private`             | Only within the same class or struct                 |
| `protected`           | Same class + derived classes (any assembly)          |
| `internal`            | Anywhere within the **same assembly**                |
| `protected internal`  | Same assembly **or** derived classes in any assembly |
| `private protected`   | Same class + derived classes within the **same assembly** (C# 7.2+) |
| `file` (C# 11+)       | Only within the same **source file**                 |

**Example:**

```cs
public class BankAccount
{
    private decimal _balance;          // only this class
    protected string OwnerId { get; }  // this class + subclasses
    internal string BranchCode { get; } // same assembly

    public BankAccount(string ownerId, string branchCode)
    {
        OwnerId = ownerId;
        BranchCode = branchCode;
    }

    public void Deposit(decimal amount)
    {
        if (amount <= 0) throw new ArgumentException("Must be positive");
        _balance += amount;
    }

    public decimal GetBalance() => _balance;
}

public class PremiumAccount : BankAccount
{
    public PremiumAccount(string ownerId) : base(ownerId, "PREM")
    {
        Console.WriteLine(OwnerId);    // OK: protected
        Console.WriteLine(BranchCode); // OK: internal (same assembly)
        // Console.WriteLine(_balance); // Error: private
    }
}
```

**`file` modifier (C# 11+):**

```cs
// Only usable within this .cs file — useful for source generators
file class InternalHelper
{
    public static void DoWork() => Console.WriteLine("Working...");
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. C# provides a default constructor for me. I write a constructor that takes a string as a parameter, but want to keep the no parameter one. How many constructors should I write?

**You need to write 2 constructors explicitly.**

When you add any constructor with parameters, the compiler stops generating the default (no-parameter) constructor automatically. To keep both, you must declare both explicitly:

**Example:**

```cs
public class Person
{
    public string Name { get; }

    // 1. Explicit no-parameter constructor (compiler no longer auto-generates this)
    public Person()
    {
        Name = "Unknown";
    }

    // 2. Parameterized constructor
    public Person(string name)
    {
        Name = name;
    }
}

var p1 = new Person();          // uses no-param constructor
var p2 = new Person("Pradeep"); // uses string constructor

Console.WriteLine(p1.Name); // Output: Unknown
Console.WriteLine(p2.Name); // Output: Pradeep
```

**Tip:** Use constructor chaining (`this()`) to avoid duplication:

```cs
/**
 * Constructor Chaining
 */
public class Person
{
    public string Name { get; }
    public int Age { get; } 

    public Person() : this("Unknown") 
    { 
        // chains to string ctor
    }            
    public Person(string name) : this(name, 0) 
    { 
        // chains to full ctor
    }   
    public Person(string name, int age) 
    { 
        Name = name; 
        Age = age; 
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Why do we need constructors?

Constructors are special methods in C# that are automatically executed when an object is created. Their primary purpose is to initialize an object\'s state and ensure it starts in a valid condition.

**Reasons we need constructors:**

| Purpose | Description |
|---------|-------------|
| **Initialization** | Set fields/properties to meaningful initial values |
| **Validation** | Enforce invariants — reject invalid state at creation time |
| **Dependency injection** | Receive required dependencies when the object is created |
| **Encapsulation** | Control how an object is constructed |

**Example:**

```cs
public class BankAccount
{
    public string Owner { get; }
    public decimal Balance { get; private set; }

    // Constructor enforces invariants
    public BankAccount(string owner, decimal initialDeposit)
    {
        if (string.IsNullOrWhiteSpace(owner))
            throw new ArgumentException("Owner name required");
        if (initialDeposit < 0)
            throw new ArgumentOutOfRangeException(nameof(initialDeposit), "Must be >= 0");

        Owner   = owner;
        Balance = initialDeposit;
    }

    public void Deposit(decimal amount) => Balance += amount;
}

var acc = new BankAccount("Pradeep", 1000m);
Console.WriteLine($"{acc.Owner}: {acc.Balance:C}"); // Pradeep: 1,000.00

// var bad = new BankAccount("", -100); //  throws at construction
```

**Primary constructors (C# 12 / .NET 8+):**

```cs
// Concise — parameters available throughout the class
public class Product(string name, decimal price)
{
    public string Name  { get; } = name;
    public decimal Price { get; } = price > 0 ? price
        : throw new ArgumentException("Price must be positive");
}

var p = new Product("Laptop", 999m);
Console.WriteLine($"{p.Name}: {p.Price:C}"); // Laptop: 999.00
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. In parent child which constructor fires first?

The **base (parent) class constructor always fires first**, before the derived (child) class constructor. This guarantees that the base part of the object is fully initialized before derived initialization runs.

**Example:**

```cs
using System;

public class Parent
{
    public Parent()
    {
        Console.WriteLine("1. Parent constructor executed.");
    }
}

public class Child : Parent
{
    public Child()
    {
        Console.WriteLine("2. Child constructor executed.");
    }
}

// Execution:
var baby = new Child();

// Output:
// 1. Parent constructor executed.
// 2. Child constructor executed.
```

**With parameterized constructors and `base()`:**

```cs
public class Animal
{
    public string Name { get; }
    public Animal(string name)
    {
        Name = name;
        Console.WriteLine($"Animal created: {name}");
    }
}

public class Dog : Animal
{
    public string Breed { get; }
    public Dog(string name, string breed) : base(name) // base runs first
    {
        Breed = breed;
        Console.WriteLine($"Dog created: {breed}");
    }
}

var d = new Dog("Rex", "Labrador");
// Output:
// Animal created: Rex       base runs first
// Dog created: Labrador     derived runs second
```

**Note:** The `base()` call (explicit or implicit) always executes before the body of the derived constructor.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the Constructor Chaining in C#?

Constructor chaining is a technique in C# where one constructor calls another constructor within the same class (using `this`) or in a base parent class (using `base`) to reduce code duplication and centralize initialization logic.

**1. Constructor Chaining using `this`**

**Example:**

```cs
public class Employee
{
    public string Name { get; set; }
    public int Age { get; set; }

    public Employee() : this("Unknown", 0)
    {
    }

    public Employee(string name) : this(name, 0)
    {
    }

    public Employee(string name, int age)
    {
        Name = name;
        Age = age;
    }
}
// Usage
Employee e1 = new Employee();
Employee e2 = new Employee("Pradeep");
Employee e3 = new Employee("Pradeep", 28);
```

**2. Constructor Chaining using `base`**

**Example:**

```cs
public class Person
{
    public string name { get; set; }

    public Person(string name)
    {
        Name = name;
    }
}

public class Employee : Person
{
    public int EmployeeId { get; set; }

    public Employee(string name, int employeeId) : base(name)
    {
        EmployeeId = employeeId;
    }
}

// Usage
Employee emp = new Employee("Pradeep", 1001);
```

**Advantages of Constructor Chaining**

- Eliminates duplicate initialization code
- Improves maintainability
- Ensures consistent object creation
- Makes constructors easier to understand
- Supports Dependency Injection patterns


<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are the different ways a method can be overloaded?

**Method overloading** means defining multiple methods in the same class with the same name but different **method signatures**. The compiler picks the correct overload at compile time based on argument types. It is a form of **compile-time polymorphism** (static polymorphism).

In C#, method overloading is a feature of compile-time polymorphism that allows a class to have multiple methods with the same name but different behaviors.
To overload a method, you must change its method signature. The compiler distinguishes between methods based on three primary factors:

**1. By the Number of Parameters**

You can overload a method by changing how many arguments it accepts.

```cs
public class Calculator
{
    // Takes 2 parameters
    public int Add(int a, int b) => a + b;

    // Overloaded: Takes 3 parameters
    public int Add(int a, int b, int c) => a + b + c;
}
```

**2. By the Type of Parameters**

You can keep the number of parameters the same but change their data types.

```cs
public class Printer
{
    // Takes an int
    public void Display(int number) => Console.WriteLine(number);

    // Overloaded: Takes a string
    public void Display(string text) => Console.WriteLine(text);
}
```

**3. By the Order of Parameter Types**

If a method takes multiple parameters of different types, changing the sequence of those types creates a valid overload.

```cs
public class Logger
{
    // Order: string, then int
    public void LogInfo(string message, int code) { }

    // Overloaded: int, then string
    public void LogInfo(int code, string message) { }
}
```

**4. By Parameter Modifiers (`ref`, `out`, `in`)**

You can overload a method by applying parameter modifiers like ref, out, or in. However, you cannot overload a method if the only difference is between ref and out.

```cs
public class DataProcessor
{
    // Standard pass-by-value
    public void Process(int value) { }

    // Overloaded: Pass-by-reference using ref
    public void Process(ref int value) { }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Is operator overloading supported in C#?

**Yes.** C# allows you to overload most built-in operators for custom types using the `operator` keyword on a `public static` method. It is commonly used to make custom types behave naturally, such as **Complex**, **Matrix**, **Money**, **Vector**, or **Fraction** classes.

**Commonly Overloadable Operators:** 

- `+`, `-`, `*`, `/`, `%`, `++`, `--`
- `==`, `!=`, `<`, `>`, `<=`, `>=`
- `!`, `~`, `true`, `false`
- `&`, `|`, `^`, `<<`, `>>` 

**Example:**

```cs
/**
 * Operator Overloading "+"
 */
public class Complex
{
    public int Real { get; set; }
    public int Imaginary { get; set; }

    public Complex(int real, int imaginary)
    {
        Real = real;
        Imaginary = imaginary;
    }

    public static Complex operator +(Complex a, Complex b)
    {
        return new Complex(
            a.Real + b.Real,
            a.Imaginary + b.Imaginary);
    }

    public override string ToString() 
    {
        return $"{Real} + {Imaginary}i";
    }
}

// Usage
Complex c1 = new Complex(2, 3);
Complex c2 = new Complex(4, 5);

Complex result = c1 + c2;

Console.WriteLine(result); // 6 + 8i
```

**Rules for Operator Overloading:** 

- Must be declared using the **operator** keyword.
- Most overloaded operators are declared as **public static**.
- At least one operand must be the containing type.
- Only predefined C# operators can be overloaded.

**Operators cannot be Overloaded:** 

- `=`  (assignment)
- `.`  (member access)
- `?.` (conditional)
- `new`
- `typeof`
- `is`
- `as`

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Can `this` be used within a static method?

**No**, you cannot use `this` inside a static method in C# because a static method belongs to the class itself, not to a specific object instance. The `this` keyword refers to the current instance of a class, and no instance exists in a static context. 

**Example:**

```cs
public class Counter
{
    public int Count = 0;

    // Instance method — 'this' works fine
    public void Increment()
    {
        this.Count++;  // OK: 'this' refers to the current Counter object
    }

    // Static method — 'this' is not allowed
    public static void Reset()
    {
        this.Count = 0;  // Compile error: 'this' not valid in static context
    }
}
```

The fix for the static method is to either pass an instance as a parameter, or make **Count** static too:

```cs
public static void Reset(Counter counter)
{
    counter.Count = 0;  // OK: explicit instance reference
}
```

**Why:** Static methods are resolved at compile time on the type, not a runtime instance. There is no object to which `this` could refer.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Can you declare an override method to be static if the original method is not static?

**No.** An overridden method must have the same static/instance behavior as the base method. If the original method is non-static (instance method), you can not override it with a **static** method.

**Example:**

```cs
public class Animal
{
    public virtual void Speak()
    {
        Console.WriteLine("Animal Sound");
    }
}

public class Dog : Animal
{
    public override void Speak()
    {
        Console.WriteLine("Bark");
    }
} 
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Why can you have only one static constructor?

A class can have only one static constructor because static constructors are parameterless, cannot be overloaded, and are executed automatically by the CLR only once per type. Allowing multiple static constructors would create ambiguity about execution order and type initialization, so C# restricts each type to a single static constructor.  

**Example:**

```cs
/**
 * Static Constructor
 */
public class AppConfig
{
    public static string ConnectionString { get; }
    public static int MaxRetries { get; }

    // One static constructor — no parameters, no access modifier
    static AppConfig()
    {
        ConnectionString = Environment.GetEnvironmentVariable("DB_CONN")
                           ?? "Server=localhost;Database=App";
        MaxRetries = 3;
        Console.WriteLine("AppConfig initialized once");
    }
}

// Accessed multiple times — static constructor runs only once
Console.WriteLine(AppConfig.ConnectionString); // "initialized once" printed here
Console.WriteLine(AppConfig.MaxRetries);       // no re-initialization
```

**Reasons only one is allowed:**

- **No parameters** — you can\'t distinguish overloads without parameters.
- **Single initialization** — the CLR guarantees it runs exactly once before any static member is first accessed.
- **Thread safety** — the CLR makes static constructor execution thread-safe automatically; multiple constructors would complicate this guarantee.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. When does the static constructor fire?

A static constructor is invoked automatically by the CLR before the first object of the class is created or before any static member is referenced. It executes only once during the application\'s lifetime for that type and cannot be called explicitly.

**Example 1:** First object creation

```cs
class Employee
{
    static Employee()
    {
        Console.WriteLine("Static Constructor");
    }
    public Employee()
    {
        Console.WriteLine("Instance Constructor");
    }
}

Employee emp = new Employee();
```
Output:
```
Static Constructor
Instance Constructor
```

**Example 2:** First access to a static member

```cs
class Employee
{
    static Employee()
    {
        Console.WriteLine("Static Constructor");
    }
    public static void Show()
    {
        Console.WriteLine("Static Method");
    }
}

Employee.Show();
```
Output:
```
Static Constructor
Static Method
```

**Example 3:** Called only once

```cs
class Employee
{
    static Employee()
    {
        Console.WriteLine("Static Constructor");
    }
    public Employee()
    {
        Console.WriteLine("Instance Constructor");
    }
}

new Employee();
new Employee();
```
Output:
```
Static Constructor
Instance Constructor
Instance Constructor
```

**Timing guarantees:**

- Runs at most **once** per application domain.
- Runs before any instance constructors or static method calls.
- The CLR ensures thread safety — even if multiple threads access the type simultaneously, the static constructor runs only once.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Can we declare a Public access modifier for a static constructor?

No, A static constructor cannot have any access modifier in C#. It is automatically invoked by the CLR for type initialization, so its accessibility is fixed and managed by the runtime. Therefore, keywords such as `public`, `private`, `protected`, or `internal` are not allowed.

**Why are access modifiers not allowed?**

A static constructor:

- Is called automatically by the CLR.
- Cannot be called explicitly from your code.
- Executes only once per type.
- Cannot be inherited or overloaded.
- Has no parameters.
- Cannot have access modifiers (public, private, protected, internal).

```cs
public class Employee
{
    //  Compile error CS0515: access modifiers are not allowed on static constructors
     public static Employee() 
     {

     }

    // … Correct — no access modifier
    static Employee()
    {
        Console.WriteLine("Static Constructor");
    }
}
```

**Summary of static constructor rules:**

| Rule | Value |
|------|-------|
| Access modifier | None (not allowed) |
| Parameters | None (not allowed) |
| Return type | None |
| Can be overloaded | No — only one allowed |
| Called by | CLR automatically |
| Called how many times | Once per AppDomain |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. If we declare Main() and a static constructor in the same class, which one will be called first?

The **static constructor** will always be called first. In C#, a static constructor is automatically executed before the first instance of the class is created or any static members are accessed. Since the `Main()` method is a static member of the class, the runtime must execute the static constructor before it can execute the code inside `Main()`.

**Example:**

```cs
using System;

class Program
{
    // Static Constructor
    static Program()
    {
        Console.WriteLine("Static Constructor Executed First!");
    }

    // Main Method
    static void Main(string[] args)
    {
        Console.WriteLine("Main Method Executed Second!");
    }
}
```
**Output**:
```
Static Constructor Executed First!
Main Method Executed Second!
```

**Why:** The CLR guarantees that all static members are initialized before any method of the type runs. Since `Main()` is a static method of `Program`, the CLR initializes `Program` (runs its static constructor) before entering `Main()`.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How does dependency inversion benefit?

The **Dependency Inversion Principle** reduces coupling by making high-level modules depend on interfaces rather than concrete implementations. This improves maintainability, testability, flexibility and extensibility, and it forms the foundation of Dependency Injection used in modern ASO.NET Core applications.

**Benefits:**

- Reduces coupling between layers.
- Makes code easier to test (inject mocks).
- Allows swapping implementations without changing consumers.
- Enables parallel development of components.

**Example:** Without DIP (tightly coupled — bad)

```cs
public class OrderService
{
    private EmailSender _emailSender = new EmailSender();

    public void PlaceOrder()
    {
        _emailSender.Send();
    }
}
```

**OrderService** is tightly coupled to **EmailSender**.

**Example:** With DIP (loosely coupled — good)

```cs
public interface IMessageSender
{
    void Send();
}

public class EmailSender : IMessageSender
{
    public void Send()
    {
        Console.WriteLine("Email Sent");
    }
}

public class OrderService
{
    private readonly IMessageSender _sender;

    public OrderService(IMessageSender sender) 
    {
        _sender = sender;
    }

    public void PlaceOrder()
    {
        _sender.Send();
    } 
}
```

Now **OrderService** depends only on **IMessageSender**.

**Benefits**: You can change the implementation without modifying business logic.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between a value type and a reference type in C#?

In C#, **value types** and **reference types** differ in how data is stored, copied, and passed around in memory.

| Feature           | Value Types | Reference Types |
|-------------------|-------------|-----------------|
| Memory Allocation | Stored on the Stack (usually, unless part of a reference type). | Stored on the Heap, while the pointer/reference is on the Stack. |
| Data Storage      | Contains the actual data directly. | Contains a pointer (reference) to the memory address of the data. |
| Assignment (=)    | Copies the actual value. Changing one copy does not affect the original. | Copies the reference. Both variables point to the same object in memory. |
| Memory Management | Automatically destroyed when they go out of scope. | Managed by the Garbage Collector (GC). |
| Nullability       | Cannot be null by default (requires Nullable<T> or ?). | Can be null by default. |
| Common Examples   | int, float, bool, char, struct, enum. | class, string, interface, delegate, arrays. |

**Example:** Value Type

```cs
/**
 * Value type — assignment copies the value
 */
int a = 10;
int b = a; // Copy the value

b = 20;

Console.WriteLine(a); // Output: 10  (a is unchanged — b got a copy)
Console.WriteLine(b); // Output: 20 
```

**Example:** Reference Type

```cs
/**
 * Reference type — assignment copies the reference
 */
class Employee
{
    public string Name;
}

Employee e1 = new Employee();
e1.Name = "Pradeep";

Employee e2 = e1; // Copy the reference

e2.Name = "Kumar";

Console.WriteLine(e1.Name); // Kumar
Console.WriteLine(e2.Name); // Kumar
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is encapsulation in C# and why is it important?

**Encapsulation** is one of the four fundamental principles of Object-Oriented Programming (OOP) that involves bundling data (fields) and methods (behavior) into a single unit (a class) while restricting direct access to some of the object\'s components. It is often referred to as "data hiding" because it prevents external code from arbitrarily inspecting or changing an object\'s internal state.

**Why Encapsulation is Important**

- **Control and Validation**: It prevents invalid data from entering your object. You can write validation logic inside a property to reject bad values before they are saved.

- **Flexibility and Maintainability**: You can change the internal implementation of a class without breaking the external code that uses it.

- **Security and Protection**: It hides sensitive data and prevents external code from accidentally corrupting the state of an object.

- **Read-Only / Write-Only Access**: You can easily make fields read-only or write-only by exposing only a get accessor or only a set accessor.

**How Encapsulation is Achieved in C#**

- Private fields
- public properties
- public methods
- Access modifiers (private, protected, internal, public)

**Example:**

```cs
/**
 * Encapsulation
 */
public class BankAccount
{
    // 1. Hide the data from direct external access
    private decimal _balance; 

    // 2. Expose controlled access via a Property
    public decimal Balance
    {
        get { return _balance; }
    }

    // 3. Control how the data is modified through methods
    public void Deposit(decimal amount)
    {
        if (amount <= 0)
        {
            throw new ArgumentException("Deposit amount must be positive.");
        }
        _balance += amount;
    }
}

// Usage
BankAccount acc = new BankAccount();
acc.Deposit(1000);
Console.WriteLine(acc.Balance);
```

Notice that the user cannot directly modify **balance**; they must use approved methods.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between encapsulation and abstraction in C#?

**Encapsulation** is the process of hiding and object\'s data and providing controlled access to it using access modifiers and properties. **Abstraction** is the process of hiding implementation details and exposing only the essential functionality using interface and abstract classes. In simple terms, **Encapsulation hides data**, while **Abstraction hides complexity**.

| Feature | Encapsulation | Abstraction|
|---------|---------------|------------|
| Core Goal | Protects an object\'s internal state from unauthorized or accidental modification. | Hides background implementation details so the user only interacts with a simple interface. |
| Focus | How an object does something securely. | What an object does conceptually. |
| C# Tools Used | Access Modifiers (`private`, `protected`), Properties (`get`/`set`). | `interface`, `abstract` classes, `virtual` methods. |
| Real-World Analogy | A steering wheel column that is bolted shut so you can\'t mess with the internal steering wires. | The steering wheel itself, which lets you turn the car without knowing how the steering column works. |

**Example:** Encapsulation

```cs
public class BankAccount
{
    // Hide the data from direct external access
    private decimal _balance; 

    public decimal Balance
    {
        get { return _balance; }
    }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
        {
            throw new ArgumentException("Deposit amount must be positive.");
        }
        _balance += amount;
    }
}

// Usage
BankAccount acc = new BankAccount();
acc.Deposit(1000);
Console.WriteLine(acc.Balance);
```

**Example:** Abstraction

```cs
public abstract class Vehicle
{
    public abstract void Start();
}

public class Car : Vehicle()
{
    public override void Start()
    {
        Console.WriteLine("Car Started");
    }
}

// Usage:
Vehicle vehicle = new Car();
vehicle.Start();
```

**Together:** Encapsulation protects the *state* inside `PushNotificationService`; abstraction hides *what service is used* from `AlertService`.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How can encapsulation be violated in C#?

Encapsulation in C# is violated when the internal state of an object is exposed or modified directly without controlled access. Common causes include public fields, exposing mutable collections, returning references to internal objects, excessive use of protected/internal members, reflection, unsafe code, and properties that lack validation.

**Common Violations:**

**1. Public fields — no validation possible:**

```cs
//  Violation — direct public field
public class Circle { public double Radius; } // can be set to -1

// … Fix — property with validation
public class Circle
{
    private double _radius;
    public double Radius
    {
        get => _radius;
        set => _radius = value >= 0 ? value
               : throw new ArgumentException("Radius must be ≥ 0");
    }
}
```

**2. Returning mutable collections directly:**

```cs
//  Violation — caller can mutate internal list
public class Roster
{
    private readonly List<string> _names = ["Alice", "Bob"];
    public List<string> Names => _names; // exposes the internal list
}

var r = new Roster();
r.Names.Clear(); // corrupts internal state!

// … Fix — return read-only view
public IReadOnlyList<string> Names => _names.AsReadOnly();
```

**3. Reflection — bypasses access modifiers (use only in exceptional scenarios):**

```cs
public class Secret { private int _code = 42; }

var s = new Secret();
var field = typeof(Secret).GetField("_code",
    System.Reflection.BindingFlags.NonPublic |
    System.Reflection.BindingFlags.Instance);

field!.SetValue(s, 999); //  bypasses encapsulation via reflection
```

**4. Overly broad access modifiers:**

```cs
//  Making implementation details public/internal unnecessarily
public class PaymentProcessor
{
    public string _internalToken = "abc123"; // should be private
}
```

**5. Mutable default property setters without validation:**

```cs
//  Auto-property with public setter — no opportunity to validate
public class Person
{
    public int Age { get; set; } // can be set to -1 or 999
}

// … Validate in setter or use init + constructor validation
public class Person
{
    private int _age;
    public int Age
    {
        get => _age;
        set => _age = value is >= 0 and <= 150 ? value
               : throw new ArgumentOutOfRangeException(nameof(value));
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Explain method hiding?

The **Method hiding** (also known as **shadowing**) occurs when a derived class defines a method with the same name and signature as a method in its base class, without overriding it. Instead of replacing the base class method behavior, it completely hides it from the scope of the derived class.

**Key difference from `override`:**
- `override` — the derived method replaces the base: called even through a base reference.
- `new` (hiding) — the derived method only applies when accessed via the derived type reference.

**Example:**

```cs
public class BaseClass
{
    public void Display()
    {
        Console.WriteLine("Display from BaseClass");
    }
}

public class DerivedClass : BaseClass
{
    // The 'new' keyword explicitly hides the base class method
    public new void Display()
    {
        Console.WriteLine("Display from DerivedClass");
    }
}

// Usage

// Case 1: Reference is DerivedClass
DerivedClass derived = new DerivedClass();
derived.Display(); 
// Output: Display from DerivedClass

// Case 2: Reference is BaseClass (Pointing to a DerivedClass object)
BaseClass polymorph = new DerivedClass();
polymorph.Display(); 
// Output: Display from BaseClass  <-- This is the "Hiding" effect!

```

**Why method hiding exists:**
- Versioning — a base class added a new method AFTER the derived class defined one with the same name; `new` prevents a compile warning while acknowledging the conflict.
- Intentional API divergence — rare, but sometimes a derived class needs a completely separate method with the same name.

**Why Method Hiding is Generally Discouraged:** 

Method hiding breaks the expected polymorphic behavior of object-oriented programming. If a developer treats your DerivedClass instance as a BaseClass reference, they might accidentally trigger old, unhidden logic, leading to subtle logic bugs.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are fields in C# and how do they differ from properties?

A **field** is a variable that directly stores data within a class, whereas a property provides controlled access to that data through get and set accessors. Fields are typically kept private, while properties are exposed publicly to support encapsulation, validation and business logic. In modern C#, public properties are preferred over public fields because they provide better maintainability and flexibility.

**What is a Field?**

A field is a private or protected storage location. It represents the raw data or "internal state" of an object. To maintain encapsulation, fields should almost never be public.

```cs
public class BankAccount
{
    // This is a field. It holds the raw data.
    private decimal _balance; 
}
```

**What is a Property?**

A property is an extension of a field. It does not actually store data itself. Instead, it exposes accessors (get and set blocks) which execute code when a value is read or changed. This allows you to add validation, logging, or access controls.

```cs
public class BankAccount
{
    private decimal _balance; // Field

    // This is a Property wrapping the field
    public decimal Balance
    {
        get { return _balance; }
        set 
        {
            if (value < 0) throw new ArgumentException("Balance cannot be negative!");
            _balance = value; // Validation passed, update the field
        }
    }
}
```

**Field types:**

| Modifier | Behaviour |
|----------|-----------|
| (none) | Instance field — one per object |
| `static` | Shared across all instances |
| `readonly` | Can only be assigned in declaration or constructor |
| `const` | Compile-time constant — implicitly `static` |
| `volatile`| It ensure the latest value is read from memory. Used in multithreading programming  |
| `private`| Accessible only within the same class |
| `public` | Accessible from anywhere |


**Field vs Property:**

| Feature | Field | Property |
|--------|-------|----------|
| Purpose| Stores data | Controls access to data|
| Encapsulation| Usually poor| Supports encapsulation|
| Validation| Cannot validate access| Can validate in set|
| Logic | No custom logic | Can contain business logic |
| Accessors | Not available | get and set |
| Data Binding| Not supported by many frameworks| Supported |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are records in C# and how do they differ from classes?

In C# 9+, records are a special reference type designed primarily for storing immutable data. They provide built-in value-based equality, concise syntax, and easier data modeling compared to regular classes.

**Record variants:**

| Kind | Syntax | Type |
|------|--------|------|
| `record` (class) | `record Person(string Name, int Age)` | Reference type |
| `record struct` | `record struct Point(int X, int Y)` | Value type |
| `readonly record struct` | `readonly record struct Point(int X, int Y)` | Immutable value type |

**Core Characteristics of Records**

**1. Concise Positional Syntax**

Declaring a data object as a class requires significant boilerplate code. A record allows you to declare a constructor, properties, and equality logic in a single line: 

```cs
// Generates an immutable type with Name and Age properties automatically
public record Person(string Name, int Age); 
```

**2. Value-Based Equality**

For a standard class, comparing two separate instances with identical values returns `false`. For a record, it returns `true` because the compiler evaluates the actual data values instead of the memory addresses.  

```cs
public record Employee(string Name, int Age);

var emp1 = new Employee("Pradeep", 28);
var emp2 = new Employee("Pradeep", 28);

Console.WriteLine(emp1 == emp2); // True
```

**3. Non-Destructive Mutation (`with` expression)**

Because records are optimized to be immutable, you cannot alter their properties directly after instantiation. Instead, you `use` the with expression to create a new instance with specific properties changed while copying the rest. 

```cs
public record Employee(string Name, int Age);

var emp1 = new Employee("Pradeep", 28);

var emp2 = emp1 with
{
    Age = 30
};

Console.WriteLine(emp1); // Employee { Name = Pradeep, Age = 28 }
Console.WriteLine(emp2); // Employee { Name = Pradeep, Age = 30 }
```

**4. Record with Additional Methods**

Records can contain methods, properties, constructors, and inheritance just like classes.

```cs
public record Employee(string Name, decimal Salary)
{
    public decimal AnnualSalary()
    {
        return Salary * 12;
    }
}

var emp = new Employee("Pradeep", 100000);

Console.WriteLine(emp.AnnualSalary()); // 1200000
```

**Record vs Class:**

| Feature | Record  | Class   |
|---------|---------|---------|
| Equality| Value-based|Reference based|
| Primary Constructor| Supported| Not Supported|
| Immutability| Encouraged | Optional|
| with Expression| Supported | Not Supported|
| Best for| Data transfer objects, models| Business logic and behavior|
| Inheritance | Supported | Supported |

**When should use Records**

- Creating DTOs (Data Transfer Objects)
- API request/response models
- Configuration objects
- Immutable domain data
- Objects identified by their values

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## # 5. INHERITANCE AND OOP

<br>

## Q. What is inheritance in C# and how does it work?

**Inheritance** in C# is a fundamental pillar of Object-Oriented Programming (OOP) that allows a new class to acquire, reuse, and modify the fields, methods, and properties of an existing class.

It establishes an "is-a" relationship between classes (e.g., a Car is a Vehicle), promoting code reusability and reducing redundancy by preventing you from writing the same code multiple times.

**Core Rules of C# Inheritance**

| Rule                    | Description                        |
|-------------------------|------------------------------------|
| Single Inheritance Only | A class can only inherit from one base class directly. C# does not support multiple class inheritance (e.g., class Car : Vehicle, Machine is invalid). |
| Interfaces for Multiple Inheritance | While you can only inherit from one class, you can implement multiple interfaces to achieve a similar result. |
| The System.Object Root | If you do not specify a base class, your class implicitly inherits from Microsoft\'s `System.Object`. |
| Constructors are Not Inherited | A derived class does not inherit the parent\'s constructors. However, it can call them using the base keyword to initialize parent fields. |
| Access Modifiers Matter | public and protected members are accessible in the child class, but private members remain hidden and cannot be accessed directly by the derived class. |

**Types of Inheritance Supported in C#**

- **Single Inheritance**: One child class inherits from one parent class.
- **Multilevel Inheritance**: A chain of inheritance where a derived class becomes the base class for another class (e.g., Grandchild : Child : Parent).
- **Hierarchical Inheritance**: Multiple child classes inherit from the exact same parent class. 

**Example:**

```cs
/**
 * Inheritance 
 */
class Employee
{
    public string Name { get; set; }

    public void Display()
    {
        Console.WriteLin($"Employee: {Name}");
    }
}

class Manager : Employee
{
    public void ApproveLeave()
    {
        Console.WriteLine("Leave Approved");
    }
}

// Usage:
Manager mrg = new Manager();

mgr.Name = "Pradeep";
mgr.Display();
mgr.ApproveLeave();
```
Output
```
Employee: Pradeep 
Leave: Approve
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between single inheritance and multiple inheritance in C#?

In C#, single inheritance allows a class to inherit from only one base class, whereas multiple inheritance (inheriting from more than one base class) is not directly supported. Instead, C# implements multiple inheritance indirectly through the use of interfaces.

**Comparison Overview**

| Feature    | Single Inheritance | Multiple Inheritance (via Interfaces) |
|------------|--------------------|---------------------------------------|
| **Definition** | A class inherits state and behavior from one parent class. | A class implements behavior from multiple interfaces. |
| **C# Native Support** | Fully supported natively using classes. | Supported only via interfaces; class-to-class multiple inheritance is banned. |
| **What is Inherited?** | Inherits fields, properties, methods, and data structures. | Inherits method signatures and properties (and default implementations since C# 8.0). |
| **Complexity & Ambiguity** | Low; clear hierarchy with no naming conflicts. | Can cause naming conflicts, which must be resolved using explicit interface implementation. |

**Example:**

```cs
/**
 * Single Inheritance
 */
public class Animal
{
    public void Eat()
    {
        Console.WriteLine("Eating...");
    }
}

public class Dog : Animal // Single Base Class
{
    public void Bark()
    {
        Console.WritLine("Barking...");
    }
}

Dog dog = new Dog();
dog.Eat(); // Inherited from Animal
dog.Bark();
```

**Multiple interface implementation (C# alternative to Multiple Inheritance):**

```cs
/**
 * Multiple Interface Implementation
 */
public interface IFly  
{ 
    void Fly(); 
}

public interface ISwim 
{ 
    void Swim(); 
}

// Implements multiple interfaces and tracks state via a Name property
public class Duck : IFly, ISwim
{
    public string Name { get; set; }

    public Duck(string name)
    {
        Name = name;
    }

    // Using modern C# expression-bodied syntax (=>) for concise code
    public void Fly() => Console.WriteLine($"{Name} can fly."); 
    public void Swim() => Console.WriteLine($"{Name} can swim."); 
}

// Usage
var duck = new Duck("Donald");
duck.Fly();   // Output: Donald can fly.
duck.Swim();  // Output: Donald can swim.
```

**Why C# avoids multiple class inheritance:** 

The **diamond problem** — if two base classes define the same method, the compiler cannot determine which version to call. Interfaces (with default implementations in C# 8+) sidestep this via explicit interface implementation.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How can you use the "base" keyword in C# to call the base class constructor?

The `base` keyword used in derived class constructor to explicitly call the **base (parent) class constructor**.

**Syntax:**

```cs
class DerivedClass : BaseClass 
{ 
    public DerivedClass(parameters) : base(arguments)
    {
        // Derived class constructor code
    }
}
```

**Example**

```cs
/**
 * Parameterized Base Constructors
 */
class Person
{
    public string Name;

    public Person(string name)
    {
        Name = name;
        Console.WriteLine("Person constructor called");
    }
}

class Employee : Person 
{
    public int EmployeeId;

    public Employee(string name, int id) : base(name) // Calls Person(string name)
    {
        EmployeeId = id;
        Console.WriteLine("Employee constructor called");
    }
}

// Usage
Employee emp = new Employee("Pradeep", 1001);
```
Output:
```
Person constructor called
Employee constructor called
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Can you explain polymorphism and how it is achieved in C#?

**Polymorphism** is an OOP concept that allows a single method, interface, or base class reference to represent different forms of objects and execute different behaviors. 

**Types of Polymorphism in C#** 

- Compile-Time Polymorphism
- Runtime Polymorphism

**1. Compile-Time Polymorphism (Static Polymorphism):**

Achieved using:

- Method Overloading
- Operator Overloading

The compiler decide which method to call during compilation.

**Example:**

```cs
/**
 * Method Overloading
 */
class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}

class Program
{
    static void Main()
    {
        Calculator calc = new Calculator();

        Console.WriteLine(calc.Add(10, 20)); // 30
        Console.WriteLine(calc.Add(5.5, 2.5)); // 8.0
    }
}
```
Here, the method name is the same(**Add**), but parameters differ. 

**2. Runtime Polymorphism (Dynamic Polymorphism)**

Achieved using:

- Inheritance
- Method Overriding
- `virtual` and `override` keywords

**Example:**

```cs
/**
 * Method Overriding
 */
class Animal
{
    public virtual void Sound()
    {
        Console.WriteLine("Animal makes sound");
    }
}

class Dog : Animal
{
    public override void Sound()
    {
        Console.WriteLine("Dog barks");
    }
}

class Cat : Animal
{
    public override void Sound()
    {
        Console.WriteLine("Cat meows");
    }
}

class Program
{
    static void Main()
    {
        Animal animal;

        animal = new Dog();
        animal.Sound();

        animal = new Cat();
        animal.Sound();
    }
}
```
Output
```
Dog barks
Cat meows
```
Even though the reference type is **Animal**, the correct override method is called based on the actual object type.  

**3. Polymorphism using Interfaces**

Interfaces are another common way to achieve polymorphism

**Example:**

```cs
interface INotification
{
    void Send();
}

class EmailNotification : INotification
{
    public void Send()
    {
        Console.WriteLine("Email Sent");
    }
}

class SmsNotification : INotification
{
    public void Send()
    {
        Console.WriteLine("SMS Sent");
    }
}

// Usage
INotification notification;

notification = new EmailNotification();
notification.Send();

notification = new SmsNotification();
notification.Send();
```
Output
```
Email Sent
SMS Sent
```

**Benefits of Polymorphism**

- Reduces code duplication
- Improves flexibility and maintainability
- Support Open/Close Principle(OCP)
- Makes applications easier to extend
- Enable loosely coupled design

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How can you use inheritance and polymorphism together to achieve dynamic dispatch in C#?

In C#, you combine **inheritance** and **runtime polymorphism** to achieve **dynamic dispatch** (or late binding) by using the `virtual`, `override`, and base reference mechanics. This allows a base-class reference to automatically invoke the correct child-class method execution at runtime based on the actual object type, rather than the reference type.

**How it works**

- Inheritance creates an "is-a" relationship.
- Polymorphism allows a base class reference to point to a derived class object.
- Virtual/Override methods enable dynamics dispatch.

**Example:**

```cs
/**
 * Dynamic Dispatch
 */
class Animal
{
    public virtual void Sound()
    {
        Console.WriteLine("Animal makes sound");
    }
}

class Dog : Animal
{
    public override void Sound()
    {
        Console.WriteLine("Dog barks");
    }
}

class Cat : Animal
{
    public override void Sound()
    {
        Console.WriteLine("Cat meows");
    }
}

class Program
{
    static void Main()
    {
        Animal a1 = new Dog(); // Upcasting
        Animal a2 = new Cat();
        
        a1.Sound();
        a2.Sound();
    }
}
```
Output
```
Dog barks
Cat meows
```

**Benefits**

- Extensible code
- Loose coupling
- Easier maintenance
- Follows Open/Closed Principle
- Commonly used in frameworks, dependency injection, and design patterns

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are the differences between virtual methods and abstract methods in C#, and when each should be used?

A virtual method contains a default implementation and can optionally be overridden by derived classes. An abstract method contains no implementation and must be overridden in every derived class. 

**Comparison of Method Types**

| Feature | Virtual Methods | Abstract Methods |
|---|---|---|
| Implementation | Contains a default code body | Contains no implementation body |
| Class Location | Can exist in standard or abstract classes | Must reside inside an abstract class |
| Override Rule | Overriding is optional for derived classes | Overriding is mandatory for child classes |
| Keyword | Declared with the `virtual` keyword | Declared with the `abstract` keyword |

**1. Virtual Method**

A virtual method provides a **default implementation** that derived classes may override if needed.

**Example:**

```cs
public class Animal
{
    // Provides a default — derived classes may or may not override
    public virtual string Sound() 
    {
        Console.WriteLine("Animal makes a sound");
    }
}

public class Dog : Animal
{
    public override string Sound() 
    {
        Console.WriteLine("Dogs barks");
    }
}

public class Cat : Animal
{
    // No Override
}

Animal a1 = new Dog();
Animal a2 = new Cog();

a1.Sound(); // Dog barks
a2.Sound(); // Animal makes a sound
```

When to use virtual

- A sensible default implementation exists.
- Some derived classes may need custom behavior.
- Overriding should be optional.

**2 Abstract Method**

An abstract method declares a contract but provides no implementation.

**Example:**

```cs
abstract class Animal
{
    public abstract void Speak();
}

class Dog : Animal
{
    public override void Speak()
    {
        Console.WriteLine("Dog barks");
    }
}

class Cat : Animal
{
    public override void Speak()
    {
        Console.WriteLine("Cat meows");
    }
}
```

**When to use Abstract:**

- Base class cannot provide meaningful implementation.
- Every derived class must have its own implementation.
- You want to enforce a contract.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you override a method in C#?

Method overriding in C# allows a derived class to provide a specific implementation of a method defined in a base class. The base method must be marked as **virtual**, **abstract**, or **override**, and the derived class implementations it using the **override** keyword. Method overriding enables runtime polymorphism. 

To override a method:

1. The base class method must be marked `virtual`, `abstract`, or `override`.
2. The derived class method must use the `override` keyword.
3. The signature (name, parameter types, return type) must match exactly.

**Example:**

```cs
public class Animal
{
    public virtual void MakeSound()                // virtual — can be overridden
    {
        Console.WriteLine("Animal makes a sound");
    }
}

public class Dog : Animal
{
    public override void MakeSound()        // overrides Animal.Speak
    {
        Console.WriteLine("Dog barks");
    }
}

public class Program 
{
    static void Main()
    {
        Animal animal = new Dog();
        animal.MakeSound(); // Output: Dog barks
    }
}
```

**How it works**

- The base class method is marked as **virtual**
- The derived class provides its own implementation using **override**.
- At runtime, the method corresponding to the actual object type is called (runtime polymorphism).

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is a Virtual Method in C#?

A **virtual method** is a method in a base class marked with the **virtual** keyword that allows derived classes to override its implementation using the **override** keyword. Virtual methods enable runtime polymorphism, where the method executed is determined by the actual object type at runtime rather than the reference type. 

**Example:**

```cs
public class Animal
{
    // Virtual method with a default implementation
    public virtual void MakeSound() 
    {
        Console.WriteLine("Animal Speaks");
    }
}

public class Dog : Animal
{
    public override string MakeSound() 
    {
        Console.WriteLine("Dog barks");
    }
}

public class Program
{
    Animal animal = new Animal();
    animal.MakeSound(); // Animal speaks

    Animal dog = new Dog();
    dog.MakeSound(); // Dog barks
}
```

Even though the reference type is **Animal**, the method of the actual object(**Dog**) is executed. This is called **runtime polymorphism** or **dynamic dispatch**.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Can you override private virtual methods?

**No.** A `private` method is not accessible in derived classes, so it cannot be overridden. The compiler will produce error **CS0621** if you try to mark a `private` method as `virtual`.

**Example:**

```cs
public class Base
{
    //  Compile error CS0621: 'Base.DoWork()' cannot be declared virtual
    // because it is private
    // private virtual void DoWork() { }

    // To allow overriding, minimum access must be protected (or higher):
    protected virtual void DoWork() 
    {
        Console.WriteLine("Base.DoWork");
    } 
}

public class Derived : Base
{
    protected override void DoWork() 
    {
        Console.WriteLine("Derived.DoWork");
    } 
}
```

**Note:** 

A private member is accessible only inside the class where it is declared. A derived class cannot access it, so it cannot override it.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How does inheritance promote code reusability?

Inheritance promotes code reusability in C# by allowing a derived (child) class to automatically inherit fields, properties, and methods from a base (parent) class without rewriting them. This centralizes shared logic in one place so you can build specialized classes on top of existing code.

**Inheritance benefits**

- **Code reuse**: common functionality is written once it the base class.
- **Reduced duplication**: derived classes don\'t repeat common code.
- **Maintainability**: changes to shared functionality can often be made in one place.
- **Extensibility**: derived classes add their own functionality.  
- **Polymorphism**: derived classes can override base-class behavior.

**Example:**

```cs
// Base class: defines shared data and behavior once
public class Employee
{
    public string Name { get; set; }
    public double Salary { get; set; }

    public virtual double GetPay()
    {
        return Salary;
    }

    // Reused by all subclasses automatically
    public void PrintPay()
    {
        Console.WriteLine($"{Name}: {GetPay()}");
    }
}

// Derived class: reuses Name, Salary, and PrintPay()
public class Manager : Employee
{
    public double Bonus { get; set; }

    // Customizes only what changes
    public override double GetPay()
    {
        return base.GetPay() + Bonus;
    }
}

// Usage
Employee[] staff =
{
    new Employee { Name = "Alice", Salary = 4000 },
    new Manager { Name = "Bob", Salary = 4000, Bonus = 1000 }
};

foreach (var person in staff)
{
    person.PrintPay();
}
// Output:
// Alice: 4000
// Bob: 5000
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are the potential pitfalls of using inheritance?

While inheritance promotes code reuse, overusing it can lead to tight coupling, fragile hierarchies, and rigid designs that become hard to change over time. When a derived class depends heavily on a base class\'s internal details, small updates at the top can break code across your entire project.

**Key Pitfalls of Inheritance**

- **Tight Coupling**: A derived class is permanently bound to its base class\'s implementation details. If you modify how a base class method works or change its internal state, derived classes can break unexpectedly.

- **The Fragile Base Class Problem**: Adding a new method or changing an existing method in a base class can silently alter the behavior of subclasses—even if those subclasses were never edited.

- **Single Inheritance Limitation**: C# allows a class to inherit from only one base class. If you use up that single inheritance slot for a minor helper feature, the class cannot inherit from another domain-specific base class later.

- **Rigid, Deep Hierarchies**: Deep trees (e.g., `Entity -> Person -> Employee -> SalariedEmployee -> Manager`) make code difficult to read and debug because behavior is scattered across multiple files. New requirements often do not fit neatly into the existing tree, forcing awkward workarounds.

- **Violating the Liskov Substitution Principle (LSP)**: Subclasses sometimes inherit methods that do not make sense for them. For example, if a base Bird class has a `Fly()` method, a `Penguin` subclass either inherits broken behavior or must throw a `NotSupportedException`.

- **Testing Complexity**: Unit testing a derived class in isolation is harder because you must also set up and satisfy all constructor parameters, dependencies, and state required by its base classes.

- **Overriding Virtual Methods in Constructors**: Calling a `virtual` method inside a base class constructor runs the subclass\'s overridden version before the subclass\'s own constructor and field initializers have executed, often causing `NullReferenceException` bugs.

**Mitigations:**

- Prefer **composition over inheritance** for behavior reuse.
- Follow **LSP** — a derived class must be fully substitutable for its base.
- Seal classes or methods when the hierarchy is intended to be closed.
- Keep hierarchies shallow (2-3 levels max).
- Program to interfaces, not concrete base classes.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you prevent a class from being inherited in C#?

Apply the `sealed` keyword to prevent a class from being inherited. A sealed class cannot be used as a base class — any attempt to inherit from it is a **compile error (CS0509)**.

**Example:**

```cs
// The 'sealed' keyword prevents any class from inheriting from DatabaseConnection
public sealed class DatabaseConnection
{
    public void Connect()
    {
        Console.WriteLine("Connected to database.");
    }
}

// Compile-time Error (CS0509): 'MyConnection' cannot derive from sealed type 'DatabaseConnection'
public class MyConnection : DatabaseConnection
{
}
```

**Usage:**

- **Security** — prevent subclasses from altering security-critical behavior.
- **Performance** — the JIT compiler can optimize sealed class method calls (de-virtualization).
- **Design intent** — signal that the type is complete and not designed for extension.
- **Immutability** — `record` types in C# seal `==` and `Equals` by design; adding `sealed` to a record prevents positional cloning surprises.

**Common examples of sealed classes in .NET:**

- `System.String` — `sealed` to protect immutability guarantees.
- `System.Int32`, `System.Boolean` — value types are implicitly sealed.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is explicit interface implementation in C# and when should it be used?

An **Explicit interface implementation** means a class implements an interface member in such a way that the member is accessible only through the interface reference, not directly through the class object. 

**When to use it:**

- Two interfaces declare the same method name with different intended semantics.
- You want to hide interface members from the class\'s public API.
- Implementing an interface purely as a contract without polluting IntelliSense.

**Example:**

```cs
interface IArea
{
    double Calculate();
}

interface IPerimeter
{
    double Calculate();
}

public class Rectangle : IArea, IPerimeter
{
    public double Width { get; set; }
    public double Height { get; set; }

    // Explicit interface implementations using normal method blocks
    double IArea.Calculate()
    {
        return Width * Height;
    }

    double IPerimeter.Calculate()
    {
        return 2 * (Width + Height);
    }
}

// Usage
var rect = new Rectangle { Width = 5, Height = 3 };

// Cast or assign to the specific interface to call Calculate()
IArea area = rect;
IPerimeter perimeter = rect;

Console.WriteLine(area.Calculate());      // Outputs: 15
Console.WriteLine(perimeter.Calculate()); // Outputs: 16

// rect.Calculate(); // Compile error: not accessible directly on Rectangle
```

**Explicit vs implicit implementation:**

| Aspect | Implicit | Explicit |
|--------|----------|----------|
| Access modifier | `public` | None (interface access only) |
| Accessible via class reference | Yes | No — requires cast |
| Visible in IntelliSense | Yes | Only when typed as interface |
| Use case | Normal implementation | Disambiguation, hiding |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are default interface members in C# 8 and how are they used?

**Default interface members** (C# 8+) allow interfaces to provide a **default implementation** for a method. Implementing classes can optionally override them. This enables interface versioning without breaking existing implementations.

**Example:**

```cs
public interface ILogger
{
    // Standard abstract method (must be implemented by classes)
    void Log(string message);

    // Default interface method (provides a fallback implementation)
    void LogError(string error)
    {
        Log("ERROR: " + error);
    }
}

public class ConsoleLogger : ILogger
{
    // Only required to implement Log()
    public void Log(string message)
    {
        Console.WriteLine(message);
    }
}

// Usage
ILogger logger = new ConsoleLogger();

logger.Log("System started.");       // Calls ConsoleLogger.Log
logger.LogError("Disk space low.");  // Calls default ILogger.LogError
```

**Key rules:**

- Default members are only accessible through the **interface reference**, not through the class directly (unless the class explicitly overrides them).
- A class is **not required** to override a default member.
- `static`, `private`, `protected`, and `virtual` modifiers are allowed in interfaces.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## # 6. COLLECTIONS AND GENERICS

<br>

## Q. What is the difference between an array and a collection in C#?

The primary difference is that arrays have a fixed size established upon creation, whereas collections are dynamically sized and can grow or shrink during runtime. While both store groups of elements, collections provide built-in methods and specialized data structures for advanced data manipulation

| Feature     | Array                  | Collection                    |
|-------------|------------------------|-------------------------------|
| Size        | **Fixed**. Size is declared at initialization and cannot change. | **Dynamic**. Automatically resizes as items are added or removed. |
| Type safety | **Strongly typed**. Can only hold elements of a single, specific data type (unless declared as `object[]`) | **Flexible**. Generic collections (`System.Collections.Generic`) are strongly typed, while non-generic collections (`ArrayList`) can hold mixed types. |
| Performance | **Faster**. Stored in contiguous memory with minimal overhead and no boxing/unboxing for value types. | **Slightly slower**. Dynamic resizing and complex data structures add memory and CPU overhead. |
| Built-in Methods|	**Basic**. Relies mostly on index access and static helper methods from the `System.Array` class.	|**Rich**. Includes ready-made methods like **.Add()**, **.Remove()**, **.Contains()**, and **.Clear()**. |
| Interface   | `IEnumerable`, `IList` | Richer API (LINQ, sort, search) |
| Null safety | Length is always known | `Count` property |

**Example:**

```cs
// Array — fixed size, fast direct access
string[] employees = new string[3];

employees[0] = "John";
employees[1] = "David";
employees[2] = "Marry";
```

```cs
// List<T> — dynamic size, full API
List<string> employees = new List<string>();

employees.Add("John");
employees.Add("David");
employees.Add("Mary");

employees.Add("Robert"); // can be added later
```

**When to use arrays:**

- Size is known upfront and fixed.
- Maximum performance for index access.
- Interop with native or unsafe code.

**When to use collections:**

- Adding elements
- Removing elements
- Searching 
- Key-value lookup
- Preventing duplicates
- FIFO/LIFO processing

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are the different types of collections available in C#?

In C#, collections are mainly organized into generic, non-generic, concurrent, and specialized collections. Generic collections (`System.Collections.Generic`) are the standard choice for most applications because they provide type safety and high performance.

**1. Generic Collections (`System.Collections.Generic`)**

These collections store elements of a single, specified type (`<T>`). They prevent runtime type errors and avoid boxing overhead.

- `List<T>`: A dynamic array that grows automatically as you add items. It offers fast access by index and is the most commonly used collection.
- `Dictionary<TKey, TValue>`: Stores data as key-value pairs for very fast lookups based on a unique key.
- `HashSet<T>`: Stores an unordered collection of strictly unique elements. It is ideal for high-speed membership checks and mathematical set operations like unions or intersections.
- `Queue<T>`: A First-In, First-Out (FIFO) collection. Items are added to the back and removed from the front, like a line at a store.
- `Stack<T>`: A Last-In, First-Out (LIFO) collection. Items are added and removed from the top, like a stack of plates.
- `LinkedList<T>`: A doubly linked list where each item points to the next and previous items. It allows fast insertions and deletions in the middle of the list without shifting memory.
- `SortedList<TKey, TValue>` and `SortedDictionary<TKey, TValue>`: Key-value collections that automatically keep their elements sorted by key.

**2. Concurrent Collections (`System.Collections.Concurrent`)**

These collections are thread-safe. They are built for multi-threaded applications where multiple threads read and write data at the same time without needing manual locks.

- `ConcurrentDictionary<TKey, TValue>`: A thread-safe version of `Dictionary<TKey, TValue>`.
- `ConcurrentQueue<T>`: A thread-safe FIFO queue.
- `ConcurrentStack<T>`: A thread-safe LIFO stack.
- `ConcurrentBag<T>`: An unordered, thread-safe collection optimized for scenarios where the same thread both adds and removes items.
- `BlockingCollection<T>`: A wrapper that provides bounding and blocking features, commonly used for producer-consumer patterns.

**3. Non-Generic Collections (`System.Collections`)**

These are legacy collections from older versions of .NET. They store everything as a generic object, which makes them slower and less safe than generic collections.

- `ArrayList`: The legacy, non-generic version of `List<T>`.
- `Hashtable`: The legacy, non-generic version of `Dictionary<TKey, TValue>`.
- `Queue` and `Stack`: Legacy versions of their generic counterparts.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are Concurrent Collection Classes?

Concurrent collection classes in C# are specialized, **thread-safe** data structures located in the `System.Collections.Concurrent` namespace. They are designed to let multiple threads safely add, read, update, and remove items at the same time without corrupting data or requiring you to write manual lock statements.

| Class | Description | Thread-safe operation |
|-------|-------------|----------------------|
| `ConcurrentDictionary<K,V>` | Thread-safe key-value store | `TryAdd`, `TryUpdate`, `GetOrAdd` |
| `ConcurrentQueue<T>` | Thread-safe FIFO | `Enqueue`, `TryDequeue` |
| `ConcurrentStack<T>` | Thread-safe LIFO | `Push`, `TryPop` |
| `ConcurrentBag<T>` | Unordered thread-safe collection | `Add`, `TryTake` |
| `BlockingCollection<T>` | Bounded producer-consumer | `Add`, `Take` (blocks when empty/full) |

**Example:**

```cs
// 1. ConcurrentDictionary: Safe multi-threaded key-value store
using System.Collections.Concurrent;

var cache = new ConcurrentDictionary<string, int>();

cache.TryAdd("user1", 100);
cache.AddOrUpdate("user1", 100, (key, oldVal) => oldVal + 50); // Safely updates to 150
```

```cs
// 2. ConcurrentQueue: Safe First-In, First-Out (FIFO) queue
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();
queue.Enqueue("Task 1");
if (queue.TryDequeue(out string? task))
{
    Console.WriteLine(task); // Outputs: Task 1
}
```

```cs
// 3. BlockingCollection: Producer-consumer pipeline
using System.Collections.Concurrent;

var buffer = new BlockingCollection<int>(boundedCapacity: 2);

var producer = Task.Run(() => 
{
    buffer.Add(1);
    buffer.Add(2);
    buffer.CompleteAdding(); // Signals that no more items will be added
});

var consumer = Task.Run(() => 
{
    foreach (var item in buffer.GetConsumingEnumerable())
    {
        Console.WriteLine($"Processed: {item}");
    }
});

await Task.WhenAll(producer, consumer);
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is `IEnumerable<>` in C#?

`IEnumerable<T>` is a generic interface in C# that represents a sequence of elements that can be enumerated using foreach. It is commonly used to expose collections in a read-oriented and loosely coupled manner and forms the basis for LINQ-to-Objects operation.

```cs
// IEnumerable<T> definition (simplified)
public interface IEnumerable<out T> : IEnumerable
{
    IEnumerator<T> GetEnumerator();
}
```

**Key characteristics:**

- **Forward-only, read-only** — no index access, no mutation.
- **Deferred execution** — LINQ queries on `IEnumerable<T>` are not evaluated until iterated.
- All .NET collections implement it (`List<T>`, `Array`, `Dictionary<K,V>`, etc.).
- `yield return` creates custom `IEnumerable<T>` iterators.

**Example:**

```cs
// Both a List<string> and a string[] can be treated as IEnumerable<string>
IEnumerable<string> fruits = new List<string> { "Apple", "Banana", "Cherry" };

// 1. Enables LINQ with deferred execution (nothing runs on this line)
var filteredFruits = fruits.Where(f => f.StartsWith("A"));

// 2. Enables foreach iteration (the query actually executes here)
foreach (string fruit in filteredFruits)
{
    Console.WriteLine(fruit); // Output: Apple
}
```

**When to use `IEnumerable<T>` as a parameter/return type:**

- Return it when you want to expose a lazy/streaming sequence.
- Accept it as a parameter when you only need to iterate (most flexible).
- Return `IReadOnlyList<T>` or `IReadOnlyCollection<T>` when callers need `Count` or index access.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between a BlockingCollection and a ConcurrentQueue or ConcurrentStack? In which scenarios would you choose to use the BlockingCollection, and why?

The core difference is that `ConcurrentQueue<T>` and `ConcurrentStack<T>` are lock-free, non-blocking data structures, whereas `BlockingCollection<T>` is a thread-safe wrapper that adds blocking and bounding capabilities on top of any collection implementing `IProducerConsumerCollection<T>`.

| Feature | `ConcurrentQueue<T>` / `ConcurrentStack<T>` | `BlockingCollection<T>` |
|---------|----------------------------------------------|------------------------|
| Blocking |  Non-blocking (`TryDequeue` returns false) | Blocks consumer until item available |
| Bounded capacity |  Unlimited | Optional upper bound |
| Completion signal |  No | `CompleteAdding()` signals end-of-stream |
| Ordering | Queue=FIFO, Stack=LIFO | Wraps any `IProducerConsumerCollection<T>` |
| Use case | Fire-and-forget, polling | Classic producer-consumer pipelines |

**1. `ConcurrentQueue` — non-blocking, just thread-safe:**

**Example:**

```cs
using System;
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();

// 1. Add items (Enqueue)
queue.Enqueue("First");
queue.Enqueue("Second");

// 2. Safely remove and read items (TryDequeue)
while (queue.TryDequeue(out string item))
{
    Console.WriteLine(item); 
}
// Output:
// First
// Second

// 3. Trying to read when empty immediately returns false
bool success = queue.TryDequeue(out string emptyItem); // success is false
```

**2. `BlockingCollection` — blocks consumer, supports bounded buffer and completion:**

**Example:**

```cs
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

var collection = new BlockingCollection<string>();

// 1. Producer: Add items from a background task
Task.Run(() =>
{
    collection.Add("First");
    collection.Add("Second");
    collection.CompleteAdding(); // Signals that no more items will be added
});

// 2. Consumer: Automatically waits for items and exits when CompleteAdding() is called
foreach (string item in collection.GetConsumingEnumerable())
{
    Console.WriteLine(item);
}
// Output:
// First
// Second

```

**Choose `BlockingCollection` when:**

- **Throttle producers** with a bounded capacity limit.
- **Pause consumers** automatically when the collection is empty.
- **Signal completion** cleanly using CompleteAdding().
- **Customize ordering** by wrapping a queue, stack, or bag.

**Modern C# Consideration**

- `ConcurrentQueue<T>`: I need a thread-safe FIFO collection and will manage coordination myself.
- `ConcurrentStack<T>`: I need a thread-safe LIFO behavior
- `BlockingCollection<T>`: I need a synchronous/thread-based procedure-consumer queue with blocking, bounded capacity and completion.
- `Channel<T>`: I am building a modern async/await producer-consumer pipeline.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Explain the difference between IQueryable, ICollection, IList & IDictionary interfaces?

In C#, `IQueryable`, `ICollection`, `IList`, and `IDictionary` all inherit from `IEnumerable`, but each adds specific capabilities for where queries execute and how data is accessed or modified in memory. 

**Quick Comparison**

| Interface | Namespace | Key purpose | Adds over parent |
|-----------|-----------|-------------|-----------------|
| `IEnumerable<T>` | `System.Collections.Generic` | Forward-only iteration | (base) |
| `ICollection<T>` | `System.Collections.Generic` | Count + Add/Remove | `Count`, `Add`, `Remove`, `Contains` |
| `IList<T>` | `System.Collections.Generic` | Index access | `this[index]`, `Insert`, `RemoveAt` |
| `IDictionary<K,V>` | `System.Collections.Generic` | Key-value mapping | `this[key]`, `Keys`, `Values`, `TryGetValue` |
| `IQueryable<T>` | `System.Linq` | Remote/deferred queries | `Expression`, `Provider` — translates to SQL/etc. |

**1. `IQueryable<T>` (Remote Querying)**

`IQueryable<T>` is designed for querying external data sources like databases (e.g., via Entity Framework). Instead of loading all records into your application\'s memory first, it builds an expression tree and translates your C# LINQ queries into native database queries (like SQL) so filtering happens on the server. 

- **When to use it**: When fetching filtered or paged data from a database to minimize network traffic. 

```cs
// Using Entity Framework Core
IQueryable<User> activeUsersQuery = dbContext.Users
    .Where(u => u.IsActive); // No SQL executed yet (Deferred Execution)

// SQL is generated and executed on the database server ONLY here:
List<User> activeUsers = activeUsersQuery.ToList(); 
```

**2.` ICollection<T>` (Basic Modification & Counting)**

ICollection<T> extends IEnumerable<T> by adding the ability to check the size of a collection (Count) and modify it (Add, Remove, Clear, Contains). However, it has no concept of item order or index positions. 

- **When to use it**: When you need to add, remove, or count items in memory, and order does not matter (commonly used for Entity Framework navigation properties). 

```cs
ICollection<string> fruits = new List<string> { "Apple", "Banana" };

fruits.Add("Cherry");       // Allowed
fruits.Remove("Apple");     // Allowed
int total = fruits.Count;   // Allowed (Returns 2)

// string item = fruits[0]; // COMPILER ERROR: No indexing support
```

**3. `IList<T>` (Ordered & Index-Based Access)**

`IList<T>` extends `ICollection<T>` and introduces index-based operations. It allows you to read, insert, or remove items at a specific zero-based position. 

- **When to use it**: When the sequence of elements matters and you need direct access by index. 

```cs
IList<string> cities = new List<string> { "Bengaluru", "Mumbai", "Delhi" };

cities.Insert(1, "Chennai"); // Inserts at index 1
string secondCity = cities[1]; // Access by index -> "Chennai"
cities.RemoveAt(0);            // Removes "Bengaluru"
```

**4. `IDictionary<TKey, TValue>` (Key-Value Lookups)**

`IDictionary<TKey, TValue>` represents a collection of unique keys mapped to values. Rather than looking up items by a numeric position, you retrieve values instantaneously using their unique key.

- **When to use it**: When you need fast lookups, caching, or mapping between unique identifiers and objects. 

```cs
IDictionary<int, string> employeeRoles = new Dictionary<int, string>();

employeeRoles.Add(101, "Developer");
employeeRoles.Add(102, "Designer");

// Fast lookup by key
if (employeeRoles.ContainsKey(101))
{
    string role = employeeRoles[101]; // Returns "Developer"
}
```

**When to Use Which**

- Use `IQueryable<T>` when building database queries so filtering and paging happen on the database server before data is transferred.
- Use `ICollection<T>` in method parameters or entity navigation properties when you only need to add, remove, or count items.
- Use `IList<T>` when the order of elements matters or you need to access items by index.
- Use `IDictionary<TKey, TValue>` when you need fast lookups using a unique identifier (like an ID or code) rather than iterating through a list.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is difference between Hashtable and Dictionary?

Hashtable is an older, non-generic key-value collection that stores keys and values as objects, whereas Dictionary is generic and provides compile-time type-safety. Dictionary usually avoids casting and boxing/unboxing, so it is preferred in modern C# applications.

| Feature | `Hashtable` | `Dictionary<K,V>` |
|---------|------------|-------------------|
| Namespace | `System.Collections` | `System.Collections.Generic` |
| Type safety |  Non-generic (`object`) |  Generic (strongly typed) |
| Performance | Slower (boxing for value types) | Faster (no boxing) |
| Null key |  Not allowed (`ArgumentNullException`) |  Not allowed (`ArgumentNullException`) |
| Null value | Allowed | Allowed (for reference/nullable types only) |
| Thread safety | Thread-safe for multiple readers | Not thread-safe (use `ConcurrentDictionary`) |
| Ordering | Not guaranteed | Not guaranteed (insertion order in .NET 5+) |
| Introduced | .NET 1.0 | .NET 2.0 (generics era) |

**Example: Hashtable**

```cs
using System.Collections;

Hashtable employees = new Hashtable();

employees.Add(101, "Pradeep");
employees.Add(102, "John");

string name = (string)employees[101]; // Casting required

Console.WriteLine(name);
```

Since values are stored as object, Hastable allows mixed types.

```cs
Hashtable data = new Hashtable();

data.Add(1, "Pradeep");
data.Add("Age", 25);
data.Add(3.14, true);
```

**Example: Dictionary**

```cs
using System.Collections.Generic;

Dictionary<int, string> employees = new Dictionary<int, string>();

employees.Add(101, "Pradeep");
employees.Add(102, "John");

string name = employees[101]; // No casting
Console.WriteLine(name);
```

**Note:** Always use `Dictionary<K,V>` in new code. Use `Hashtable` only when maintaining legacy code.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is difference between SortedList and SortedDictionary in C#?

Both `SortedList<TKey, TValue>` and `SortedDictionary<TKey, TValue>` store key-value pairs sorted automatically by their keys, but `SortedList` is backed by a continuous array (optimizing for lower memory usage and fast index-based access), while `SortedDictionary` is backed by a binary search tree (optimizing for fast insertions and deletions).

| Feature | `SortedList<K,V>` | `SortedDictionary<K,V>` |
|---------|-------------------|------------------------|
| Internal structure | Two dynamic arrays (one for keys, one for values). | Red-black tree (self-balancing binary search tree). |
| Memory | **Lower**. Contiguous arrays use minimal extra memory per element. | **Higher**. Each entry requires a tree node object with parent/child references. |
| Lookup by index | … `Keys[i]`, `Values[i]` |  Not supported |
| Insert / Remove | O(n) — shifts array | O(log n) — BST rebalance |
| Lookup by key | O(log n) binary search | O(log n) BST traversal |
| Best for | Read-heavy, sorted enumeration | Frequent insert/delete |

**Example: SortedList**

```cs
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        var list = new SortedList<int, string>();

        list.Add(30, "Charlie");
        list.Add(10, "Alice");
        list.Add(20, "Bob");

        foreach (var item in list)
        {
            Console.WriteLine($"{item.Key} - {item.Value}");
        }
    }
}

/** 
Output:
10 - Alice
20 - Bob
30 - Charlie
*/
```

**Example: SortedDictionary**

```cs
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        var dictionary = new SortedDictionary<int, string>();

        dictionary.Add(30, "Charlie");
        dictionary.Add(10, "Alice");
        dictionary.Add(20, "Bob");

        foreach (var item in dictionary)
        {
            Console.WriteLine($"{item.Key} - {item.Value}");
        }
    }
}

/** 
Output:
10 - Alice
20 - Bob
30 - Charlie
*/
```

**Note:**

- Many reads, few insertions, need index access - `SortedList<K,V>`
- Frequent insertions/deletions - `SortedDictionary<K,V>`

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between Array and ArrayList?

An **Array** is a fixed-size, strongly-typed collection, while an **ArrayList** is a dynamically-sized, non-generic collection that can hold elements of any data type.

| Feature     | `Array`        | `ArrayList` |
|-------------|----------------|-------------|
| Type safety | Strongly typed |  Stores `object` — no type safety |
| Size        | Fixed          | Dynamic |
| Performance | Fast — no boxing for value types | Slower — boxing/unboxing for value types |
| Namespace   | `System` | `System.Collections` |
| Generics    | N/A | Non-generic — superseded by `List<T>` |

**1. Array**

An array has a fixed size and normally contains elements of the same type.

```cs
// Array — fixed size, typed
int[] numbers = new int[3];

numbers[0] = 10;
numbers[1] = 20;
numbers[2] = 30;

// Can\'t add fourth item
numbers[3] = 40; //  IndexOutOfRangeException

Console.WriteLine(numbers.Length); // 3
```

**2. ArrayList**

ArrayList can grow and shrink dynamically

```cs
using System.Collections;

// ArrayList — dynamic, but loses type safety
ArrayList items = new ArrayList();

items.Add(10);
items.Add(20);
items.Add(30);

// Modern alternative — List<T>
var list = new List<int> { 1, 2, 3 };
list.Add(4);
Console.WriteLine(list.Count); // 4
```

**Note:** Since `ArrayList` lacks type safety and can cause boxing/unboxing, `List<T>` is generally preferred in modern C#.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What class is underneath the Sorted List class?

`SortedList<K,V>` is backed internally by **two parallel arrays**: one for keys and one for values. It is not backed by a separate public class — it manages the arrays directly.

The internal implementation uses:

- `TKey[] keys` — sorted array of keys (binary search for lookups).
- `TValue[] values` — parallel array of corresponding values.

**Example:**

```cs
var list = new SortedList<int, string>();

list.Add(30, "C");
list.Add(10, "A");
list.Add(20, "B");
```
Internal Structure
```
Keys:   [10, 20, 30]
Values: ["A", "B", "C"]
          |    |    |
        matching indexes
```

**How does it work**

- **Searching**: Uses binary search on the sorted keys, approximately **O(log n)**.
- **Insertion/deletion**: May require shifting array elements, so **O(n)**.
- **Index-based access**: Efficient, **O(1)**.
- **Memory**: Generally more memory-efficient than `SortedDictionary<TKey, TValue>`.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are the differences between IEnumerable and IQueryable?

`IEnumerable<T>` is mainly used for querying in-memory collections, whereas `IQuerable<T>` is designed for query providers such as Entity Framework Core, where LINQ expressions can be translated into SQL and executed at the database level. 


| Feature | `IEnumerable<T>` | `IQueryable<T>` |
|---------|-----------------|----------------|
| Execution location | **In-memory** (C# code) | **Remote** (SQL, OData, etc.) |
| Query translation | No — LINQ methods run as C# delegates | Yes — expression trees translated to SQL |
| Data retrieval | Pulls all data from source first | Sends only necessary query to the data source |
| Provider | None (local iteration) | Requires a `QueryProvider` (e.g., EF Core) |
| Filtering | After fetching (expensive for large data) | At the source (efficient — WHERE in SQL) |
| Inherits from | `IEnumerable` | `IEnumerable<T>` + `IQueryable` |
| Use case | In-memory collections (List, Array) | ORM queries (EF Core, LINQ to SQL) |

**Example:**

```cs
// 1. IQueryable: Filtering happens ON THE DATABASE
IQueryable<User> queryableUsers = dbContext.Users
    .Where(u => u.IsActive)
    .Take(5);

// Execution triggers here (when iterating or calling .ToList())
List<User> result1 = queryableUsers.ToList(); 
// Generated SQL: SELECT TOP 5 * FROM Users WHERE IsActive = 1
// Data transferred over network: 5 rows
```
```cs
// 2. IEnumerable: Filtering happens IN APPLICATION MEMORY
IEnumerable<User> enumerableUsers = dbContext.Users
    .AsEnumerable() // Forces data to load into memory first
    .Where(u => u.IsActive)
    .Take(5);

// Execution triggers here
List<User> result2 = enumerableUsers.ToList();
// Generated SQL: SELECT * FROM Users
// Data transferred over network: All 10,000 rows (9,995 are discarded in C#)
```

**Note:** Use `IQueryable<T>` when the data lives in a remote store (database). Use `IEnumerable<T>` for in-memory data. Never filter a large database table with `IEnumerable` — it loads every row into memory before filtering.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How to sort the generic SortedList in the descending order?

`SortedList<K,V>` always keeps keys in **ascending order** by default. To sort in descending order, pass a custom `IComparer<K>` that reverses the comparison.

**Example:**

```cs
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        // Pass a descending comparer to the constructor
        var descendingList = new SortedList<int, string>(
            Comparer<int>.Create((x, y) => y.CompareTo(x))
        );

        descendingList.Add(1, "One");
        descendingList.Add(3, "Three");
        descendingList.Add(2, "Two");

        foreach (var kvp in descendingList)
        {
            Console.WriteLine($"{kvp.Key}: {kvp.Value}");
        }
        // Output:
        // 3: Three
        // 2: Two
        // 1: One
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is a `HashSet` and when would you use it?

In C#, a `HashSet<T>` is an **unordered collection** that stores only unique elements and provides fast, constant-time (**O(1)**) lookups, additions, and removals. You should use a `HashSet<T>` whenever you need to prevent duplicate values, rapidly check if an item exists in a large dataset, or perform mathematical set operations like unions and intersections. 

**How `HashSet<T>` Works**

Under the hood, a `HashSet<T>` uses a hash table. When you add an element, C# computes its hash code via `GetHashCode()` and places it into a corresponding "bucket". 
- **Automatic deduplication**: If you call `.Add()` with an item that is already in the set, it simply ignores the addition and returns false without throwing an error. 
- **No indexing or order**: Because items are placed based on hash codes rather than sequence, you cannot access elements by index (e.g., `mySet[0]` is invalid), and the order of items is not guaranteed. 

**When to Use a `HashSet<T>`**

- **Fast membership checks**: If you frequently call `.Contains()` on a large collection (such as checking if a user ID is banned or if a word exists in a dictionary), `HashSet<T>` finds the answer almost instantaneously regardless of collection size. 
- **Removing duplicates**: Passing a `List<T>` or array into a `HashSet<T>` constructor (`new HashSet<string>(myList)`) is one of the fastest ways to strip out duplicate values. 
- **Mathematical set operations**: `HashSet<T>` includes built-in, in-place methods to compare and combine collections:
	- `UnionWith()` combines unique items from two sets.
	- `IntersectWith()` keeps only items present in both sets.
	- `ExceptWith()` removes items that exist in another collection.
	- `IsSubsetOf()` / `Overlaps()` checks relationships between two datasets. 

**Example:**

```cs
using System;
using System.Collections.Generic;

// Basic usage
var fruits = new HashSet<string> { "apple", "banana", "cherry" };

fruits.Add("apple");    // false (already exists, ignored)
fruits.Add("date");     // true

// Fast O(1) lookup
Console.WriteLine(fruits.Contains("banana")); // True  — O(1)
Console.WriteLine(fruits.Count);              // 4
```
```cs
// Set operations
var a = new HashSet<int> { 1, 2, 3, 4, 5 };
var b = new HashSet<int> { 3, 4, 5, 6, 7 };

Console.WriteLine(string.Join(",", a.Union(b)));     // 1,2,3,4,5,6,7
Console.WriteLine(string.Join(",", a.Intersect(b))); // 3,4,5
Console.WriteLine(string.Join(",", a.Except(b)));    // 1,2

// Remove duplicates from a list — common pattern
var withDuplicates = new List<int> { 1, 2, 2, 3, 3, 3, 4 };
var unique = new HashSet<int>(withDuplicates);
Console.WriteLine(string.Join(",", unique)); // 1,2,3,4
```

**Important Caveats**

- **Custom Objects**: If you store custom classes or structs in a `HashSet<T>`, you must properly override `Equals()` and `GetHashCode()` (or pass an `IEqualityComparer<T>` to the constructor) so the set knows how to identify duplicates.
- **Thread Safety**: `HashSet<T>` is not thread-safe. For multi-threaded scenarios, use `ConcurrentDictionary<TKey, byte>` or implement manual locking. 

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How is LinkedList used in C#?

In C#, `LinkedList<T>` is a **generic doubly linked list** from `System.Collections.Generic` where each node (`LinkedListNode<T>`) holds a value and references to the previous and next nodes. It excels at **O(1) insertion and removal** at any position when you already have a reference to the node.

It is useful when you need to insert or remove items frequently, especially when you already have a reference to the node.

**1. Basic Example**

```cs
using System;
using System.Collections.Generic;

class Program
{
    static void Main() 
    {
        LinkedList<string> fruits = new LinkedList<string>();

        fruits.AddLast("Apple");
        fruits.AddLast("Banana");
        fruits.AddLast("Mango");

        foreach(string fruit in fruits)
        {
            Console.WriteLine(fruit);
        }
    }
}

/**
Output:
    Apple
    Banana
    Mango
*/
```

**2. Common LinkedList Operations**

```cs
LinkedList<int> numbers = new LinkedList<int>();

// Add to end / beginning
numbers.AddFirst(10); // 10
numbers.AddLast(30); // 10, 30

LinkedListNode<int> node = numbers.Find(30);

numbers.AddBefore(node, 20); // 10, 20, 30
numbers.AddAfter(node, 40); // 10, 20, 30, 40

// Remove by value or node
numbers.Remove(20); // 10, 30, 40
numbers.RemoveFirst(); // 30, 40
numbers.RemoveLast(); // 30
```

**`LinkedList<T>` Common Operations**

| Operation | Method(s) | Time Complexity |
| :--- | :--- | :--- |
| **Add to ends** | `AddFirst(value)`, `AddLast(value)` | `O(1)` |
| **Insert near node** | `AddBefore(node, value)`, `AddAfter(node, value)` | `O(1)` |
| **Remove from ends** | `RemoveFirst()`, `RemoveLast()` | `O(1)` |
| **Remove specific item** | `Remove(value)` or `Remove(node)` | `O(n)` by value / `O(1)` by node |
| **Search** | `Find(value)`, `FindLast(value)`, `Contains(value)` | `O(n)` |
| **Clear all** | `Clear()` | `O(n)` |


**When to use `LinkedList<T>`:**
- Frequent **insertions/removals in the middle** of a sequence (**O(1)** if node ref known).
- Implementing **LRU cache** (move-to-front pattern).
- **Undo/redo** lists, browser history navigation.

**When NOT to use:**
- Random index access is needed (O(n) vs O(1) for arrays).
- Cache performance matters (non-contiguous memory, poor locality).

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is difference between Stack and Heap?

The stack is primarily used for mathod execution and local data, while the managed heap stores dynamically allocation objects. Stack memory is reclaimed automatically as method calls retun, whereas heap objects are managed by the .NET Garbage Collector.

| Aspect | Stack | Heap |
|--------|-------|------|
| Contents | Value types, method call frames, local variable references | Reference type objects, boxed values |
| Allocation | Automatic — push on call, pop on return | Managed by garbage collector |
| Access speed | Very fast (contiguous, CPU-cached) | Slower (random access, GC overhead) |
| Size | Limited (~1 MB per thread) | Large (limited by available RAM) |
| Lifetime | Limited to the scope/method | Until GC collects it |
| Thread | Each thread has its own stack | Shared across all threads |
| Fragmentation | None (LIFO) | Can fragment over time |

**Example:**

```cs
class Employee
{
    public int Id;
    public string Name;
}
void CreateEmployee()
{
    int agee = 30;

    Employee emp = new Employee();
    emp.Id = 101;
    emp.Name = "Pradeep";
}
```

**Visual:**

```
STACK (per thread)            HEAP (shared)
—————————————————           ————————————————————————
 age = 28                      Employee Object        
 emp  ---------------------->  Id  = 101  
                               Name = "Pradeep"                     
—————————————————           ————————————————————————
```

**age** is a local **int. emp** is a reference variable, while the Employe instance crated with new lives on the managed heap.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Are string allocated on stack or heap?

**Strings are reference types — their content is allocated on the heap.** The variable holding the reference lives on the stack (or inline in an object), but the actual string data is on the heap.

However, `string` has special behavior:

- **String interning** — the CLR interns string literals; identical literals share the same heap object.
- **Immutability** — strings are immutable; every "modification" creates a new heap object.

**Example:**

```cs
// 1. Interning: Identical literals share the same heap memory
string s1 = "hello";
string s2 = "hello";
Console.WriteLine(ReferenceEquals(s1, s2)); // True

// 2. Runtime strings: Created dynamically, so they get a new heap address
string s3 = new string('h', 5); 
Console.WriteLine(ReferenceEquals(s1, s3)); // False

// 3. Immutability: Modifying a string always creates a new object
string text = "Hello";
text += " World"; // Allocates a brand-new string on the heap

// 4. Optimization: Use StringBuilder for loops to avoid repeated heap allocations
var sb = new System.Text.StringBuilder();
for (int i = 0; i < 100; i++)
    sb.Append(i);
string result = sb.ToString(); // Only one final string allocated
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How many stack and heaps are created for an application?

**1. Stack:** One stack per **thread**. Each thread gets its own private stack (default ~1 MB, configurable).

**2. Heap:** One **managed heap** per **process** (AppDomain), shared across all threads.

.NET\'s managed heap is internally divided into:

- **Small Object Heap (SOH)**: Divided into Generations 0, 1, and 2 for normal objects.
- **Large Object Heap (LOH)**:  For objects 85,000 bytes or larger (such as huge strings or arrays) to avoid expensive memory copying.
- **Pinned Object Heap (POH)**: For objects pinned in memory so the GC cannot move them during unmanaged interop.

**Example:**

```cs
// 1. Stacks are private: Each thread gets its own local variable 'x'
Task t1 = Task.Run(() => { int x = 10; Console.WriteLine($"T1 stack: {x}"); });
Task t2 = Task.Run(() => { int x = 20; Console.WriteLine($"T2 stack: {x}"); });

await Task.WhenAll(t1, t2);
```
```cs
// 2. Heap is shared: Both threads modify the exact same List on the heap
var sharedList = new List<int>(); // Allocated once on the shared heap

Task t3 = Task.Run(() => sharedList.Add(1));
Task t4 = Task.Run(() => sharedList.Add(2));

await Task.WhenAll(t3, t4);

Console.WriteLine($"Shared heap count: {sharedList.Count}"); // Output: 2
// Note: List<T> isn\'t thread-safe; use lock or ConcurrentBag in real apps
```

**Note**:

In C#, each thread has its onw stack. Heap memory is managed by the .NET Garbage Collector and shared by threads. Internally, the GC can manage multiple heap segments or heaps depending on the GC mode, so there isn\'t a fixed rule of excatly one heap per application.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How are stack and heap memory deallocated?

**1. Stack Deallocation: automatically removed when the method returns**

When a method is called, a **stack frame** is created for that method. When the method finishes, its stack frame is popped from the stack.

```cs
void Calculate()
{
    int a = 10;
    int b = 20;
    int result = a + b;
} // stack frame (a, b, result) is popped immediately here
```

**2. Heap Deallocation: handled by the Garbage Collector (GC)**

Objects on the heap are not freed immediately. The GC traces live references and collects unreachable objects in generations (Gen 0, 1, 2).

```cs
void CreateEmployee()
{
    Employee emp = new Employee(); // allocated on heap, 'emp' reference on stack
    emp.Name = "Pradeep";          // use emp...
} // 'emp' reference is popped from stack — Employee object is now GC-eligible
// GC may collect it at any later point

// Force collection (for demonstration only — avoid in production)
GC.Collect();
GC.WaitForPendingFinalizers();
```

**`IDisposable` / `using`: release unmanaged resources deterministically:**

```cs
void WriteFile()
{
    using var stream = new FileStream("file.txt", FileMode.OpenOrCreate);
    // use stream...
} // stream.Dispose() runs automatically here (file handle released deterministically)
```

| Memory | Released by | When |
|--------|------------|------|
| Stack | CPU (stack pointer) | When method returns |
| Heap (managed) | GC | Non-deterministically (Gen 0/1/2 collections) |
| Heap (unmanaged) | `Dispose()` / finalizer | `using` block or GC finalizer queue |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Who clears the heap memory?

The **.NET Garbage Collector (GC)** automatically manages heap memory. When an object is no longer reachable, it becomes eligible for garbage collection, and the GC eventually reclaims that memory.

1. **Traces** all live object references starting from GC roots (static fields, local variables, CPU registers, GC handles).
2. **Marks** reachable objects as alive.
3. **Collects** (sweeps) objects not marked — their memory is reclaimed.
4. **Compacts** the heap to remove fragmentation (for Gen 0/1/2; LOH is not compacted by default).

**Example:**

```cs
// 1. GC Cleanup (Non-deterministic via Finalizer)
public class Resource
{
    ~Resource() => Console.WriteLine("GC collected object"); // Runs when GC clears heap
}

void DemoGC()
{
    var r = new Resource();
} // 'r' goes out of scope and becomes unreachable

DemoGC();
GC.Collect();                  // Force GC for demo
GC.WaitForPendingFinalizers(); // Output: GC collected object
```
```cs
// 2. Deterministic Cleanup (IDisposable + using)
public class FileHolder : IDisposable
{
    public void Dispose()
    {
        Console.WriteLine("Unmanaged resource freed immediately");
        GC.SuppressFinalize(this); // Skip finalizer since cleanup is already done
    }

    ~FileHolder() => Dispose(); // Backup safety net if 'using' wasn\'t used
}

using var file = new FileHolder(); // Dispose() runs automatically at scope exit
```

**GC Generations:**

- **Gen 0** — short-lived objects (most common). Collected frequently.
- **Gen 1** — survived Gen 0. Buffer between Gen 0 and Gen 2.
- **Gen 2** — long-lived objects. Collected infrequently (full GC).
- **LOH** — large objects (≥ 85 KB). Collected with Gen 2.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Where is structure allocated Stack or Heap?

A struct is a value type, but it is not always stored on the stack. A local struct may be stored on the stack, while a struct that is part of a class or array is stored inline as part of that heap object. Boxing a struct also creates an object on the managed heap.

| Where struct is used | Allocation location |
|---------------------|---------------------|
| Local variable in a method | **Stack** |
| Field of a class (reference type) | **Heap** (inside the class object) |
| Field of another struct | Same location as the containing struct |
| Boxed (cast to `object` or interface) | **Heap** |
| Array element (`int[]`, `Point[]`) | **Heap** (arrays are reference types) |

**1. Local struct variable**

```cs
struct Point
{
    public int X;
    public int Y;
}

void Test()
{
    Point p = new Point();
    p.X = 10;
    p.Y = 20;
}
```
Conceptually, **p** can typically be stored as part of the method\'s execution data, often in the **stack**.

**2. Struct inside a class**

```cs
class Employee
{
    public Point Location;
}

Employee emp = new Employee();
```
Here, **Employee** is a reference-type object on the managed heap, and the **Point** struct is stored **inside that object**.

**3. Struct inside an array**

```cs
Point[] points = new Point[100];
```

Arrays are refrence types. The array is on the managed heap, and the **Point** values are stored **inline within the array**.

**4. Boxing a struct**

A struct can also be **boxed**, which creates an object on the managed heap

```cs
int number = 100;

object obj = number; // Boxing
```
**number** is an **int**, which is itself a struct (**System.Int32**). Boxing creates a heap object containing a copy of its value.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Is there a way we can see this Heap memory?

Yes, you can inspect the managed heap directly using Visual Studio\'s built-in diagnostic tools, command-line utilities, or by checking memory addresses in C# code.

**1. Via code — `GC` APIs:**

```cs
// 1. Track heap growth
long before = GC.GetTotalMemory(false);

var data = new byte[100_000]; // Allocate ~100 KB on the heap

long after = GC.GetTotalMemory(false);
Console.WriteLine($"Heap grew by: {(after - before) / 1024} KB");

// 2. Check overall heap stats (.NET 5+)
var info = GC.GetGCMemoryInfo();
Console.WriteLine($"Total Heap Size: {info.HeapSizeBytes / 1024 / 1024} MB");

// 3. Track an object\'s GC generation
var obj = new object();
Console.WriteLine($"Before GC: Gen {GC.GetGeneration(obj)}"); // Gen 0

GC.Collect(); // Force garbage collection
Console.WriteLine($"After GC:  Gen {GC.GetGeneration(obj)}"); // Gen 1
```

**2. External tools:**

- **dotMemory** (JetBrains) — heap snapshots, object retention paths.
- **Visual Studio Diagnostic Tools** — heap allocation timeline, snapshot comparison.
- **PerfView** — GC events, allocation stacks.
- **dotnet-dump** — capture and analyze memory dumps (`dotnet-dump collect`, `dotnet-dump analyze`).
- **dotnet-gcdump** — GC heap dump in `.gcdump` format.

```powershell
# Capture a GC heap dump from command line
dotnet-gcdump collect -p <pid>
# Open in Visual Studio or dotnet-gcdump report for analysis
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Where are stack and heap stored?

Both the stack and the managed heap are stored in your application\'s RAM (virtual memory), specifically inside the private memory space allocated to your process by the operating system. They are not separate physical hardware chips—they are simply different regions of the same RAM that the .NET Common Language Runtime (CLR) organizes and manages in different ways.

- **Stack (Per-Thread)** — each thread\'s stack is allocated as a contiguous block of virtual memory by the OS when the thread is created. The CPU\'s stack pointer register (`RSP` on x64) tracks the current top.

- **Managed Heap (Shared)** — the .NET runtime requests virtual memory pages from the OS via VirtualAlloc (Windows) or mmap (Linux/macOS). The GC manages segments within this virtual memory.

**Example: Viewing Process Memory in C#**

```cs
using System.Diagnostics;

// 1. Check total RAM used by this application
using var proc = Process.GetCurrentProcess();
Console.WriteLine($"App RAM Usage (Working Set): {proc.WorkingSet64 / 1024 / 1024} MB");

// 2. Check memory managed specifically by the .NET GC
var info = GC.GetGCMemoryInfo();
Console.WriteLine($"Managed Heap Size: {info.HeapSizeBytes / 1024 / 1024} MB");
```

**Memory Layout Overview:**

```
Process Memory (RAM)
├── Thread 1 Stack (~1 MB)
├── Thread 2 Stack (~1 MB)
├── Managed Heap (GC-managed)
│   ├── Gen 0 / Gen 1 / Gen 2
│   └── Large Object Heap (LOH)
└── Native Memory (Runtime, DLLs, unmanaged code)
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How is the stack memory address arranged?

Each .NET thread has its own stack in virtual memory. On common platforms, the stack grows from higher addresses toward lower addresses. Method calls create stack frames, and when methods return those frames are released. The exact layout is controlled by the JIT complier, runtime, CPU architecture, and operating system, so C# programs should not rely on specific stack addresses.

**Conceptual Example**

```
High addresses
  —————————————————————————  Stack base (thread start)
   Main() frame            
     [return address]      
     [saved registers]     
     args = ...             RSP points here when in Main()
  —————————————————————————
   Method1() frame           RSP decremented when Method1() called
     [return address]      
     local int a = 10      
     local double b = 3.14 
  —————————————————————————
   Method2() frame           RSP decremented again
     [return address]      
     local int x = 5         RSP points here (top of stack)
  —————————————————————————
Low addresses (stack grows downward “)
```

```cs
// You can observe stack behavior via StackTrace
void InnerMethod()
{
    var trace = new System.Diagnostics.StackTrace(fNeedFileInfo: true);
    Console.WriteLine(trace);
    // Output shows call stack: InnerMethod ’ OuterMethod ’ Main
}

void OuterMethod() => InnerMethod();
OuterMethod();
```

**Notes:**

- Stack memory is **contiguous** — excellent CPU cache behavior.
- **Stack overflow** occurs when too many frames are pushed (e.g., infinite recursion) and RSP goes past the stack\'s reserved limit.
- Each thread\'s stack is independent — different threads have stacks at different address ranges.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you iterate over a collection in C#?

In C#, the most common and idiomatic way to iterate over a collection is using a `foreach` loop, though you can also use `for` loops, LINQ, or `Span<T>` depending on whether you need index access or maximum performance.

**1. `foreach` Loop**

Use `foreach` whenever you simply want to read every item in any collection (`List<T>`, arrays, `Dictionary<K,V>`, `HashSet<T>`, or `IEnumerable<T>`). It is clean, readable, and prevents off-by-one index errors.

```csharp
var fruits = new List<string> { "Apple", "Banana", "Cherry" };

foreach (var fruit in fruits)
{
    Console.WriteLine(fruit);
}
```

> **Note:** You cannot add or remove items from the collection inside a `foreach` loop, or C# will throw an `InvalidOperationException`.

**2. `for` Loop**

Use a standard `for` loop on indexable collections (like arrays or `List<T>`) when you need the element\'s position, want to iterate backward, or need to modify elements in place.

```csharp
for (int i = 0; i < fruits.Count; i++)
{
    Console.WriteLine($"{i}: {fruits[i]}");
}
```

**3. `List<T>.ForEach()` or LINQ (Concise / Functional Style)**

If you are already working with a `List<T>`, it has a built-in `.ForEach()` method. For filtering or transforming items while iterating, use LINQ (`System.Linq`).

```csharp
// Built-in List<T>.ForEach
fruits.ForEach(fruit => Console.WriteLine(fruit));

// LINQ (filter + iterate)
foreach (var fruit in fruits.Where(f => f.StartsWith("A")))
{
    Console.WriteLine(fruit);
}
```

**4. `CollectionsMarshal.AsSpan` (High-Performance / Zero-Allocation)**

If you are iterating over a large `List<T>` in a performance-critical path, you can convert it to a `Span<T>` to avoid enumerator overhead and bounds checking.

```csharp
using System.Runtime.InteropServices;

foreach (ref var fruit in CollectionsMarshal.AsSpan(fruits))
{
    Console.WriteLine(fruit);
}
```

**Quick Comparison**

| Approach | Best Used When... | Works On |
| :--- | :--- | :--- |
| **`foreach`** | Reading items sequentially (default choice) | Any `IEnumerable<T>` |
| **`for`** | You need the index (`i`), reverse order, or in-place updates | Arrays, `List<T>`, `Span<T>` |
| **`List.ForEach`** | Running a quick one-liner action on a list | `List<T>` only |
| **`Span<T>`** | Maximum speed in tight loops | Arrays, `List<T>` (via `CollectionsMarshal`) |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you sort a collection in C#?

In C#, collection can be sorted using methods such as List<T>.Sort() or LINQ methods such as OrderBy(), OrderByDescending(), ThenBy(), and ThenByDecending().Sort() modifies the original List<T>, while LINQ ordering returns a new ordered sequence without modifying the original collection.

**1. LINQ `OrderBy` & `Order`**

Use LINQ (`System.Linq`) when you want to keep your original collection untouched or when sorting any `IEnumerable<T>` (such as a `HashSet<T>`, `Dictionary`, or query result).

```csharp
var numbers = new List<int> { 5, 1, 4, 2, 3 };

// Ascending (.NET 7+ shorthand)
var ascending = numbers.Order().ToList(); // [1, 2, 3, 4, 5]

// Descending (.NET 7+ shorthand)
var descending = numbers.OrderDescending().ToList(); // [5, 4, 3, 2, 1]

// Sorting custom objects by multiple properties
var sortedPeople = people
    .OrderBy(p => p.LastName)
    .ThenByDescending(p => p.Age)
    .ToList();
```

> **Note:** If you are on .NET 6 or older, use `numbers.OrderBy(x => x)` instead of `numbers.Order()`.

**2. In-Place `.Sort()`**

Use `.Sort()` on a `List<T>` or `Array.Sort()` on an array when you want maximum performance and don\'t need to preserve the original order.

```csharp
var fruits = new List<string> { "Banana", "Apple", "Cherry" };

// 1. Default alphabetical sort (modifies 'fruits' directly)
fruits.Sort(); // ["Apple", "Banana", "Cherry"]

// 2. Custom comparison (e.g., sort by string length)
fruits.Sort((a, b) => a.Length.CompareTo(b.Length));
```

For arrays, use the static `Array.Sort(myArray)` method in the exact same way.

**3. Custom Default Sorting (`IComparable<T>`)**

If you have a custom class or struct that you frequently sort, implement `IComparable<T>` so `.Sort()` and `.Order()` know how to compare two instances automatically.

```csharp
public class Product : IComparable<Product>
{
    public string Name { get; set; }
    public decimal Price { get; set; }

    public int CompareTo(Product? other)
    {
        if (other is null) return 1;
        return Price.CompareTo(other.Price); // Default sort by Price
    }
}

// Now works automatically:
products.Sort();
```

## Quick Comparison

| Method | Modifies Original? | Memory Allocation | Works On |
| :--- | :--- | :--- | :--- |
| **`Order()` / `OrderBy()`** | No (returns new sequence) | Allocates new buffers | Any `IEnumerable<T>` |
| **`List<T>.Sort()`** | **Yes** (in-place) | Zero extra allocation | `List<T>` only |
| **`Array.Sort()`** | **Yes** (in-place) | Zero extra allocation | Arrays (`T[]`) & `Span<T>` |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you remove duplicates from a collection in C#?

In C#, the easiest and cleanest way to remove duplicates is using **LINQ\'s `.Distinct()` or `.DistinctBy()`**, while **`HashSet<T>`** is the best choice when you need maximum speed or want to prevent duplicates from ever being added.

**1. LINQ `.Distinct()` (Easiest & Preserves Order)**

Use `.Distinct()` (`System.Linq`) on any collection of primitive types (`int`, `string`), `record` types, or classes that override `Equals` and `GetHashCode`. It returns a new sequence without modifying the original collection.

```csharp
var numbers = new List<int> { 1, 2, 2, 3, 4, 4, 5 };

var uniqueNumbers = numbers.Distinct().ToList(); // [1, 2, 3, 4, 5]

// Case-insensitive string deduplication
var words = new List<string> { "Apple", "apple", "Banana" };
var uniqueWords = words.Distinct(StringComparer.OrdinalIgnoreCase).ToList(); // ["Apple", "Banana"]
```

**2. LINQ `.DistinctBy()` (Best for Custom Objects — .NET 6+)**

When deduplicating a collection of custom objects based on a specific property (like an `Id` or `Email`), use `.DistinctBy()`. It keeps the first occurrence it encounters.

```csharp
var users = new List<User>
{
    new User(1, "Alice"),
    new User(1, "Alice Duplicate"),
    new User(2, "Bob")
};

var uniqueUsers = users.DistinctBy(u => u.Id).ToList(); // Keeps User 1 ("Alice") and User 2 ("Bob")
```

**3. `HashSet<T>` (Fastest / Best for Large Collections)**

A `HashSet<T>` automatically enforces uniqueness with $O(1)$ lookup speed. Convert your collection to a `HashSet<T>` if order does not matter, or use it to filter a `List<T>` in place.

```csharp
var items = new List<string> { "A", "B", "A", "C" };

// Option A: Convert directly to a HashSet
var uniqueSet = new HashSet<string>(items); // { "A", "B", "C" }

// Option B: Remove duplicates in-place on an existing List<T>
var seen = new HashSet<string>();
items.RemoveAll(item => !seen.Add(item)); // 'items' is now ["A", "B", "C"]
```

**Quick Comparison**

| Approach | Preserves Order? | Modifies Original? | Best Used When... |
| :--- | :--- | :--- | :--- |
| **`.Distinct()`** | **Yes** | No | Deduplicating primitives, strings, or `record`s |
| **`.DistinctBy()`** | **Yes** | No | Deduplicating objects by a specific property (.NET 6+) |
| **`new HashSet<T>()`** | No (not guaranteed) | No | Maximum speed or fast `.Contains()` lookups later |
| **`List.RemoveAll()` + `HashSet`** | **Yes** | **Yes** (in-place) | Mutating an existing `List<T>` without allocating a new list |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between `Queue` and `Stack` in C#?

In C#, the core difference between a `Queue<T>` and a `Stack<T>` is the order in which elements are removed: **`Queue<T>` uses FIFO (First-In, First-Out)**, while **`Stack<T>` uses LIFO (Last-In, First-Out)**.

**Key Differences** 

| Feature | `Queue<T>` | `Stack<T>` |
| :--- | :--- | :--- |
| **Ordering Principle** | **FIFO** (First-In, First-Out) | **LIFO** (Last-In, First-Out) |
| **Add Element** | `Enqueue(item)` (adds to the back) | `Push(item)` (adds to the top) |
| **Remove & Return** | `Dequeue()` (removes from the front) | `Pop()` (removes from the top) |
| **Inspect Next Item** | `Peek()` / `TryPeek()` (looks at front) | `Peek()` / `TryPeek()` (looks at top) |
| **Safe Removal** | `TryDequeue(out item)` | `TryPop(out item)` |
| **Common Use Cases** | Task scheduling, print jobs, message queues, BFS | Undo/redo history, browser back button, DFS, recursion |

**1. `Queue<T>` Example (First-In, First-Out)**

Items are processed in the exact order they arrived.

```csharp
var queue = new Queue<string>();
queue.Enqueue("First");
queue.Enqueue("Second");
queue.Enqueue("Third");

Console.WriteLine(queue.Dequeue()); // Output: "First" (oldest item)
Console.WriteLine(queue.Peek());    // Output: "Second" (next in line, not removed)
```

**2. `Stack<T>` Example (Last-In, First-Out)**

The most recently added item is always processed first.

```csharp
var stack = new Stack<string>();
stack.Push("First");
stack.Push("Second");
stack.Push("Third");

Console.WriteLine(stack.Pop());  // Output: "Third" (newest item)
Console.WriteLine(stack.Peek()); // Output: "Second" (new top item, not removed)
```

**Notes**

* **Empty Collection Exceptions:** Calling `Dequeue()`, `Pop()`, or `Peek()` on an empty collection throws an `InvalidOperationException`. Use `TryDequeue`, `TryPop`, or `TryPeek` to avoid exceptions when a collection might be empty.
* **Thread Safety:** Standard `Queue<T>` and `Stack<T>` (in `System.Collections.Generic`) are not thread-safe. For multi-threaded scenarios, use `ConcurrentQueue<T>` and `ConcurrentStack<T>` from `System.Collections.Concurrent`.
* **Performance:** Both collections are backed by an internal dynamic array, giving `Enqueue`, `Dequeue`, `Push`, and `Pop` **O(1)** amortized time complexity.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you convert an array to a collection in C#?

In C#, you can convert an array (`T[]`) into a collection using **collection constructors**, **LINQ extension methods**, or **C# 12 collection expressions (`[.. array]`)**, depending on which target collection type you need.

**1. Convert to `List<T>` (Most Common)**

You can pass the array directly into the `List<T>` constructor, use LINQ\'s `.ToList()`, or use a C# 12 spread expression.

```csharp
string[] fruitsArray = { "Apple", "Banana", "Cherry" };

// Option A: Constructor (Fastest — allocates exact capacity immediately)
List<string> list1 = new List<string>(fruitsArray);

// Option B: LINQ extension method
List<string> list2 = fruitsArray.ToList();

// Option C: C# 12 Collection Expression (Modern & concise)
List<string> list3 = [.. fruitsArray];
```

**2. Convert to `HashSet<T>` (For Unique Elements)**

Pass the array to the `HashSet<T>` constructor or call `.ToHashSet()` to automatically strip duplicates and enable fast O(1) lookups.

```csharp
int[] numbers = { 1, 2, 2, 3, 4 };

// Constructor
HashSet<int> set1 = new HashSet<int>(numbers); // { 1, 2, 3, 4 }

// LINQ (.NET Standard 2.1 / .NET Core 2.0+)
HashSet<int> set2 = numbers.ToHashSet();
```

**3. Convert to `Dictionary<TKey, TValue>`**

Use LINQ\'s `.ToDictionary()` when you want to map each array element to a key (and optionally transform the value).

```csharp
string[] names = { "Alice", "Bob", "Charlie" };

// Map each name to its string length
Dictionary<string, int> nameLengths = names.ToDictionary(
    keySelector: name => name,
    elementSelector: name => name.Length
);
```

> **Note:** Keys must be unique, or `.ToDictionary()` will throw an `ArgumentException`.

**4. Convert to `Queue<T>`, `Stack<T>`, or `LinkedList<T>`**

All standard generic collections accept any `IEnumerable<T>` (including arrays) directly in their constructors:

```csharp
int[] items = { 10, 20, 30 };

var queue = new Queue<int>(items);           // FIFO: 10 is at the front
var stack = new Stack<int>(items);           // LIFO: 30 is at the top
var linkedList = new LinkedList<int>(items); // Doubly-linked list
```

**5. Zero-Copy Wrapper (`Array.AsReadOnly`)**

If you only need a read-only `IList<T>` / `IReadOnlyList<T>` wrapper without copying the array\'s elements into new memory, use `Array.AsReadOnly()`.

```csharp
ReadOnlyCollection<string> readOnly = Array.AsReadOnly(fruitsArray);
```

**Quick Comparison**

| Target Collection | Best / Fastest Method | Copies Data? |
| :--- | :--- | :--- |
| **`List<T>`** | `new List<T>(array)` or `[.. array]` | Yes |
| **`HashSet<T>`** | `new HashSet<T>(array)` or `array.ToHashSet()` | Yes (deduplicated) |
| **`Dictionary<K, V>`** | `array.ToDictionary(k => ..., v => ...)` | Yes |
| **`Queue<T>` / `Stack<T>`** | `new Queue<T>(array)` / `new Stack<T>(array)` | Yes |
| **`ReadOnlyCollection<T>`** | `Array.AsReadOnly(array)` | **No** (wraps existing array) |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you use LINQ with collections in C#?

LINQ (Language Integrated Query) provides a rich set of extension methods on `IEnumerable<T>` for querying and transforming collections declaratively.
LINQ allows us to query collections in C# using methods such as **Where**, **Select**, **OrderBy**, **GroupBy** and **FirstOrDefault**. It provides a concise and readable way to filter, sort, transform, group and aggregate data.

**1. Essential LINQ Operations (Method Syntax)**

Most developers use **method syntax** (extension methods with lambda expressions) because it chains cleanly and exposes every LINQ operator.

```csharp
using System.Linq;

var numbers = new List<int> { 1, 2, 3, 4, 5 };

// 1. Filter & Transform
var evenDoubled = numbers
    .Where(n => n % 2 == 0) // [2, 4]
    .Select(n => n * 2)     // [4, 8]
    .ToList();

// 2. Find an Item
int firstOverThree = numbers.FirstOrDefault(n => n > 3); // 4

// 3. Check Conditions
bool hasEven = numbers.Any(n => n % 2 == 0); // true

// 4. Aggregate
int total = numbers.Sum(); // 15
```

**2. Grouping & Joining Objects**

LINQ shines when working with collections of objects (like DTOs, records, or database models):

```csharp
var employees = new List<Employee>
{
    new("Alice", "Engineering", 95000),
    new("Bob", "Engineering", 105000),
    new("Charlie", "Sales", 75000)
};

// Group by Department and calculate average salary
var deptSummary = employees
    .GroupBy(e => e.Department)
    .Select(group => new
    {
        Department = group.Key,
        Count = group.Count(),
        AverageSalary = group.Average(e => e.Salary)
    })
    .ToList();
```

**3. Query Syntax (SQL-Like Alternative)**

C# also supports a SQL-like **query syntax**, which compiles down to the exact same method calls under the hood. It is most useful for multi-source `join`s or nested `from` clauses.

```csharp
var highEarners =
    from e in employees
    where e.Salary > 80000
    orderby e.Name
    select e.Name;
```

**4. Deferred Execution (Crucial Concept)**

Most LINQ queries (`.Where()`, `.Select()`, `.OrderBy()`) use **deferred execution**—they do **not** run when defined. Instead, they build a query pipeline that executes only when you iterate over it (`foreach`) or call a materializing method (`.ToList()`, `.ToArray()`, `.Count()`, `.First()`).

```csharp
var list = new List<int> { 1, 2, 3 };
var query = list.Where(x => x > 1); // Query defined (not executed yet)

list.Add(4);                        // Modifying source before execution!

var result = query.ToList();        // Executes now -> [2, 3, 4]
```

**Quick Reference Table**

| Goal | LINQ Method(s) | Execution Type |
| :--- | :--- | :--- |
| **Filter items** | `.Where(...)`, `.OfType<T>()`, `.Take(n)`, `.Skip(n)` | Deferred |
| **Transform / Flatten** | `.Select(...)`, `.SelectMany(...)` | Deferred |
| **Sort** | `.Order()`, `.OrderBy(...)`, `.ThenBy(...)` | Deferred |
| **Group** | `.GroupBy(...)`, `.Chunk(size)` | Deferred |
| **Find single item** | `.FirstOrDefault()`, `.SingleOrDefault()`, `.LastOrDefault()` | Immediate |
| **Check conditions** | `.Any()`, `.All()`, `.Contains()` | Immediate |
| **Calculate / Aggregate** | `.Count()`, `.Sum()`, `.Min()`, `.Max()`, `.Aggregate()` | Immediate |
| **Materialize** | `.ToList()`, `.ToArray()`, `.ToDictionary()`, `.ToHashSet()` | Immediate |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How can you optimize memory usage and performance when working with large data collections in C#?

When working with large data collections in C#, the biggest gains usually come from choosing the right collection, avoiding unnecessary allication/copies, and processing data lazily or in batches.

To optimize memory usage and performance with large collections in C#, stream data lazily instead of buffering it all at once, pre-size your collections, and use memory-slicing primitives like` Span<T>` and `ArrayPool<T>` to eliminate Garbage Collector (GC) pressure.

**Choose the right collection**

|Requirement            | Prefer            | Typical complexity  |
|:----------------------|:------------------|:--------------------|
| Sequential collection | `List<T>`           | Fast indexed access |
| Fast loopup by key    | `Dicstionary<TKey, TValue>`| O(1) average lookup|
| Unique values         | `HashSet<T>`        | O(1) average lookup |
| FIFO processing       | `Queue<T>`          | O(1) enqueue/dequeue|
| LIFO processing       | `Stack<T>`          | O(1) push/pop       |
| Repeated sorted access| `SortedSet<T>/SortedDictionary<TKey, TValue>`| O(log n)|

**1. Pre-allocate capacity:**

Initializing a collection with its expected size allocates the backing array once upfront instead of dynamically resizing it as elements are added. This prevents the runtime from repeatedly allocating larger arrays, copying existing items, and leaving old arrays behind for the Garbage Collector.

```cs
// Slow: Resizes and copies multiple times as it grows
var list = new List<int>();
for (int i = 0; i < 1_000_000; i++) 
{
    list.Add(i);
}

// Fast: Allocates exact memory once upfront
var list2 = new List<int>(capacity: 1_000_000);
for (int i = 0; i < 1_000_000; i++) 
{
    list2.Add(i);
}
```

**2. Use `Span<T>` and `Memory<T>` for zero-allocation slicing:**

`Span<T>` and `Memory<T>` provide a lightweight, type-safe window over an existing block of contiguous memory without copying its contents. You can slice, read, and manipulate sub-sections of arrays or strings with zero heap allocations.

```cs
int[] arr = Enumerable.Range(0, 1_000_000).ToArray();

//  Creates a new array copy
int[] slice = arr[100..200];

// Zero-copy view
ReadOnlySpan<int> span = arr.AsSpan(100, 100);
int sum = 0;
foreach (ref readonly int n in span) sum += n;
```

**3. Use `ArrayPool<T>` for temporary buffers:**

`ArrayPool<T>` maintains a shared pool of reusable arrays that you can rent for short-lived operations and return once finished. Reusing buffers avoids frequent allocations on the Large Object Heap (LOH) and dramatically reduces Garbage Collector pauses.

```cs
using System.Buffers;

//  Allocates a new array each time (GC pressure)
void ProcessData(byte[] data) { /* ... */ }

// Rent from pool — no GC allocation
byte[] buffer = ArrayPool<byte>.Shared.Rent(4096);
try
{
    // use buffer
    ProcessData(buffer);
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer); // return to pool
}
```

**4. Use `IEnumerable<T>` with `yield` for streaming (avoid loading all data):**

Using yield return builds a state machine that produces and consumes items lazily one at a time rather than buffering the entire dataset upfront. This keeps your memory footprint flat (O(1)) regardless of how massive the underlying data source is.

```cs
//  Loads all 10M records into memory
List<int> LoadAll() => Enumerable.Range(0, 10_000_000).ToList();

// Streams one at a time — O(1) memory
IEnumerable<int> StreamAll()
{
    for (int i = 0; i < 10_000_000; i++)
        yield return i;
}

// Process without holding all in memory
foreach (var item in StreamAll().Where(n => n % 1000 == 0))
    Console.WriteLine(item);
```

**5. Use `FrozenDictionary` / `FrozenSet` for read-only lookup (.NET 8+):**

Frozen collections trade a slightly higher upfront creation cost to organize internal hash buckets specifically for ultra-fast read performance. They are ideal for static lookup tables or configuration data that is populated once at startup and read frequently thereafter.

```cs
using System.Collections.Frozen;

// FrozenDictionary is optimised for frequent reads — faster than Dictionary for lookups
var lookup = new Dictionary<string, int> { ["Admin"] = 1, ["User"] = 2 }
    .ToFrozenDictionary();

// Very fast Contains/lookup — ideal for static configuration, keyword lists
Console.WriteLine(lookup.ContainsKey("Admin")); // True
```

**6. Use `LINQ Chunk()` to process in batches:**

`Chunk()` splits a large sequence into fixed-size arrays on the fly so you can process data in manageable, bounded pages. This caps peak memory usage while letting you take advantage of bulk I/O operations like batch database inserts or API calls.

```cs
var items = Enumerable.Range(1, 100_000);

// Splits the stream into smaller arrays of 1,000 items
foreach (int[] batch in items.Chunk(1000))
{
    await SaveBatchAsync(batch);
}
```

**7. Avoid LINQ materialisation when not needed:**

Calling `.ToList()` or `.ToArray()` mid-query forces immediate execution and allocates a brand-new collection in memory just to hold intermediate results. Keeping queries deferred—or using terminal methods like `.Count()` and `.Any()` directly—evaluates items in a single pass with minimal overhead.

```cs
// Bad: Allocates a whole list just to count items
int count = items.Where(x => x > 0).ToList().Count;

// Good: Counts directly in a single pass with zero allocations
int count = items.Count(x => x > 0);
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you use `List<T>` in C# with common operations?

`List<T>` is a generic dynamically sized collection in C# that maintains insertion order and provides index-based access. Common operations includes **Add**, **AddRange**, **Insert**, **Remove**, **RemoveAt**, **Contains**, **Find**, **Sort**, and **Clear**. It is good choice when the collection size can change and frequent index-based access is reuired.

**1. Creating and Initializing a List**

You can create an empty list, pre-size its capacity, or initialize it with values right away:

```csharp
using System.Collections.Generic;

// Empty list
List<string> fruits = new List<string>();

// Pre-sized capacity (better performance if you know the approximate size)
List<int> numbers = new List<int>(100);

// Collection expression (C# 12+)
List<string> colors = ["Red", "Green", "Blue"];
```

**2. Adding Elements**

Use `Add` for single items, `AddRange` for multiple items, or `Insert` to place an item at a specific position:

```csharp
List<string> cities = ["Bengaluru", "Mumbai"];

cities.Add("Delhi");                       // Adds to the end
cities.AddRange(["Chennai", "Kolkata"]);   // Adds multiple items to the end
cities.Insert(1, "Hyderabad");             // Inserts at index 1
```

**3. Accessing and Updating Elements**

Like an array, `List<T>` uses zero-based indexing (`[0]` is the first item):

```csharp
string firstCity = cities[0];      // Reads "Bengaluru"
cities[0] = "Pune";                // Updates index 0 to "Pune"
int total = cities.Count;          // Gets the total number of items
```

**4. Searching and Checking Items**

Check whether items exist or locate their exact positions:

```csharp
bool hasMumbai = cities.Contains("Mumbai");         // True
int index = cities.IndexOf("Delhi");                // Returns index, or -1 if not found

// Find items using a condition (predicate)
string? match = cities.Find(c => c.StartsWith("C"));       // Returns first match ("Chennai")
List<string> allMatches = cities.FindAll(c => c.Length > 5); // Returns all matches
```

**5. Removing Elements**

Remove items by their value, index, or a matching condition:

```csharp
cities.Remove("Delhi");                 // Removes first occurrence of "Delhi"
cities.RemoveAt(0);                     // Removes item at index 0
cities.RemoveAll(c => c.EndsWith("i")); // Removes all items ending with 'i'
cities.Clear();                         // Removes all items
```

**6. Iterating and Sorting**

Loop through items with `foreach` or sort them in place:

```csharp
List<int> scores = [85, 42, 96, 70];

scores.Sort();    // Sorts ascending: [42, 70, 85, 96]
scores.Reverse(); // Reverses order: [96, 85, 70, 42]

foreach (int score in scores)
{
    Console.WriteLine(score);
}
```

**Time complexity summary:**

| Operation | Method / Syntax | Time Complexity |
| :--- | :--- | :--- |
| **Access by index** | `list[i]` | O(1) |
| **Add to end** | `list.Add(item)` | O(1) amortized |
| **Insert at index** | `list.Insert(i, item)` | O(n) |
| **Remove item** | `list.Remove(item)` / `RemoveAt(i)` | O(n) |
| **Search** | `list.Contains(item)` / `Find(...)` | O(n) |
| **Sort** | `list.Sort()` | O(n log n) |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you use `Dictionary<TKey, TValue>` in C# with CRUD operations?

`Dictionary<TKey, TValue>` in C# stores data as key-value paris. Each key must be unique, which makes a dictionary especially useful when you need fast loopup, update or deletion by an identifier.

**1. Create (Initializing and Adding Items)**

You can initialize an empty dictionary, populate it with collection initializers, or add items safely using `Add` and `TryAdd`:

```cs
using System.Collections.Generic;

// Initialize with key-value pairs
var userRoles = new Dictionary<int, string>
{
    [101] = "Admin",
    [102] = "Editor"
};

// Add a new item (throws ArgumentException if key 103 already exists)
userRoles.Add(103, "Viewer");

// Safe add: returns false instead of throwing if the key exists
bool added = userRoles.TryAdd(103, "Guest"); // false
```

**2. Read (Retrieving Values Safely)**

Always prefer `TryGetValue` when reading keys that might not exist, as direct indexing throws a `KeyNotFoundException`:

```cs
// Direct lookup (throws KeyNotFoundException if missing)
string role = userRoles[101]; // "Admin"

// Safe lookup (recommended)
if (userRoles.TryGetValue(105, out string? foundRole))
{
    Console.WriteLine($"Role: {foundRole}");
}
else
{
    Console.WriteLine("User not found.");
}

// Check existence
bool hasKey = userRoles.ContainsKey(102);         // True (O(1) fast)
bool hasValue = userRoles.ContainsValue("Admin"); // True (O(n) slow)
```

**3. Update (Modifying Existing Values)**

Using the indexer `[]` acts as an "upsert"—it updates the value if the key exists, or inserts a new entry if it doesn\'t:

```cs
// Upsert: updates key 102 to "SuperAdmin"
userRoles[102] = "SuperAdmin";

// Update only if the key already exists
if (userRoles.ContainsKey(101))
{
    userRoles[101] = "Owner";
}
```

**4. Delete (Removing Entries)**

Remove items by key, optionally capture the deleted value, or wipe the entire dictionary:

```cs
// Remove by key (returns true if found and removed, false otherwise)
bool removed = userRoles.Remove(103);

// Remove and retrieve the deleted value in one step
if (userRoles.Remove(102, out string? removedRole))
{
    Console.WriteLine($"Removed role: {removedRole}");
}

// Remove all entries
userRoles.Clear();
```

**5. Iterating Over a Dictionary**

Loop through `KeyValuePair<TKey, TValue>` entries using tuple deconstruction, or iterate over `.Keys` and `.Values` directly:

```cs
foreach (var (id, roleName) in userRoles)
{
    Console.WriteLine($"ID: {id}, Role: {roleName}");
}
```

**Quick Reference Table**

| CRUD Action | Method / Syntax | Behavior if Key Missing / Duplicate | Time Complexity |
| :--- | :--- | :--- | :--- |
| **Create** | `dict.Add(k, v)` | Throws `ArgumentException` on duplicate | O(1) amortized |
| **Create (Safe)** | `dict.TryAdd(k, v)` | Returns `false` on duplicate | O(1) amortized |
| **Read** | `dict[k]` | Throws `KeyNotFoundException` if missing | O(1) |
| **Read (Safe)** | `dict.TryGetValue(k, out v)` | Returns `false` if missing | O(1) |
| **Update** | `dict[k] = v` | Adds new key if missing (upsert) | O(1) amortized |
| **Delete** | `dict.Remove(k)` | Returns `false` if missing | O(1) |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## # 7. FILE HANDLING

<br>

## Q. What is File Handling in C#?

**File handling** in C# is the process of creating, reading, writing, updating, and deleting files using classes available in the **System.IO** namespace. C# provides classes such as **File**, **FileStream**, **StreamReader**, and **StreamWrtiter** to perform file operations.

**Common File Handling Operations**

|Operation | Description       | Method          |
|:---------|:------------------|:----------------|
| Create   | Create a new file | File.Create()   |
| Read     | Reads contents from a file | File.ReadAllText()/File.ReadAllLines()|
| Write    | Writes contents to a file | File.WriteAllText()/File.WriteAllLines()|
| Append   | Adds contents to an existing file | File.AppendAllText()/File.AppendAllLines()|
| Delete   | Delete a file     | File.Delete() |
| Check    | Check whether a file exists | File.Exists()|
| Copy     | Copies a file    | File.Copy()   |
| Move     | Moves or renames a file | File.Move()|

**Example:**

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string path = "notes.txt";

        // 1. Write text to a file (creates it if it doesn\'t exist)
        File.WriteAllText(path, "Hello, C# File Handling!");

        // 2. Append additional text without overwriting
        File.AppendAllText(path, "\nAppended line.");

        // 3. Read and display the content
        if (File.Exists(path))
        {
            string content = File.ReadAllText(path);
            Console.WriteLine(content);
        }
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you read a file in C#?

In C#, you can read a file using the **System.IO** namespace. The most common methods are `File.ReadAllText()`, `File.ReadAllLines()`, `File.ReadLines()`, and `StreamReader`.

**1. Read the Entire File at Once (Small to Medium Files)**

Use `File.ReadAllText` to load the entire file into a single string, or `File.ReadAllLines` to load it into an array of strings (one per line).

```csharp
using System;
using System.IO;

string filePath = "file.txt";

// Option A: Read into a single string
string content = File.ReadAllText(filePath);
Console.WriteLine(content);

// Option B: Read into an array of lines
string[] lines = File.ReadAllLines(filePath);
foreach (string line in lines)
{
    Console.WriteLine(line);
}
```

> **Note:** You can pass an optional `Encoding` parameter (e.g., `Encoding.UTF8`) as the second argument if needed.

**2. Read Line-by-Line (Large Files)**

Loading a massive file all at once can consume too much memory. Use `File.ReadLines` (which lazily streams lines) or `StreamReader` inside a `using` statement to ensure the file handle is properly closed.

```csharp
using System;
using System.IO;

string filePath = "largefile.txt";

// Option A: Lazy enumeration with File.ReadLines
foreach (string line in File.ReadLines(filePath))
{
    Console.WriteLine(line);
}

// Option B: Using StreamReader for full stream control
using (StreamReader reader = new StreamReader(filePath))
{
    string line;
    while ((line = reader.ReadLine()) != null)
    {
        Console.WriteLine(line);
    }
}
```

**3. Read Asynchronously (UI or Web Apps)**

To avoid blocking the main thread in responsive applications (like ASP.NET, WPF, or MAUI), use the async equivalents:

```csharp
using System.IO;
using System.Threading.Tasks;

public async Task ReadFileAsync(string filePath)
{
    string content = await File.ReadAllTextAsync(filePath);
    // Or: string[] lines = await File.ReadAllLinesAsync(filePath);
}
```

**4. Read Raw Bytes (Binary Files)**

For images, PDFs, or other non-text files, read the raw byte array:

```csharp
byte[] fileBytes = File.ReadAllBytes("image.png");
```

**Which Method Should You Choose?**

| Method | Return Type | Best Use Case | Memory Usage |
| :--- | :--- | :--- | :--- |
| **`File.ReadAllText`** | `string` | Small text files needed as one block | High (loads whole file) |
| **`File.ReadAllLines`** | `string[]` | Small text files needing random line access | High (loads whole file) |
| **`File.ReadLines`** | `IEnumerable<string>` | Large text files processed sequentially | Low (streams one line at a time) |
| **`StreamReader`** | `Stream` / `string` | Custom buffer sizes, encodings, or parsing | Low (streams data) |
| **`File.ReadAllBytes`** | `byte[]` | Binary files (images, executables, audio) | High (loads whole file) |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you write to a file in C#?

In C#, you can write data to a file using the **System.IO** namespace. The most common methods are `File.WriteAllText()`, `File.WriteAllLines()`, `FileAppendAllText()`, `StreamWriter`, and `FileSystem`. 

**1. Overwrite a File (Create or Replace)**

Use `File.WriteAllText` to write a single string, or `File.WriteAllLines` to write a collection of strings (one per line). Both methods create the file if it doesn\'t exist, or **overwrite** it completely if it does.

```csharp
using System.IO;

string filePath = "output.txt";

// Option A: Write a single string
File.WriteAllText(filePath, "Hello, World!");

// Option B: Write an array or list of lines
string[] lines = { "First line", "Second line", "Third line" };
File.WriteAllLines(filePath, lines);
```

**2. Append to an Existing File**

To add content to the end of a file without erasing existing data, use `File.AppendAllText` or `File.AppendAllLines`:

```csharp
using System;
using System.IO;

string filePath = "log.txt";

// Append a single string (adds a newline manually via Environment.NewLine)
File.AppendAllText(filePath, "New log entry" + Environment.NewLine);

// Append multiple lines automatically
string[] newEntries = { "Entry 1", "Entry 2" };
File.AppendAllLines(filePath, newEntries);
```

**3. Write Incrementally or Handle Large Data (`StreamWriter`)**

When generating large files or writing inside a loop, opening and closing the file repeatedly with `File.AppendAllText` is slow. Instead, keep a `StreamWriter` open inside a `using` block:

```csharp
using System.IO;

string filePath = "large_output.txt";

// Pass 'true' as the second parameter to append; 'false' (default) overwrites
using (StreamWriter writer = new StreamWriter(filePath, append: false))
{
    for (int i = 1; i <= 1000; i++)
    {
        writer.WriteLine($"Line number {i}");
    }
}
```

**4. Write Asynchronously (Web or UI Apps)**

To prevent blocking the main thread in responsive applications, use the `Async` equivalents:

```csharp
using System.IO;
using System.Threading.Tasks;

public async Task WriteFileAsync(string filePath, string content)
{
    await File.WriteAllTextAsync(filePath, content);
    // Or: await File.AppendAllTextAsync(filePath, content);
}
```

**5. Write Raw Bytes (Binary Files)**

For saving images, PDFs, or serialized binary data, pass a `byte[]` array to `File.WriteAllBytes`:

```csharp
byte[] data = { 0x48, 0x65, 0x6C, 0x6C, 0x6F };
File.WriteAllBytes("binary.dat", data);
```

**Which Method Should You Choose?**

| Method | Behavior | Best Use Case |
| :--- | :--- | :--- |
| **`File.WriteAllText`** | Overwrites / Creates | Saving a single string or small text block |
| **`File.WriteAllLines`** | Overwrites / Creates | Saving an array or `List<string>` at once |
| **`File.AppendAllText`** | Appends / Creates | Quickly adding a single log entry or line |
| **`StreamWriter`** | Overwrites or Appends | Writing inside loops or generating large files |
| **`File.WriteAllBytes`** | Overwrites / Creates | Saving binary files (images, audio, PDFs) |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between `File.ReadAllText` and `File.ReadAllLines` in C#?

The primary difference is their return type and how they structure the file\'s content: `File.ReadAllText` returns the entire file as a **single string**, whereas `File.ReadAllLines` splits the file by line breaks and returns a `string[]` array.

| | `File.ReadAllText` | `File.ReadAllLines` |
|-|-------------------|---------------------|
| **Returns** | `string` (entire file) | `string[]` (one element per line) |
| **Memory** | Single string allocation | Array of strings |
| **Line endings** | Preserved in string | Stripped (used as delimiter) |
| **Use case** | Small config/text files | CSV, log files, line-by-line processing |
| **Async** | `ReadAllTextAsync` | `ReadAllLinesAsync` |

**Example:**

```cs
// File content: "Hello\nWorld\nFoo"

// 1. ReadAllText: One single string (keeps \n)
string text = File.ReadAllText("data.txt"); 
Console.WriteLine(text.Length);          // 15 (includes \n)

// 2. ReadAllLines: String array in memory (removes \n)
string[] lines = File.ReadAllLines("data.txt"); 
Console.WriteLine(lines[0]);             // "Hello"

// 3. ReadLines: Streams one line at a time (best for large files)
int count = File.ReadLines("data.txt").Count(); 
Console.WriteLine(count);                // 3
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you append text to an existing file in C#?

To append text to an existing file in C#, use **`File.AppendAllText`** for a single string, **`File.AppendAllLines`** for multiple lines, or **`StreamWriter`** when you need to write repeatedly inside a loop. All three methods automatically create the file if it does not already exist.

**1. Append a single string (`File.AppendAllText()`)**

Use `File.AppendAllText()` from the `System.IO` namespace for quick, one-off text additions. Note that it does not automatically add a newline at the end unless you include `Environment.NewLine` or `\n`.

```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string filePath = @"C:\Files\file.txt";
        string text = "This is a new line text.";

        File.AppendAllText(filePath, text + Environment.NewLine);
        Console.WriteLine("Text appended successfully!");
    }
}
```

**2. Append multiple lines (`File.AppendAllLines()`)**

Use `File.AppendAllLines` when you have a collection of strings (like a `string[]` or `List<string>`). Each element is written on its own line.

```csharp
using System.Collections.Generic;
using System.IO;

string filePath = @"C:\Files\log.txt";
List<string> lines = new()
{
    "First log entry.",
    "Second log entry.",
    "Third log entry."
};

File.AppendAllLines(filePath, lines);
```

**3. Append continuously in a loop (`StreamWriter()`)**

Opening and closing a file repeatedly inside a loop hurts performance. Instead, pass `append: true` to `StreamWriter` inside a `using` block so the file stays open until all writes finish.

```csharp
using System.IO;

string filePath = @"C:\Files\log.txt";

using (StreamWriter writer = new StreamWriter(filePath, append: true))
{
    for (int i = 1; i <= 3; i++)
    {
        writer.WriteLine($"Loop entry #{i}");
    }
}

Console.WriteLine("Text appended successfully!");
```

*(Alternatively, you can call `File.AppendText(filePath)` which returns a `StreamWriter` already configured in append mode).*

**Which method should you choose?**

| Method | Best Use Case | Adds Newline Automatically? | Async Equivalent |
| :--- | :--- | :--- | :--- |
| **`File.AppendAllText`** | Appending a single block of text in one call | No | `File.AppendAllTextAsync` |
| **`File.AppendAllLines`** | Appending an array or list of strings | Yes (after each item) | `File.AppendAllLinesAsync` |
| **`StreamWriter(..., true)`** | Appending inside loops or streaming large data | Only with `.WriteLine()` | `writer.WriteLineAsync()` |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you check if a file exists in C#?

To check if a file exists in C#, use **`File.Exists(string path)`** from the **System.IO** namespace, which returns `true` if the file exists and you have permission to read it, and `false` otherwise.

**1. Using File.Exists**

**Example:**

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string filePath = @"C:Files\file.txt";

        if(File.Exists(filePath))
        {
            Console.WriteLine("File exists.");
        }
        else 
        {
            Console.WriteLine("File does not exists.");
        }
    }
}
```

**2. Using FileInfo.Exists()**

If you also plan to inspect file properties (such as size, creation time, or attributes) or perform multiple operations on the same file, instantiate a FileInfo object. FileInfo caches file metadata on the first lookup

```cs
using System.IO;

string filePath = @"C:\Files\file.txt";

FileInfo file = new FileInfo(filePath);

if(file.Exists)
{
    Console.WriteLine("File exists");
}
else
{
    Console.WriteLine("File does not exist.");
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the purpose of the `StreamReader` and `StreamWriter` classes in C#?

The `StreamReader` and `StreamWriter` classes in C# (inside `System.IO`) read and write character-based text to and from underlying streams using a specific character encoding (such as UTF-8).

**1. StreamReader in C#:**

StreamReader is used to read text data from a file, either line by line or all at once.

```cs
// Reading a file using StreamReader

using System;
using System.IO;

class Program
{
    static void Main()
    {
        using (StreamReader reader = new StreamReader("file.txt"))
        {
            string? line;

            while ((line = reader.ReadLine()) != null)
            {
                Console.WriteLine(line);
            }
        }
    }
}
```

**2. StreamWriter in C#**

StreamWriter is used to write text data to a file.

It can:

- Create a new file.
- Override an existing file.
- Append text to an existing file.

```cs
// Writing to a file using StreamWriter

using System;
using System.IO;

class Program
{
    static void Main()
    {
        using (StreamWriter writer = new StramWriter("file.txt"))
        {
            writer.WriteLine("Hello World");
            writer.WriteLine("Welcome to C#");
            writer.WriteLine("Learning StreamWriter");
        }

        Console.WriteLine("File written successfully");
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you handle exceptions when working with files in C#?

In C#, File exceptions are handled using try, catch, and finally blocks to prevent from crashing when file operations fail.

**Common File Exceptions in C#**

|Exception                  | Description                 |
|:--------------------------|:----------------------------|
|FileNotFoundException      | File does not exist         |
|DirectoryNotFoundException | Directory path does not exists|
|UnauthorizedAccessException|Insufficient permission to access the file|
|IOException                |File is locked or another I/O error occurs|
|PathTooLongException       |File path exceeds supported limits|
|ArgumentException          |Invalid argument supplied     |
|NotSupportedException      |Unsupported path or operation |

**1. Basic Exception Handling using try-catch:**

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        try
        {
            string content = File.ReadAllText("file.txt");
            Console.WriteLine(content);
        }
        catch (FileNotFoundException ex)
        {
            Console.WriteLine("File not found: " + ex.Message);
        }
        catch (UnauthorizedAccessException ex) 
        {
            Console.WriteLine("Access denied: " + ex.Message);
        }
        catch (IOException ex)
        {
            Console.WriteLine("File operation failed: " + ex.Message);
        }
        catch (Exception ex)
        {
            Console.WriteLine("Unexpected error: " + ex.Message);
        }
    }
}
```

**2. Using `using` with Exception Handling**

The `using` statement automatically disposes of file resources, even when exceptions occur.

```cs
try
{
    using (StreamReader reader = new StreamReader("file.txt"))
    {
        string content = reader.ReadToEnd();
        Console.WriteLine(content);
    }
}
catch (FileNotFoundException ex)
{
    Console.WriteLine("File not found: " + ex.Message);
}
catch (IOException ex)
{
    Console.WriteLine("File reading failed: " + ex.Message);
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you delete a file in C#?

To delete a file in C#, use the `File.Delete()` static method or `FileInfo.Delete()` instance method from the **System.IO** namespace. Both methods permanently delete the file (bypassing the Recycle Bin) and do not throw an exception if the file does not exist.

**1. Using File.Delete()**

Use `File.Delete(string path)` for quick, one-off deletions where you already have the file path.

```cs
using System;
using System.IO;

string filePath = "file.txt";

try
{
    if (File.Exists(filePath))
    {
        File.Delete(filePath);
        Console.WriteLine("File deleted successfully.");
    }
    else
    {
        Console.WriteLine("File does not exist.");
    }
}
catch (UnauthorizedAccessException)
{
    Console.WriteLine("Access denied or the file is marked as Read-Only.");
}
catch (IOException ex)
{
    Console.WriteLine($"File is currently in use by another process: {ex.Message}");
}
```

**2. Using FileInfo.Delete()**

Use `FileInfo` if you are already working with file properties (like size, creation date, or attributes) before deleting it.

```cs
using System.IO;

var fileInfo = new FileInfo("file.txt");

if (fileInfo.Exists)
{
    // Optional: Remove ReadOnly attribute if needed before deleting
    if (fileInfo.IsReadOnly)
    {
        fileInfo.IsReadOnly = false;
    }

    fileInfo.Delete();
}
```

**`File.Delete()` vs `FileInfo.Delete()`**

|Feature  | File.Delete() | FileInfo.Delete() |
|:--------|:---------------|:-----------------|
|Type     |Static method   |Instance method   |
|Namespace|System.IO       |System.IO         |
|Requires object creation|No | Yes            |
|Deletes a file|Yes      |Yes                |
|Best suited for|Simple file operations|Object-oriented file management|

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between `FileStream` and `MemoryStream` in C#?

In C#, `FileStream` and `MemoryStream` are classes in the `System.IO` namespace used to read and write data. The main difference is where the data is stored.

- `FileStream`: Reads and writes data directly to files on disk.
- `MemoryStream`: Reads and writes data in memory (RAM), without requiring a physical file.

**Key Differences between FileStream and MemoryStream:**

|Feature |FileStream | MemoryStream |
|:----------|:-------------|:-----------------
|Namespace  |System.IO     | System.IO |
|Storage    |Disk(file system) | RAM   |
|Performace |Generally slower due to disk I/O| Generally faster |
|Data persistence|Data remains after application|Data is temporary|
|File required| Yes | No |
|Memory usage | Uses a relatively small buffer|Stores data in memory|
|Best suited for|Reading/Writing files | Temporary data processing|
|Common use cases | Longs, documents, large files | API responses, serialization, temporary buffers|

**Example: Write Data using FileStream**

```cs
using System;
using System.IO;
using System.Text;

class Program
{
    static void Main()
    {
        string filePath = @"C:\temp\file.txt";

        using (FileStream fs = new FileStream(
            filePath, FileMode.Create, FileAccess.Write))
        {
            string text = "Hello FileStream";

            byte[] data = Encoding.UTF8.GetBytes(text);

            fs.Write(data, 0, data.Length);
        }

        Console.WriteLine("Data written successfully.");
    }
}
```

**Explanation**

- `FileStream` opens or creates a physical file.
- `FileMode.Create` creates a new file or overwrites an existing one.
- `Encoding.UTF8.GetBytes()` converts text into bytes.
- `fs.Write()` writes those bytes to the file.
- `using` automatically closes and disposes the stream.

**Example: Write and Read using MemoryStream**

```cs
using System;
using System.IO;
using System.Text;

class Program
{
    static void Main()
    {
        using (MemoryStream ms = new MemoryStream())
        {
            string text = "Hello MemoryStream";

            byte[] data = Encoding.UTF8.GetBytes(text);

            // Write data into memory
            ms.Write(data, 0, data.Length);

            // Reset position to beginning
            ms.Position = 0;

            // Read data from memory
            byte[] buffer = new byte[ms.Length];

            ms.Read(buffer, 0, buffer.Length);

            string result = Encoding.UTF8.GetString(buffer);

            Console.WriteLine(result);
        }
    }
}
```

**Explanation**

- `MemoryStream` creates an in-memory stream.
- `Encoding.UTF8.GetBytes()` converts text into bytes.
- `ms.Write()` stores bytes in memory.
- `ms.Position = 0` resets the stream position.
- `ms.Read()` reads bytes from memory.
- `Encoding.UTF8.GetString()` converts bytes back into text.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you copy a file in C#?

The standard way to copy a file in C# is by using the `File.Copy()` method from the `System.IO` namespace.

**1. Using File.Copy() in C#**

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string sourcePath = @"C:\files\source.txt";
        string destinationPath = @"D:\backup\source.txt";

        File.Copy(sourcePath, destinationPath);

        Console.WriteLine("File copied successfully!");
    }
}
```

By default, `File.Copy()` throws an `IOException` if the destination file already exists.

**2. Copy a File and Overwrite an Existing File**

If the destination file already exists, you can overwrite it by passing `true` as the third parameter.

```cs
string source = @"C:\Files\source.txt";
string destination = @"C:\Backup\source.txt";

File.Copy(source, destination, true);
```

Here,

- `true`: Overwrites the destination file if exists.
- `false`: Throws an exception if the destination file exists.

**3. Copy a File with Exception Handling**

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string source = @"C:\Files\source.txt";
        string destination = @"D:\Backup\source.txt";

       try
        {
            if (File.Exists(source))
            {
                File.Copy(source, destination, true);
                Console.WriteLine("File copied successfully!");
            }
            else 
            {
                Console.WriteLine("Source file does not exist.");
            }
        } 
        catch (IOException ex)
        {
            Console.WriteLine($"File error: {ex.Message}");
        }
        catch (UnauthorizedAccessException ex)
        {
            Console.WriteLine($"Access denied: {ex.Message}");
        }
    }
}
```

**4. Copy a File Using FileStream**

```cs
using System.IO;

string source = @"C:\Files\source.txt";
string destination = @"D:\Backup\source.txt";

using FileStream sourceStream = new FileStream(source, FileMode.Open, FileAccess.Read);
using FileStream destinationStream = new FileStream(destination, FileMode.Create, FileAccess.Write);

sourceStream.CopyTo(destinationStream);
```

**When to use FileStream?**

- When you need control over the copying process.
- When copying large files with customized buffering.
- When you need to track copying progress.

**Summary of Methods**

|Method	                 |Best Used For	        |Overwrite Support	    |Async Support|
|:-----------------------|:---------------------|:---------------------|:-----------------------|
|`File.Copy()`	         |Quick, one-line file copies using file paths.|	Yes (`overwrite: true`)|	No|
|`FileInfo.CopyTo()`       |Copying when you already hold a `FileInfo` instance.|	Yes (`overwrite: true`)|	No|
|`FileStream.CopyToAsync()`|Large files in async applications to prevent thread blocking.|	Yes (`File.Create` overwrites)|	Yes|

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you move a file in C#?

The standard way to move or rename a file in C# is by using the `File.Move()` method from the `System.IO` namespace.

**1. Basic Usage:**

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string sourceFile = @"C:\folder\file.txt";
        string destinationFile = @"C:\archive\file.txt";

        // Moves the file (throws an IOException if destinationFile already exists)
        File.Move(sourceFile, destinationFile);
    }
}
```

**2. Move a File and Overwrite an Existing File**

```cs
string sourceFile = @"C:\folder\file.txt";
string destinationFile = @"D:\Backup\file.txt";

File.Move(sourceFile, destinationFile, true);
```

**3. Rename a File using File.Move()**

```cs
string oldPath = @"C:\folder\oldname.txt";
string newPath = @"C:\folder\newname.txt";

File.Move(oldPath, newPath);

Console.WriteLine("File renamed successfully!");
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you read and write binary files in C#?

To read and write binary files in C#, you have two main approaches in the `System.IO` namespace: **`File.WriteAllBytes()` / `File.ReadAllBytes()`** for quick operations on entire files, and **`BinaryWriter` / `BinaryReader`** (paired with `FileStream`) for structured data or large files.

**1. Quick Read & Write (`File.WriteAllBytes` / `File.ReadAllBytes`)**

Use these methods when you want to read or write an entire file as a `byte[]` array in a single line:

```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string filePath = @"C:\folder\data.bin";
        byte[] dataToWrite = { 0x48, 0x65, 0x6C, 0x6C, 0x6F };

        // Write all bytes to the file (creates or overwrites)
        File.WriteAllBytes(filePath, dataToWrite);

        // Read all bytes back into an array
        byte[] readData = File.ReadAllBytes(filePath);
        Console.WriteLine($"Bytes read: {readData.Length}");
    }
}
```

> **Note:** For async code, use `File.WriteAllBytesAsync()` and `File.ReadAllBytesAsync()`.

**2. Structured Data (`BinaryWriter` and `BinaryReader`)**

Use `BinaryWriter` and `BinaryReader` when writing or reading specific primitive data types (`int`, `double`, `bool`, `string`) sequentially in binary format:

```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string filePath = @"C:\folder\player.bin";

        // Writing structured binary data
        using (FileStream fs = new FileStream(filePath, FileMode.Create))
        using (BinaryWriter writer = new BinaryWriter(fs))
        {
            writer.Write(42);            // int (4 bytes)
            writer.Write(99.5);          // double (8 bytes)
            writer.Write(true);          // bool (1 byte)
            writer.Write("PlayerOne");   // length-prefixed string
        }

        // Reading structured binary data (must match the exact write order and types)
        using (FileStream fs = new FileStream(filePath, FileMode.Open))
        using (BinaryReader reader = new BinaryReader(fs))
        {
            int id = reader.ReadInt32();
            double score = reader.ReadDouble();
            bool isActive = reader.ReadBoolean();
            string name = reader.ReadString();

            Console.WriteLine($"{name} (ID: {id}) - Score: {score}, Active: {isActive}");
        }
    }
}
```

**3. Streaming Large Files (`FileStream`)**

For large binary files (such as videos or disk images) where loading the entire file into memory isn\'t practical, read and write in chunks using a `FileStream`:

```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string sourcePath = @"C:\folder\largefile.bin";
        string destPath = @"C:\folder\copy.bin";
        byte[] buffer = new byte[8192]; // 8 KB buffer

        using FileStream readStream = new FileStream(sourcePath, FileMode.Open, FileAccess.Read);
        using FileStream writeStream = new FileStream(destPath, FileMode.Create, FileAccess.Write);

        int bytesRead;
        while ((bytesRead = readStream.Read(buffer, 0, buffer.Length)) > 0)
        {
            writeStream.Write(buffer, 0, bytesRead);
        }
    }
}
```

**Which Approach Should You Choose?**

| Approach | Best Used For | Memory Usage |
| :--- | :--- | :--- |
| **`File.ReadAllBytes` / `WriteAllBytes`** | Small-to-medium files (e.g., images, PDFs) handled as a single byte array. | High (loads whole file into RAM) |
| **`BinaryReader` / `BinaryWriter`** | Custom binary formats containing mixed primitive types (`int`, `string`, `bool`). | Low (reads/writes sequentially) |
| **`FileStream` with buffer** | Very large files processed in chunks. | Very Low (fixed buffer size) |

**Note**: In C#, reading and writing binary files is used to store and retrieve raw bytes directly, bypassing text encoding and formatting overhead

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you work with directories in C#?

In C#, directories (folders) are managed using the `Directory`, `DirectoryInfo`, and `Path` classes available in the `System.IO` namespace. These classes allow you to create, delete, move, rename, search, and retrieve information about directories.

- **`Directory` (Static Class):** Best for one-off operations like checking if a folder exists or creating a single path.
- **`DirectoryInfo` (Instance Class):** Best when performing multiple operations on the same folder or inspecting properties like creation time and parent directories.

**Example: Common Directory Operations**

```csharp
using System;
using System.IO;

string folderPath = @"C:\Temp\MyProject";

// 1. Create a directory (does nothing if it already exists)
Directory.CreateDirectory(folderPath);

// 2. Check if a directory exists
if (Directory.Exists(folderPath))
{
    Console.WriteLine("Folder exists!");
}

// 3. List files and subdirectories (Enumerating is faster for large folders)
foreach (string file in Directory.EnumerateFiles(folderPath, "*.txt"))
{
    Console.WriteLine($"File: {file}");
}

foreach (string subDir in Directory.EnumerateDirectories(folderPath))
{
    Console.WriteLine($"Subfolder: {subDir}");
}

// 4. Move or rename a directory
string newPath = @"C:\Temp\RenamedProject";
if (Directory.Exists(folderPath) && !Directory.Exists(newPath))
{
    Directory.Move(folderPath, newPath);
}

// 5. Delete a directory (true = delete contents recursively)
if (Directory.Exists(newPath))
{
    Directory.Delete(newPath, recursive: true);
}
```

**`Directory` vs. `DirectoryInfo`**

| Feature | `Directory` (Static) | `DirectoryInfo` (Instance) |
| :--- | :--- | :--- |
| **Usage Style** | Direct method calls (`Directory.Exists(path)`) | Object instantiation (`new DirectoryInfo(path)`) |
| **Security Checks** | Performs security/permission checks on every call | Checks permissions once upon instantiation |
| **Metadata Access** | Requires separate method calls (`GetCreationTime`) | Exposed directly as properties (`.CreationTime`, `.Parent`) |
| **Best Use Case** | Simple, single-step folder tasks | Repeated operations or inspecting folder attributes |

**Key Best Practices**

- **Use `EnumerateFiles` over `GetFiles`:** `GetFiles()` loads every file path into memory at once, whereas `EnumerateFiles()` streams them one by one, preventing memory spikes in large directories.
- **Use `Path.Combine`:** Always build folder paths with `Path.Combine("C:", "Temp", "Folder")` instead of string concatenation to handle OS path separators (`\` vs `/`) safely across Windows, Linux, and macOS.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you get the size of a file in C#?

To get the size of a file in C#, use the **`FileInfo.Length`** property from the `System.IO` namespace, which returns the file size in bytes as a `long`.

**1. Using `FileInfo.Length`**

This is the standard and most efficient way to check a file\'s size because it queries the operating system\'s file metadata without opening or reading the file contents.

```csharp
using System;
using System.IO;

string filePath = "file.txt";
FileInfo fileInfo = new FileInfo(filePath);

if (fileInfo.Exists)
{
    long sizeInBytes = fileInfo.Length;
    Console.WriteLine($"File size: {sizeInBytes} bytes");
}
else
{
    Console.WriteLine("File not found.");
}
```

* **Cached metadata.** `FileInfo` caches file attributes when first accessed. If the file changes on disk while you hold the `FileInfo` instance, call `fileInfo.Refresh()` before reading `.Length` again.
* **Exceptions.** Accessing `.Length` on a file that does not exist throws a `FileNotFoundException`. Always verify `.Exists` or wrap the call in a `try-catch` block.

**2. Using `FileStream.Length`**

If you already have an open `FileStream` for reading or writing, check its `Length` property directly instead of creating a separate `FileInfo` object.

```csharp
using System;
using System.IO;

string filePath = @"C:\Data\data.bin";

using (FileStream fs = new FileStream(filePath, FileMode.Open, FileAccess.Read))
{
    long sizeInBytes = fs.Length;
    Console.WriteLine($"Stream size: {sizeInBytes} bytes");
}
```

**3. Converting Bytes to KB, MB, or GB**

Since `.Length` always returns bytes, divide by `1024.0` (for binary units like MiB/MB in Windows) or `1000.0` (for decimal SI units) to display human-readable sizes:

```csharp
long bytes = new FileInfo("video.mp4").Length;

double kilobytes = bytes / 1024.0;
double megabytes = kilobytes / 1024.0;
double gigabytes = megabytes / 1024.0;

Console.WriteLine($"{megabytes:F2} MB");
```

**Summary Comparison**

| Method | Opens File? | Return Type | Best Used When |
| :--- | :--- | :--- | :--- |
| **`FileInfo.Length`** | No | `long` (bytes) | Checking the size of a file by path without reading its contents. |
| **`FileStream.Length`** | Yes | `long` (bytes) | You already have an active `FileStream` open for I/O operations. |
| **`File.ReadAllBytes(path).Length`** | Yes (loads all into RAM) | `int` (bytes) | **Avoid for size checks**—wastes memory and fails on files over 2 GB. |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between `TextReader` and `TextWriter`?

In C#, `TextReader` and `TextWriter` are abstract base classes in the `System.IO` namespace used for sequential character I/O. `TextReader` reads a sequential series of characters (input), while `TextWriter` writes a sequential series of characters (output).

| | `TextReader` | `TextWriter` |
|-|-------------|-------------|
| **Direction** | Read characters/strings | Write characters/strings |
| **Key methods** | `Read`, `ReadLine`, `ReadToEnd`, `ReadBlock` | `Write`, `WriteLine`, `Flush` |
| **Concrete types** | `StreamReader`, `StringReader` | `StreamWriter`, `StringWriter` |
| **Async** | `ReadAsync`, `ReadLineAsync`, `ReadToEndAsync` | `WriteAsync`, `WriteLineAsync`, `FlushAsync` |
| **Null** | `TextReader.Null` (discards reads) | `TextWriter.Null` (discards writes) |

**1. Reading a text file using `TextReader`**

Because `StreamReader` and `StringReader` inherit from `TextReader`, you can write methods that accept TextReader to read from either a file or a string interchangeably:

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        static TextReader reader = new StreamReader("Employee.txt");

        string? line;
        while((line = reader.ReadLine()) != null)
        {
            Console.WriteLine(line);
        }
    }
}

// Output
// Employee Name: Pradeep
// Department: IT
// Location: Bengaluru
```

**2. TextWriter** 

Similarly, accepting `TextWriter` allows your code to write to a file, a string buffer, or `Console.Out` using the exact same logic:

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        using TextWriter writer = new StreamWriter("Employee.txt");

        write.WriteLine("Employee Name: Pradeep");
        write.WriteLine("Department: IT");
        write.WriteLine("Location: Bengaluru");

        Console.WriteLine("File written sucessfully.");
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is a `StringReader` in C#?

In C#, `StringReader` is a class in the `System.IO` namespace that reads character data sequentially from an **in-memory** string. It inherits from the abstract `TextReader` class, allowing you to treat a standard string just like a stream or a file.

**Example:**

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string text = "Hello World! \n Welcome to C#.";

        using (StringReader reader = new StringReader(text))
        {
            string? line;

            while((line = reader.ReadLine()) != null)
            {
                Console.WriteLine(line);
            }
        }
    }
}

// Output:
// Hello World!
// Welcome to C#.
```

**Common Methods of StringReader**

|Method         | Description |
|:--------------|:----------------|
|Read()         |Read the next character. |
|ReadLine()     |Reads one line of text    |
|ReadToEnd()    |Reads all remaining text  |
|Peek()         |Returns the next character without consuming it.|
|ReadAsync()    |Reads characters asynchronously.|
|Dispose()      |Releases resources useed by the reader |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between `XmlReader` and `XmlWriter`?

In C#, `XmlReader` is an abstract class for reading XML data in a fast, forward-only, read-only manner, while `XmlWriter` is an abstract class for generating and writing XML data in a fast, forward-only, write-only manner. Both classes live in the `System.Xml` namespace and process XML as a continuous stream rather than loading the entire document into memory.

**Example: XmlReader in C#**

XmlReader is used to read XML elements and extract their values.

```xml
<Employees>
    <Employee>
        <Id>101</Id>
        <Name>Pradeep</Name>
    </Employee>
    <Employee>
        <Id>102</Id>
        <Name>David</Name>
    </Employee>
</Employees>
```

```cs
using System;
using System.Xml;

class Program
{
    static void Main()
    {
        using XmlReader reader = XmlReader.Create("employees.xml");

        while(reader.Read())
        {
            if(reader.NodeType == XmlNodeType.Element && reader.Name == "Name")
            {
                string name = reader.ReadElementContentAsString();

                Console.WriteLine(name);
            }
        }
    }
}

// Output:
// Pradeep
// David
```

**Example: XmlWriter in C#**

XmlWriter is used to create XML documents programmatically.

```cs
using System;
using System.Xml;

class Program
{
    static void Main()
    {
        XmlWriterSettings settings = new XmlWriterSettings
        {
            Indent = true
        };
        
        using (XmlWriter writer = XmlWriter.Create("employees.xml", settings))
        {
            writer.WriteStartDocument();
            writer.WriteStartElement("Employees");

            writer.WriteStartElement("Employee");
            writer.WriteElementString("Id", "101");
            writer.WriteElementString("Name", "Pradeep");
            writer.WriteEndElement(); // Closes first <Employee>

            writer.WriteStartElement("Employee");
            writer.WriteElementString("Id", "102");
            writer.WriteElementString("Name", "David");
            writer.WriteEndElement(); // Closes second <Employee>

            writer.WriteEndElement(); // Closes <Employees>
            writer.WriteEndDocument();
        }

        Console.WriteLine("Xml file created successfully.");
    }
}
```
Ouput

```xml
<?xml version="1.0" encoding="utf-8"?>
<Employees>
  <Employee>
    <Id>101</Id>
    <Name>Pradeep</Name>
  </Employee>
  <Employee>
    <Id>102</Id>
    <Name>David</Name>
  </Employee>
</Employees>
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is a `JsonReader` in C#?

`JsonReader` in C# is an abstract class provided by `Newtonsoft.Json` that reads JSON data sequentially, token by token. It supports forward-only parsing and is useful for processing large JSON documents efficiently without deserializing the entire JSON structure into objects.

**Example:**

```cs
using System;
using System.IO;
using Newtonsoft.Json;

class Program
{
    static void Main()
    {
        string json = @"{
            ""Id"": 101,
            ""Name"": ""Pradeep"",
            ""Department"": ""IT""
        }";

        using StringReader stringReader = new StringReader(json);
        using JsonReader reader = new JsonTextReader(stringReader);

        while (reader.Read())
        {
            Console.WriteLine(\$"Token: {reader.TokenType}, Value: {reader.Value}");
        }
    }
}
```
**Output**
```
Token: StartObject, Value:
Token: PropertyName, Value: Id
Token: Integer, Value: 101
Token: PropertyName, Value: Name
Token: String, Value: Pradeep
Token: PropertyName, Value: Department
Token: String, Value: IT
Token: EndObject, Value:
```

**Important Methods and Properties**

|Method/Property    | Description           |
|:------------------|:----------------------|
|Read()             |Reads the next JSON token |
|TokenType          |Returns the current token type|
|Value              |Returns the current token value|
|Depth              |Returns the nesting depath|
|Path               |Returns the current JSON path|
|Close()            |Closes the JSON reader|

**Modern Built-in Equivalent in .NET**

If you use built-in `System.Text.Json` instead of `Newtonsoft.Json`, there is no class named `JsonReader`. its low-level, forward-only counterpart is the `Utf8JsonReader` struct, while `JsonSerializer.Deserialize()` handles mapping JSON straight into C# objects.

| Feature | `Newtonsoft.Json.JsonReader` | `System.Text.Json.Utf8JsonReader` |
| --- | --- | --- |
| **Type kind** | Abstract class (`IDisposable`) | Built-in `ref struct` (no NuGet package needed) |
| **Common usage** | Instantiated via `JsonTextReader` over a `TextReader` | Reads UTF-8 bytes directly |
| **Access model** | Forward-only, non-cached token stream | Forward-only, low-allocation token stream |
| **High-level alternative** | `JsonConvert.DeserializeObject` | `JsonSerializer.Deserialize()` |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between `DataContractSerializer` and `XmlSerializer`?

In C#, `DataContractSerializer` and `XmlSerializer` are used to convert C# objects into XML (serialization) and convert XML back into C# objects (deserialization). However, they differ in how they handle XML structure, attributes, performance, and object types.

**Key Differences**

| Feature | `XmlSerializer` | `DataContractSerializer` |
| :--- | :--- | :--- |
| **Namespace** | `System.Xml.Serialization` | `System.Runtime.Serialization` |
| **Opt-in/out** | Opt-out (`[XmlIgnore]`) | Opt-in with `[DataContract]` / `[DataMember]` (opt-out on unmarked types) |
| **Private members** | Not serialized | Supported with `[DataMember]` |
| **Inheritance** | Uses `[XmlInclude]` | Uses `[KnownType]` / `KnownTypes` |
| **XML output** | More customizable (element names, attributes) | Less customizable, strict element order |
| **Performance** | Slightly slower (generates serialization assemblies; flexible schema mapping) | Faster (optimized, predictable contract model) |
| **Null handling** | Omits null elements by default | Serializes null with `i:nil="true"` |
| **Interfaces** | Cannot serialize directly | Cannot serialize directly |
| **Modern recommendation** | Use `System.Text.Json` for JSON APIs | Use `System.Text.Json` for JSON APIs |

**1. Example: XmlSerializer**

`XmlSerializer` is commonly used when you need control over the XML structure.

```cs
using System;
using System.IO;
using System.Xml.Serialization;

[XmlRoot("Employee")]
public class Employee
{
    [XmlElement("EmployeeId")]
    public int Id { get; set; }

    [XmlElement("EmployeeName")]
    public string Name { get; set; }
}

class Program
{
    static void Main()
    {
        Employee emp = new Employee
        {
            Id = 101,
            Name = "Pradeep"
        };

        XmlSerializer serializer = new XmlSerializer(typeof(Employee));

        using (StringWriter writer = new StringWriter())
        {
            serializer.Serialize(writer, emp);

            Console.WriteLine(writer.ToString());
        }
    }
}
```
**Output**
```xml
<?xml version="1.0" encoding="utf-16"?>
<Employee xmlns:xsi="http://w3.org" xmlns:xsd="http://w3.org">
  <EmployeeId>101</EmployeeId>
  <EmployeeName>Pradeep</EmployeeName>
</Employee>
```

**Exmple: DataContractSerializer**

`DataContractSerializer` is useful when you want to explicitly define which members are serialized.

```cs
using System;
using System.IO;
using System.Runtime.Serialization;
using System.Text;

[DataContract]
public class Employee
{
    [DataMember]
    public int Id { get; set; }

    [DataMember]
    public string Name { get; set; }

    [DataMember]
    public string Department { get; set; }
}

class Program
{
    static void Main()
    {
        Employee emp = new Employee
        {
            Id = 101,
            Name = "Pradeep",
            Department = "IT"
        };

        DataContractSerializer serializer = new DataContractSerializer(typeof(Employee));

        using (MemoryStream stream = new MemoryStream())
        {
            serializer.WriteObject(stream, emp);

            Console.WriteLine(Encoding.UTF8.GetString(stream.ToArray()));
        }
    }
}
```
**Output**
```xml
<Employee xmlns="http://schemas.datacontract.org/2004/07/" xmlns:i="http://w3.org">
    <Id>101</Id>
    <Name>Pradeep</Name>
    <Department>IT</Department>
</Employee>
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is Serialization?

**Serialization in C#** is the process of converting an in-memory object into a stream of bytes or text so you can store it (in a file, database, or cache) or send it across a network. **Deserialization** is the reverse process: reading that stored or transmitted data back into a live object in memory.

**Why It Is Used**

- **Persistence:** Saves application state, user settings, or records to disk or a database so they survive after the program closes.
- **Network communication:** Turns C# objects into payloads that web APIs, message queues, and microservices can send over HTTP or sockets.
- **Caching:** Stores precomputed objects in distributed caches (such as Redis) as JSON or binary bytes for fast retrieval.
- **Deep copying:** Serializing and deserializing an object graph creates an independent copy without shared references, though manual cloning is usually faster.

**Common Formats and Built-in Options**

- **JSON (`System.Text.Json`):** The default choice in modern .NET for web APIs, config files, and cross-platform data exchange. It produces compact, human-readable text.
- **XML (`XmlSerializer` and `DataContractSerializer`):** Used when integrating with legacy enterprise systems, SOAP services, or schemas that require strict XML structure.
- **Binary (`protobuf-net` or `MessagePack`):** Used when payload size and speed matter more than human readability. Legacy runtime formatters like `BinaryFormatter` and `SoapFormatter` are unsafe for untrusted input and deprecated.

**Example: JSON Serialization**

C# provides the `System.Text.Json` namespace for JSON serialization and deserialization.

**Step 1: Create an Employee Class**

```csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public double Salary { get; set; }
}
```

**Step 2: Serialization (Object --> JSON)**

```cs
using System;
using System.Text.Json;

Employee emp = new Employee
{
    Id = 101,
    Name = "Pradeep",
    Salary = 50000
};

string json = JsonSerializer.Serialize(emp, new JsonSerializerOptions
{
    WriteIndented = true
});

Console.WriteLine(json);
```
**Output**
```json
{
    "Id": 101,
    "Name": "Pradeep",
    "Salary": 50000
}
```
**Step 3: Deserialization (JSON --> Object)**

```cs
using System;
using System.Text.Json;

string json = """
{ 
    "Id": 101,
    "Name": "Pradeep",
    "Salary": 50000
}
""";

// Convert JSON to Employee object
Employee? emp = JsonSerializer.Deserialize<Employee>(json);

if(emp != null)
{
    Console.WriteLine(emp.Id);
    Console.WriteLine(emp.Name);
    Console.WriteLine(emp.Salary);
}
```
**output**
```
101
Pradeep
50000
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you use the `Path` class in C# to work with file paths?

The `Path` class in C# is part of the `System.IO` namespace. It provides methods for working with file and directory paths.

It can be use to:

- Combine directory and file paths
- Extract file names and extensions
- Get directory names
- Change file extensions
- Generate temporary file paths
- Work with relative and absolute paths

**Example 1: Combine file paths**

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string folder = @"C:\Users\Pradeep\Documents";
        string fileName = "report.txt";

        string fullPath = Path.Combine(folder, fileName);
        Console.WriteLine(fullPath);
    }
}

// Output (on Windows)
// C:\Users\Pradeep\Documents\report.txt
```

**Example 2: Get the file name**

```cs
string path = @"C:\Users\Pradeep\Documents\report.txt";

string fileName = Path.GetFileName(path);

Console.WriteLine(fileName);

// Output
// report.txt
```

**Example: 3: Get the file extension**

```cs
string path = @"C:\Users\Pradeep\Documents\report.txt";

string extension = Path.GetExtension(path);

Console.WriteLine(extension);

// Output
// .txt
```

**Commonly used `Path` methods**

| Method | Description |
| :--- | :--- |
| `Path.Combine()` | Combines multiple path segments |
| `Path.GetFileName()` | Gets the file name with extension |
| `Path.GetFileNameWithoutExtension()` | Gets the file name without extension |
| `Path.GetExtension()` | Gets the file extension (including the leading `.`) |
| `Path.GetDirectoryName()` | Gets the directory portion of a path |
| `Path.GetFullPath()` | Converts a relative path to an absolute path |
| `Path.GetRelativePath(relativeTo, path)` | Gets a relative path from `relativeTo` to `path` |
| `Path.GetTempPath()` | Gets the temporary directory path |
| `Path.GetTempFileName()` | Creates a zero-byte temp file on disk and returns its path |
| `Path.ChangeExtension()` | Returns a path string with a changed extension (does not rename files on disk) |
| `Path.GetRandomFileName()` | Generates a random file or folder name string |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between the `File` and `FileInfo` classes in C#?

Both classes operate on files, but `File` provides **static methods** for one-off operations while `FileInfo` is an **instance class** that caches file metadata and is more efficient for multiple operations on the same file.

**Example 1: Using the File Class**

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        // Assumes C:\Files already exists
        string path = @"C:\Files\sample.txt";

        // Create and write to file
        File.WriteAllText(path, "Hello C#");

        // Read file content
        string content = File.ReadAllText(path);
        Console.WriteLine(content);

        // Check whether file exists
        if (File.Exists(path))
        {
            Console.WriteLine("File exists");
        }

        // Copy file
        File.Copy(path, @"C:\Files\backup.txt", true);

        // Delete file
        File.Delete(path);
    }
}

// Output:
// Hello C#
// File exists
```

**Example 2: Using FileInfo Class**

```cs
using System;
using System.IO;

class Program
{
    static void Main()
    {
        // Assumes C:\Files already exists
        string path = @"C:\Files\sample.txt";

        // Create FileInfo object
        FileInfo fileInfo = new FileInfo(path);

        // Create and write to file
        using (StreamWriter writer = fileInfo.CreateText())
        {
            writer.WriteLine("Hello C#");
        }

        // Check file existence
        if (fileInfo.Exists)
        {
            Console.WriteLine("File Name: " + fileInfo.Name);
            Console.WriteLine("File Size: " + fileInfo.Length);
            Console.WriteLine("Extension: " + fileInfo.Extension);
            Console.WriteLine("Created On: " + fileInfo.CreationTime);
        }

        // Copy file
        fileInfo.CopyTo(@"C:\Files\backup.txt", true);

        // Delete file
        fileInfo.Delete();
    }
}

// Output:
// File Name: sample.txt
// File Size: 10
// Extension: .txt
// Created On: 12/12/2026 10:10:00 AM
```

**Common File and FileInfo Operations**

| **Operation** | **`File` (static)** | **`FileInfo` (instance)** |
| :--- | :--- | :--- |
| Check existence | `File.Exists(path)` | `fileInfo.Exists` (property) |
| Create file  | `File.Create(path)` | `fileInfo.Create()` |
| Copy file | `File.Copy(src, dest, overwrite)` | `fileInfo.CopyTo(dest, overwrite)` |
| Move / rename file | `File.Move(src, dest, overwrite)` | `fileInfo.MoveTo(dest, overwrite)` |
| Delete | `File.Delete(path)` | `fileInfo.Delete()` |
| Size in bytes | Not built in (use `FileInfo`) | `fileInfo.Length` (property) |
| Get file creation time | `File.GetCreationTime(path)`  | `fileInfo.CreationTime` (get/set property) |

**File vs FileInfo:**

| Aspect | `File` (static) | `FileInfo` (instance) |
|--------|-----------------|----------------------|
| Type | Static utility class | Instance class |
| Security checks | Per call | Once at construction |
| Multiple ops on same file | Repeated security checks | More efficient |
| Metadata caching | No | Yes (call `Refresh()` to update) |
| Best for | One-off operations | Multiple ops on the same file |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you perform asynchronous file I/O in C#?

In C#, asynchronous file I/O allows you to read, write, and process files without blocking the calling thread while the I/O operation is in progress.

It is implemented using:

- `async` and `await` keywords
- `Task` and `Task<T>`
- `System.IO` asynchronous methods
- `FileStream` with asynchronous operations

**Example 1: Reading a file asynchronously**

```cs
using System;
using System.IO;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        // Assumes sample.txt exists and contains the text below
        string path = "sample.txt";
        string content = await File.ReadAllTextAsync(path);

        Console.WriteLine(content);
    }
}

// Output
// Welcome to C# Asynchronous Programming
```

**Example 2: Writing to a file asynchronously**

```cs
using System;
using System.IO;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        string path = "sample.txt";
        string content = "Hello from Async File I/O";

        await File.WriteAllTextAsync(path, content);

        Console.WriteLine("File written successfully");
    }
}

// Output
// File written successfully
```

**Example 3: Read a File Asynchronously**

```cs
using System;
using System.IO;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        // Assumes sample.txt already exists
        string path = "sample.txt";

        await using FileStream fs = new FileStream(
            path,
            FileMode.Open,
            FileAccess.Read,
            FileShare.Read,
            bufferSize: 4096,
            useAsync: true
        );

        byte[] buffer = new byte[4096];
        int bytesRead;

        while ((bytesRead = await fs.ReadAsync(buffer, 0, buffer.Length)) > 0)
        {
            Console.WriteLine(\$"Read {bytesRead} bytes");
        }
    }
}

// Output (for a 25-byte file, such as "Hello from Async File I/O" from Example 2)
// Read 25 bytes
```

**Sync vs async file I/O:**

| Aspect | Synchronous | Asynchronous |
| :--- | :--- | :--- |
| Thread blocking | Blocks caller | Frees caller thread |
| Scalability | Lower (1 thread held per op) | Higher (frees thread-pool threads) |
| Code complexity | Simple | Requires `async`/`await` |
| Use in ASP.NET Core | Avoid | Prefer for I/O-bound requests |
| Use in Console/scripts | Acceptable | Optional |

**Async file I/O approaches:**

| **Approach** | **API** | **Memory profile** | **True async OS flag** | **Best fit** |
| :--- | :--- | :--- | :--- | :--- |
| Whole-file helper | `File.ReadAllTextAsync` / `WriteAllBytesAsync` | Loads full file | Built in | Small config, JSON, or text files |
| Streaming lines | `File.ReadLinesAsync` | One line at a time | Built in | Large logs or CSV files |
| Async stream | `FileStream` + `FileStreamOptions` | Fixed buffer (e.g., 64 KB) | `FileOptions.Asynchronous` | Large binary copies or custom chunking |
| Text reader/writer | `StreamReader` / `StreamWriter` on `FileStream` | Buffered text | Inherited from `FileStream` | Formatted text streaming with custom encoding |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## # 8. REGULAR EXPRESSION

<br>

## Q. What is a regular expression in C# and what is it used for?

A **regular expression (regex)** in C# is a pattern of characters used to search, match, extract, or replace specific sequences of text within a string, handled primarily through the **Regex class** in the `System.Text.RegularExpressions` namespace.

**Common use cases:**

| Use case | Example pattern |
|----------|----------------|
| Validate email | `^[\w\.-]+@[\w\.-]+\.\w{2,}$` |
| Validate phone | `^\+?[\d\s\-()]{7,15}$` |
| Extract dates | `\d{4}-\d{2}-\d{2}` |
| Parse log files | Named capture groups |
| Find/replace text | `Regex.Replace` |
| Split on patterns | `Regex.Split` |
| Scrape HTML/JSON | (use with caution) |

**Example 1: Validate an Email Address**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string email = "pradeep@gmail.com";
        string pattern = @"^[\w.-]+@[\w.-]+\.[a-zA-Z]{2,}\$";
        bool isValid = Regex.IsMatch(email, pattern);

        Console.WriteLine(isValid);
    }
}

// Output
// True
```

**Explanation**

- `^`: Start of the string
- `[\w.-]+`: One or more word characters, dots, or hyphens (username)
- `@`: Matches the `@` symbol
- `[\w.-]+`: One or more word characters, dots, or hyphens (domain name)
- `\.`: Matches a literal dot
- `[a-zA-Z]{2,}`: Matches at least two letters
- `$`: End of the string

**Example 2: Extract Numbers from a String**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "Order123 Product456";

        MatchCollection matches = Regex.Matches(input, @"\d+");

        foreach (Match match in matches)
        {
            Console.WriteLine(match.Value);
        }
    }
}

// Output
// 123
// 456
```

**Example 3: Replace Text Using Regex**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "Hello123World456";
        string result = Regex.Replace(input, @"\d+", "");
        
        Console.WriteLine(result);
    }
}

// Output
// HelloWorld
```

**Important Regex Methods in C#**

| Method | Purpose |
|:-------|:--------|
| `Regex.IsMatch()` | Checks whether a pattern exists |
| `Regex.Match()` | Returns the first matching occurrence |
| `Regex.Matches()` | Returns all matching occurrences |
| `Regex.Replace()` | Replaces matching text |
| `Regex.Split()` | Splits a string based on a pattern |

**Common Regular Expression Patterns**

| Pattern | Meaning | Example |
|:--------|:--------|:--------|
| `\d` | Any digit | `5` |
| `\d+` | One or more digits | `123` |
| `\w` | Word character | `A`, `5`, `_` |
| `\s` | Whitespace character | Space, tab |
| `[a-z]` | Lowercase letter | `a` |
| `[A-Z]` | Uppercase letter | `B` |
| `^` | Start of string | |
| `$` | End of string | |
| `.` | Any character except newline by default | |
| `*` | Zero or more occurrences | |
| `+` | One or more occurrences | |
| `{3}` | Exactly three occurrences | |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you match a pattern in a string using regular expressions in C#?

To match a pattern in a string in C#, use the static methods of the `Regex` class (`System.Text.RegularExpressions`), specifically `Regex.IsMatch()` to check if a match exists, `Regex.Match()` to get the first match, or `Regex.Matches()` to get all matches.

**Example 1: Using `Regex.IsMatch()`**

The `Regex.IsMatch()` method checks whether a string matches a specified pattern.

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "Hello123";
        string pattern = @"\d+";

        bool result = Regex.IsMatch(input, pattern);

        Console.WriteLine(result); // True
    }
}
```

**Example 2: Using `Regex.Match()`**

The `Regex.Match()` method finds the first occurrence of a pattern in a string.

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "My age is 30 and salary is 50000";
        Match match = Regex.Match(input, @"\d+");

        if (match.Success)
        {
            Console.WriteLine(match.Value); // 30
        }
    }
}
```

**Example 3: Using `Regex.Matches()`**

The `Regex.Matches()` method finds all occurrences of a pattern in a string.

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "My age is 30 and salary is 50000";

        MatchCollection matches = Regex.Matches(input, @"\d+");

        foreach (Match match in matches)
        {
            Console.WriteLine(match.Value);
        }
    }
}

// Output
// 30
// 50000
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you replace text in a string using regular expressions in C#?

To replace text in a string using regular expressions in C#, use the `Regex.Replace()` method from the `System.Text.RegularExpressions` namespace. It searches an input string for all occurrences that match a pattern and returns a new string with those matches replaced (since strings in C# are immutable).

**Syntax**

```cs
Regex.Replace(input, pattern, replacement);
```

**Example 1: Replace Digits in a String**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "Hello123World456";
        string result = Regex.Replace(input, @"\d+", "XXX");

        Console.WriteLine(result); // HelloXXXWorldXXX
    }
}
```

**Example 2: Remove Special Characters**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "Hello@World#2026!";
        string result = Regex.Replace(input, @"[^a-zA-Z0-9]", "");

        Console.WriteLine(result); // HelloWorld2026
    }
}
```

**Example 3: Case-Insensitive Replacement**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "Hello hello HELLO";
        string result = Regex.Replace(input, "hello", "Hi", RegexOptions.IgnoreCase);

        Console.WriteLine(result); // Hi Hi Hi
    }
}
```

**Example 4: Replace Using Capture Groups**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "2026-12-25";
        string result = Regex.Replace(input, @"(\d{4})-(\d{2})-(\d{2})", "\$3/\$2/\$1");

        Console.WriteLine(result); // 25/12/2026
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are some common use cases for regular expressions in C#?

In C#, regular expressions are primarily used for **validating input formats, extracting structured data from text, cleaning or masking strings, and splitting text on complex delimiters** using the `Regex` class in the `System.Text.RegularExpressions` namespace.

**1. Input Format Validation**

Verify that user-submitted data follows strict structural rules before saving or processing it (such as email addresses, phone numbers, postal/PIN codes, URLs, and strong password rules).

**Example: Validate a 6-Digit PIN Code**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string pin = "560001";
        bool isValidPin = Regex.IsMatch(pin, @"^[1-9]\d{5}$");

        Console.WriteLine(isValidPin); // True
    }
}
```

**2. Data Extraction & Scraping**

Pull specific values such as dates, invoice numbers, currency amounts, or hyperlinks out of unstructured text or documents without manually slicing strings.

**Example: Extract Dates from Text**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string text = "Due: 2026-12-25 and 2027-01-15";
        MatchCollection dates = Regex.Matches(text, @"\d{4}-\d{2}-\d{2}");

        foreach (Match date in dates)
        {
            Console.WriteLine(date.Value);
        }
    }
}

// Output
// 2026-12-25
// 2027-01-15
```

**3. Log File & Text Parsing**

Break down structured or semi-structured lines such as server logs or stack traces into readable fields using **named capture groups** (`(?<name>...)`).

**Example: Parse a Log Entry**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string log = "[ERROR] 2026-12-25: Connection timeout";
        Match match = Regex.Match(log, @"\[(?<level>\w+)\]\s+(?<date>\d{4}-\d{2}-\d{2}):\s+(?<msg>.+)");

        if (match.Success)
        {
            Console.WriteLine($"Level: {match.Groups["level"].Value}"); // ERROR
            Console.WriteLine($"Date: {match.Groups["date"].Value}");   // 2026-12-25
            Console.WriteLine($"Msg: {match.Groups["msg"].Value}");     // Connection timeout
        }
    }
}
```

**4. Data Cleaning, Sanitization & Masking**

Normalize messy strings or hide sensitive information before displaying or logging it such as collapsing multiple spaces into one, stripping special characters, or masking digits.

**Example: Collapse Extra Whitespace**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string messy = "Too    many   spaces";
        string clean = Regex.Replace(messy, @"\s+", " ");

        Console.WriteLine(clean); // Too many spaces
    }
}
```

**5. Splitting Strings on Complex Delimiters**

Split a string into an array when separators vary (such as commas, semicolons, or mixed whitespace) where `string.Split()` falls short.

**Example: Split on Commas or Semicolons with Optional Spaces**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "apple, banana; orange , grape";
        string[] items = Regex.Split(input, @"\s*[,;]\s*");

        foreach (string item in items)
        {
            Console.WriteLine(item);
        }
    }
}

// Output
// apple
// banana
// orange
// grape
```

**6. Search-and-Replace Transformations**

Reformat text patterns such as converting date formats (`YYYY-MM-DD` to `DD/MM/YYYY`), converting `camelCase` to `snake_case`, or auto-linking URLs in plain text.

**Example: Reformat Date from YYYY-MM-DD to DD/MM/YYYY**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "2026-12-25";
        string formatted = Regex.Replace(input, @"(\d{4})-(\d{2})-(\d{2})", "$3/$2/$1");

        Console.WriteLine(formatted); // 25/12/2026
    }
}
```

**Summary of Common Use Cases**

| Use Case | Primary C# Method | Example Scenario |
| :--- | :--- | :--- |
| **Input Validation** | `Regex.IsMatch()` | Checking email, password, or PIN format |
| **Data Extraction** | `Regex.Matches()` | Pulling all order IDs or dates from text |
| **Log Parsing** | `Regex.Match()` | Extracting timestamp, level, and message |
| **Sanitization / Masking** | `Regex.Replace()` | Collapsing whitespace or removing special characters |
| **Complex Splitting** | `Regex.Split()` | Splitting text separated by mixed punctuation |
| **Text Transformation** | `Regex.Replace()` | Reformatting dates or text patterns with capture groups |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you validate an email address using regular expressions in C#?

In C#, you can validate an email address using Regular Expressions (`Regex`) from the `System.Text.RegularExpressions` namespace. The `Regex.IsMatch()` method checks whether an email address matches a specified pattern.

**Example 1: Email Validation using Regex**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string email = "test@gmail.com";
        string pattern = @"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}\$";

        bool isValid = Regex.IsMatch(
            email,
            pattern,
            RegexOptions.None,
            TimeSpan.FromMilliseconds(250));

        if (isValid)
        {
            Console.WriteLine("Valid Email Address");
        }
        else
        {
            Console.WriteLine("Invalid Email Address");
        }
    }
}

// Output
// Valid Email Address
```

**Explanation of the Regex Pattern**

| Regex Component | Description |
|:----------------|:------------|
| `^` | Beginning of the string |
| `[a-zA-Z0-9._%+-]+` | Allows letters, numbers, and certain special characters |
| `@` | Requires the `@` symbol |
| `[a-zA-Z0-9.-]+` | Matches the domain name |
| `\.` | Matches the literal dot (`.`) |
| `[a-zA-Z]{2,}` | Requires at least two letters for the domain extension |
| `$` | End of string |

**Example 2: Using MailAddress in C#**

```cs
using System;
using System.Net.Mail;

public static bool IsValidEmail(string email)
{
    if (string.IsNullOrWhiteSpace(email))
    {
        return false;
    }

    string trimmed = email.Trim();

    try
    {
        var address = new MailAddress(trimmed);
        return address.Address == trimmed;
    }
    catch (FormatException)
    {
        return false;
    }
}
```

**Regex vs MailAddress**

| Aspect | Regex | MailAddress |
|:-------|:------|:------------|
| Approach | Uses pattern matching | Uses .NET email address parsing |
| Flexibility | Allows custom validation rules | Handles more email address formats |
| Best fit | Good for simple format checks | Better for general email syntax parsing |
| Maintenance | Requires maintaining the pattern | Built into .NET |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you extract groups from a match using regular expressions in C#?

In C#, you can extract groups from a regular expression match using the **`Groups` property of the `Match` class**. Groups allow you to extract specific parts of a matched string using parentheses `()` in a regular expression.

**Example 1: Extract Groups using `Regex.Match()`**

```csharp
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "25-12-2026";
        string pattern = @"(\d{2})-(\d{2})-(\d{4})";
        Match match = Regex.Match(input, pattern);

        if (match.Success)
        {
            Console.WriteLine("Full Match: " + match.Value);
            Console.WriteLine("Day: " + match.Groups[1].Value);
            Console.WriteLine("Month: " + match.Groups[2].Value);
            Console.WriteLine("Year: " + match.Groups[3].Value);
        }
    }
}

// Output:
// Full Match: 25-12-2026
// Day: 25
// Month: 12
// Year: 2026
```

**Example 2: Extract Groups using Named Groups**

```csharp
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "25-12-2026";
        string pattern = @"(?<Day>\d{2})-(?<Month>\d{2})-(?<Year>\d{4})";
        Match match = Regex.Match(input, pattern);

        if (match.Success)
        {
            Console.WriteLine("Day: " + match.Groups["Day"].Value);
            Console.WriteLine("Month: " + match.Groups["Month"].Value);
            Console.WriteLine("Year: " + match.Groups["Year"].Value);
        }
    }
}

// Output:
// Day: 25
// Month: 12
// Year: 2026
```

**Example 3: Extract Multiple Matches using `Regex.Matches()`**

```csharp
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "John:25, David:30, Robert:35";
        string pattern = @"(\w+):(\d+)";
        MatchCollection matches = Regex.Matches(input, pattern);

        foreach (Match match in matches)
        {
            Console.WriteLine("Name: " + match.Groups[1].Value);
            Console.WriteLine("Age: " + match.Groups[2].Value);
            Console.WriteLine();
        }
    }
}

// Output:
// Name: John
// Age: 25
//
// Name: David
// Age: 30
//
// Name: Robert
// Age: 35
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you handle case sensitivity in regular expressions in C#?

By default, regular expressions in C# are case-sensitive. You can perform case-insensitive matching using `RegexOptions.IgnoreCase` or the inline modifier `(?i)`. You can also use `(?-i)` to disable case-insensitive matching for specific portions of a pattern.

**Example 1: Default Behavior (Case-Sensitive Matching)**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "Hello World";
        string pattern = "hello";
        bool result = Regex.IsMatch(input, pattern);

        Console.WriteLine(result); // False
    }
}
```

**Example 2: Case-Insensitive Matching using `RegexOptions.IgnoreCase`**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "Hello World";
        string pattern = "hello";
        bool result = Regex.IsMatch(input, pattern, RegexOptions.IgnoreCase);

        Console.WriteLine(result); // True
    }
}
```

**Example 3: Using the Inline Modifier `(?i)`**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "WELCOME to C#";
        string pattern = "(?i)welcome";
        bool result = Regex.IsMatch(input, pattern);

        Console.WriteLine(result); // True
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you create a precompiled Regex object in .NET?

In .NET, you create a precompiled regular expression either at build time using the `[GeneratedRegex]` attribute (recommended for .NET 7+) or at runtime by passing `RegexOptions.Compiled` to the `Regex` constructor.

**Example 1: Creating a Compiled Regex Object**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        // Create a compiled Regex object
        Regex regex = new Regex(@"\d+", RegexOptions.Compiled);
        string input = "Order123";

        // Check whether the string contains digits
        bool isMatch = regex.IsMatch(input);

        Console.WriteLine(isMatch); // True
    }
}
```

**Example 2: Reusing a Compiled Regex Object**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    // Compile once and reuse
    private static readonly Regex regex = new Regex(@"^\d{10}\$", RegexOptions.Compiled);

    static void Main()
    {
        Console.WriteLine(regex.IsMatch("9876543210")); // True
        Console.WriteLine(regex.IsMatch("987654321A")); // False
    }
}
```

**Example 3: Using `GeneratedRegex` (.NET 7+)**

Starting with .NET 7, Microsoft introduced `GeneratedRegexAttribute`, which generates regex implementation code at compile time.

```cs
using System;
using System.Text.RegularExpressions;

partial class Program
{
    [GeneratedRegex(@"^\d{10}\$")]
    private static partial Regex MobileNumberRegex();

    static void Main()
    {
        Console.WriteLine(MobileNumberRegex().IsMatch("9876543210")); // True
    }
}
```

**Advantages of `[GeneratedRegex]`:**

- Regex implementation is generated during compilation
- Avoids runtime regex compilation overhead
- Improves startup performance
- Supports compile-time diagnostics
- Ideal for frequently executed regex patterns

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are regex quantifiers and character classes in C#?

In C# regular expressions, **character classes** define *which* characters can match at a single position, while **quantifiers** specify *how many times* that character or group must repeat.

**1. Character Classes**

A character class matches a single character from a defined set or category.

**Custom Character Classes (`[...]`)**

| Syntax | Meaning | Example Match |
| :--- | :--- | :--- |
| `[abc]` | Matches `a`, `b`, or `c` | `"b"` |
| `[^abc]` | Negated: matches any character *except* `a`, `b`, or `c` | `"z"` |
| `[a-z]` | Character range: matches any lowercase letter `a` through `z` | `"m"` |
| `[A-Za-z0-9]` | Matches any alphanumeric ASCII character | `"7"` |

**Shorthand Character Classes**

| Syntax | Meaning | Equivalent To |
| :--- | :--- | :--- |
| `\d` | Any decimal digit | `[0-9]` (plus Unicode digits by default) |
| `\D` | Any non-digit character | `[^0-9]` |
| `\w` | Any word character (letters, digits, underscore) | `[a-zA-Z0-9_]` (plus Unicode letters) |
| `\W` | Any non-word character | `[^a-zA-Z0-9_]` |
| `\s` | Any whitespace character (space, tab, newline) | `[ \t\r\n\f\v]` |
| `\S` | Any non-whitespace character | `[^ \t\r\n\f\v]` |
| `.` | Any character except newline (`\n`) | — |

**2. Quantifiers**

Quantifiers apply to the immediately preceding character, character class, or group `(...)`.

| Quantifier | Meaning | Example (`a` repeated) |
| :--- | :--- | :--- |
| `*` | **0 or more** times | `""`, `"a"`, `"aaa"` |
| `+` | **1 or more** times | `"a"`, `"aaa"` |
| `?` | **0 or 1** time (optional) | `""`, `"a"` |
| `{n}` | **Exactly** `n` times | `a{3}` matches `"aaa"` |
| `{n,}` | **At least** `n` times | `a{2,}` matches `"aa"`, `"aaaa"` |
| `{n,m}` | **Between** `n` and `m` times | `a{2,4}` matches `"aa"`, `"aaa"`, `"aaaa"` |

**Greedy vs. Lazy Quantifiers**

- **Greedy (Default):** Matches as *much* text as possible (e.g., `.*`).
- **Lazy (`?` suffix):** Matches as *little* text as possible (e.g., `.*?`).

**Example**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string mobileNumber = "9876543210";
        string pattern = @"^[6-9][0-9]{9}$";
        bool isValid = Regex.IsMatch(mobileNumber, pattern);

        Console.WriteLine(isValid); // True
    }
}
```

**Pattern Explanation**

| Pattern | Meaning |
| :--- | :--- |
| `^` | Beginning of the string |
| `[6-9]` | First digit must be between 6 and 9 |
| `[0-9]` | Matches a digit between 0 and 9 |
| `{9}` | Exactly nine occurrences |
| `\$` | End of the string |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you use named capturing groups and `Regex.Split` in C#?

**Named groups** (`(?<name>pattern)`) allow you to refer to captured substrings by name instead of index, making patterns more readable and maintainable. **`Regex.Split`** divides a string at each match of a pattern.

**Example 1: Named Capturing Groups**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "Name: Alice, Age: 25";
        string pattern = @"Name: (?<Name>\w+), Age: (?<Age>\d+)";

        Match match = Regex.Match(input, pattern);

        if (match.Success)
        {
            Console.WriteLine(match.Groups["Name"].Value); // Alice
            Console.WriteLine(match.Groups["Age"].Value);  // 25
        }
    }
}
```

**Example 2: Regex.Split()**

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string input = "one, two; three four";

        // Split by comma, semicolon, or space
        string[] words = Regex.Split(input, @"[,;\s]+");

        foreach (string word in words)
        {
            Console.WriteLine(word);
        }
    }
}

// Output:
// one
// two
// three
// four
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are lookahead and lookbehind assertions in regular expressions?

In C#, Lookahead and Lookbehind are special regular expression constructs called **lookaround assertions**. They allow you to check whether a specific pattern exists before or after a particular position without including that pattern in the match. These are also called **zero-width assertions** because they check conditions without consuming characters.

**1. The 4 Types of Lookarounds**

| Type | Syntax | Meaning |
| :--- | :--- | :--- |
| **Positive Lookahead** | `(?=...)` | Succeeds if the subpattern matches **immediately after** the current position |
| **Negative Lookahead** | `(?!...)` | Succeeds if the subpattern **does not** match immediately after |
| **Positive Lookbehind** | `(?<=...)` | Succeeds if the subpattern matches **immediately before** the current position |
| **Negative Lookbehind** | `(?<!...)` | Succeeds if the subpattern **does not** match immediately before |

**Example 1: Lookahead (`(?=...)` and `(?!...)`)**

Useful when you want to extract a value based on what follows it, without capturing the suffix.

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string text = "100USD 200EUR 300USD";

        // Positive lookahead: match digits ONLY if followed by "USD"
        foreach (Match m in Regex.Matches(text, @"\d+(?=USD)"))
        {
            Console.WriteLine(m.Value); // Output: 100, 300
        }

        // Negative lookahead: match digits NOT followed by "USD"
        foreach (Match m in Regex.Matches(text, @"\b\d+\b(?!USD)"))
        {
            Console.WriteLine(m.Value); // Output: 200
        }
    }
}
```

**Example 2: Lookbehind (`(?<=...)` and `(?<!...)`)**

Useful when you want to extract a value based on a prefix (like a currency symbol or label), without including the prefix in the match.

```cs
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string prices = "Price: ₹500, Discount: 50";

        // Positive lookbehind: match digits preceded by "₹"
        Match price = Regex.Match(prices, @"(?<=₹)\d+");
        Console.WriteLine(price.Value); // Output: 500

        // Negative lookbehind: match standalone numbers NOT preceded by "₹"
        Match discount = Regex.Match(prices, @"(?<!₹)\b\d+\b");
        Console.WriteLine(discount.Value); // Output: 50
    }
}
```

**Key Advantage of .NET Lookbehinds**

Unlike many regex engines that restrict lookbehinds to fixed-length strings, **.NET supports variable-length lookbehinds** (including `*`, `+`, and alternations of different lengths like `(?<=Mr\.|Mrs\.)\s+\w+`).

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## # 9. EXCEPTION HANDLING

<br>

## Q. What is exception handling in C# and why is it important?

**Exception handling** in C# is a structured mechanism for catching and responding to runtime errors (objects derived from `System.Exception`) so a program can recover, clean up resources, or fail safely instead of crashing abruptly.

**Why it matters:**
- Prevents unhandled crashes from terminating the application
- Separates error-handling code from normal logic
- Provides structured information (stack trace, message, inner exception) for debugging
- Enables resource cleanup via `finally` / `using`

**Exception Handling Keywords in C#**

| Keyword | Description |
| :--- | :--- |
| `try` | Contains code that might generate an exception |
| `catch` | Handles exceptions thrown inside the `try` block |
| `finally` | Executes cleanup code whether an exception occurs or not |
| `throw` | Explicitly throws or rethrows an exception |

**Example: Handling Division by Zero**

```cs
using System;

class Program
{
    static void Main()
    {
        try
        {
            int a = 10;
            int b = 0;
            int result = a / b;

            Console.WriteLine(result);
        }
        catch (DivideByZeroException ex)
        {
            Console.WriteLine("Cannot divide by zero");
            Console.WriteLine(ex.Message);
        }
        finally
        {
            Console.WriteLine("Execution completed.");
        }

        Console.WriteLine("Program continues...");
    }
}
```
**Output**:
```text
Cannot divide by zero
Attempted to divide by zero.
Execution completed.
Program continues...
```

**Types of Exceptions in C#**

| Exception | Description |
| :--- | :--- |
| `DivideByZeroException` | Occurs when dividing an integer or `decimal` value by zero |
| `NullReferenceException` | Occurs when accessing a member through a `null` reference |
| `IndexOutOfRangeException` | Occurs when accessing an invalid array index |
| `FileNotFoundException` | Occurs when a specified file cannot be found |
| `FormatException` | Occurs when data has an invalid format |
| `InvalidOperationException` | Occurs when an operation is invalid for the object\'s current state |
| `UnauthorizedAccessException` | Occurs when access to a resource is denied |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the `Exception` class, its key properties, and which class is the base for all exceptions?

The `System.Exception` class is the base class for all exceptions in C# and .NET. It represents errors that occur during application execution and provides information about those errors.

**Exception Class Hierarchy**

```text
System.Object
    |
    |---System.Exception
                |
                |---System.SystemException          (CLR/runtime exceptions)
                |        |
                |        |---NullReferenceException
                |        |---IndexOutOfRangeException
                |        |---InvalidOperationException
                |        |---ArgumentException
                |        |        |---ArgumentNullException
                |        |        |---ArgumentOutOfRangeException
                |        |---IOException
                |        |        |---FileNotFoundException
                |        |---OverflowException
                |        |---FormatException
                |        |---StackOverflowException
                |        |---OutOfMemoryException
                |
                |---System.ApplicationException     (user/app exceptions — rarely used directly)
```

**Key Properties of the `Exception` Class:**

| Property | Description |
| :--- | :--- |
| `Message` | Gets a message describing the exception |
| `StackTrace` | Provides details about where the exception occurred, including the method call sequence |
| `InnerException` | Gets the original exception that caused the current exception, if available |
| `Source` | Gets or sets the name of the application or object that caused the error |
| `HelpLink` | Gets or sets a link to documentation about the exception |
| `HResult` | Gets or sets the numerical error code associated with the exception |
| `TargetSite` | Gets the method where the exception was thrown |
| `Data` | Stores additional key-value information about the exception |

**Example: Using `Exception` Class Properties**

```cs
using System;

class Program
{
    static void Main()
    {
        try
        {
            int a = 10;
            int b = 0;

            int result = a / b;
        }
        catch (Exception ex)
        {
            Console.WriteLine("Message: " + ex.Message);
            Console.WriteLine("StackTrace: " + ex.StackTrace);
            Console.WriteLine("Source: " + ex.Source);
            Console.WriteLine("TargetSite: " + ex.TargetSite);
            Console.WriteLine("HResult: " + ex.HResult);
        }
    }
}
```

**Output**
```text
Message: Attempted to divide by zero.
StackTrace:    at Program.Main() ...
Source: MyApplication
TargetSite: Void Main()
HResult: -2147352558
```

**Note**: The stack trace and source depend on the application and runtime environment.

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the `InnerException` property in C#?

The `InnerException` property in C# is a read-only property of the `Exception` class that returns the previous exception responsible for the current exception (or `null` if none was supplied).

It is mainly used for:

- Identifying the root cause of an exception
- Debugging nested exceptions
- Preserving original exception details
- Improving exception logging and troubleshooting

**Example: Using `InnerException` in C#**

```cs
using System;

class Program
{
    static void Main()
    {
        try
        {
            try
            {
                int a = 10;
                int b = 0;

                int result = a / b;
            }
            catch (DivideByZeroException ex)
            {
                throw new Exception("Error occurred during calculation.", ex);
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine("Outer Exception: " + ex.Message);

            if (ex.InnerException != null)
            {
                Console.WriteLine("Inner Exception: " + ex.InnerException.Message);
            }
        }
    }
}

// Output
// Outer Exception: Error occurred during calculation.
// Inner Exception: Attempted to divide by zero.
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the purpose of the `throw` keyword? What is the difference between `throw`, `throw ex`, and `throw new`?

In C#, the `throw` keyword is used to explicitly raise an exception when an error or unexpected condition occurs. It is commonly used to:

- Raise exceptions manually
- Re-throw exceptions caught in a `catch` block
- Raise custom exceptions
- Propagate exceptions to higher-level methods
- Preserve exception details for debugging

**Example: Using `throw`**

```cs
using System;

class Program
{
    static void Main()
    {
        try
        {
            int age = 15;

            if (age < 18)
            {
                throw new ArgumentException("Age must be 18 or above.");
            }
        }
        catch (Exception)
        {
            throw;
        }
    }
}

// Output
// Unhandled exception. System.ArgumentException: Age must be 18 or above.
```

**Example: Using `throw ex;`**

```cs
using System;

class Program
{
    static void Main()
    {
        try
        {
            int age = 15;

            if (age < 18)
            {
                throw new ArgumentException("Age must be 18 or above.");
            }
        }
        catch (Exception ex)
        {
            throw ex;
        }
    }
}

// Output
// Unhandled exception. System.ArgumentException: Age must be 18 or above.
``` 

**Example: Using `throw new`**

```cs
using System;

class Program
{
    static void Main()
    {
        int age = 15;

        if (age < 18)
        {
            throw new ArgumentException("Age must be 18 or above.");
        }

        Console.WriteLine("Eligible");
    }
}

// Output
// Unhandled exception. System.ArgumentException: Age must be 18 or above.
```

**Difference between `throw`, `throw ex`, and `throw new`**

| Feature | `throw` | `throw ex` | `throw new Exception()` |
|:---|:---|:---|:---|
| **Purpose** | Re-throws the current exception | Re-throws an existing exception object | Creates and throws a new exception |
| **Stack trace** | Preserves original stack trace | Resets stack trace at the re-throw point | Starts a new stack trace |
| **Original error details** | Preserved | Exception details remain, but original stack trace is lost | Not preserved unless explicitly passed as an inner exception |
| **Use when** | Re-throwing the same exception | Avoid — loses origin | Wrapping with context |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you create a custom exception in C#?

A custom exception in C# is a user-defined exception class created to handle specific application errors or business-rule violations.

Custom exceptions are needed:

- To handle application-specific errors
- To provide meaningful error messages
- To distinguish business exceptions from system exceptions
- To improve debugging and exception handling
- To handle different exceptions using separate `catch` blocks

**Example: Creating a Custom Exception**

```cs
using System;

class InvalidAgeException : Exception
{
    public InvalidAgeException()
    {
    }

    public InvalidAgeException(string message)
        : base(message)
    {
    }

    public InvalidAgeException(string message, Exception innerException)
        : base(message, innerException)
    {
    }
}

class Program
{
    static void Main()
    {
        try
        {
            ValidateAge(15);
        }
        catch (InvalidAgeException ex)
        {
            Console.WriteLine("Custom Exception: " + ex.Message);
        }
    }

    static void ValidateAge(int age)
    {
        if (age < 18)
        {
            throw new InvalidAgeException("Age must be 18 or above.");
        }

        Console.WriteLine("Age is valid");
    }
}

// Output
// Custom Exception: Age must be 18 or above.
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you log exceptions in C#?

In C#, **exception logging** is the process of recording errors that occur during application execution. It helps developers identify, troubleshoot, and fix issues without interrupting the entire application.

You can log exceptions using:

- `Console.WriteLine()`
- `System.Diagnostics.Debug.WriteLine()`
- `System.IO.File.AppendAllText()`
- `ILogger<T>`
- Third-party logging frameworks such as `Serilog`, `NLog`, and `log4net`

**Example 1: Using `Console.WriteLine()`**

```cs
using System;

try
{
    int a = 10;
    int b = 0;

    int result = a / b;
}
catch (Exception ex)
{
    Console.WriteLine(\$"Error: {ex.Message}");
    Console.WriteLine(\$"Stack Trace: {ex.StackTrace}");
}

// Output
// Error: Attempted to divide by zero.
// Stack Trace:    at Program.Main(...)
```

**Example 2: Logging Exceptions to a File**

```cs
using System;
using System.IO;

try
{
    int[] numbers = { 10, 20, 30 };

    Console.WriteLine(numbers[5]);
}
catch (Exception ex)
{
    string logMessage = \$"{DateTime.Now}: {ex}{Environment.NewLine}";

    File.AppendAllText("Error.log", logMessage);
    Console.WriteLine("Exception logged successfully.");
}

// Console output:
// Exception logged successfully.
//
// Error.log content:
// 12/21/2026 10:10:00 AM: System.IndexOutOfRangeException: Index was outside the bounds of the array.
//    at Program.Main(...)
```

**Example 3: Using `ILogger` in ASP.NET Core**

```cs
using System;
using Microsoft.Extensions.Logging;

public class EmployeeService
{
    private readonly ILogger<EmployeeService> _logger;

    public EmployeeService(ILogger<EmployeeService> logger)
    {
        _logger = logger;
    }

    public void GetEmployee()
    {
        try
        {
            int a = 10;
            int b = 0;

            int result = a / b;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error occurred while fetching employee");
        }
    }
}
```

**Different Logging Levels in C#**

`ILogger` supports these logging levels:

| Logging Level | Purpose |
| :------------ | :------ |
| `Trace`       | Very detailed diagnostic information |
| `Debug`       | Information useful during debugging |
| `Information` | Normal application activities |
| `Warning`     | Potential problems |
| `Error`       | Application errors and exceptions |
| `Critical`    | Serious failures requiring immediate attention |

**Example:**

```cs
_logger.LogInformation("Application started");
_logger.LogWarning("Invalid input received");
_logger.LogError(ex, "Database operation failed");
_logger.LogCritical(ex, "Critical system failure");
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you use the `using` statement to handle exceptions in C#?

The **`using` statement does not catch or handle exceptions** in C#; instead, it guarantees that disposable resources (objects implementing `IDisposable`) are properly cleaned up even if an exception occurs.

Under the hood, the C# compiler translates a `using` statement into a `try-finally` block. It calls `Dispose()` inside the `finally` block so unmanaged resources (like file handles or database connections) are released, while allowing the exception to propagate up the call stack.

**How `using` Works Under the Hood**

When you write a `using` statement, you still need a separate `try-catch` block if you want to catch and handle the exception.

```csharp
using System;
using System.IO;

class Program
{
    static void Main()
    {
        try
        {
            // The 'using' statement ensures 'reader' is disposed even if an error occurs
            using (StreamReader reader = new StreamReader("nonexistent.txt"))
            {
                Console.WriteLine(reader.ReadToEnd());
            }
        }
        catch (FileNotFoundException ex)
        {
            // The 'catch' block actually handles the exception
            Console.WriteLine($"Error: {ex.Message}");
        }
    }
}
// Output:
// Error: Could not find file '...nonexistent.txt'.
```

**What the Compiler Generates**

The `using` block above is functionally identical to writing this `try-finally` structure manually:

```csharp
StreamReader reader = new StreamReader("nonexistent.txt");
try
{
    Console.WriteLine(reader.ReadToEnd());
}
finally
{
    if (reader != null)
    {
        ((IDisposable)reader).Dispose();
    }
}
```

**Note: `using` Declaration (C# 8.0+)**

In modern C#, you can omit the curly braces. The resource is disposed automatically at the end of the enclosing scope (such as the `try` block or the method):

```csharp
try
{
    using var reader = new StreamReader("nonexistent.txt");
    Console.WriteLine(reader.ReadToEnd());
} // reader.Dispose() is called here automatically
catch (Exception ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between checked and unchecked exceptions in C#?

In C#, there is no concept of `checked` and `unchecked` exceptions like in Java. All exceptions are **unchecked**, so the compiler does not force developers to handle them.

However, C# provides `checked` and `unchecked` keywords to control arithmetic overflow behavior. The `checked` keyword throws an `OverflowException` when an integral arithmetic operation overflows, whereas `unchecked` allows the result to wrap around without throwing an overflow exception.

**Example:**

```cs
using System;

class Program
{
    static void Main()
    {
        int max = int.MaxValue; // 2,147,483,647

        // 1. unchecked: Wraps around to negative without throwing an exception
        unchecked
        {
            int wrapped = max + 1;
            Console.WriteLine($"Unchecked result: {wrapped}"); // -2147483648
        }

        // 2. checked: Throws an OverflowException
        try
        {
            checked
            {
                int overflow = max + 1;
            }
        }
        catch (OverflowException ex)
        {
            Console.WriteLine($"Checked caught: {ex.Message}");
        }
    }
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. How do you handle exceptions in asynchronous methods and in methods that return a Task?

In C#, you handle exceptions in asynchronous methods by **wrapping the `await` call in a standard `try-catch` block**, because awaiting a `Task` automatically unwraps and rethrows the stored exception on the calling context.

When a `Task`-returning method throws an exception, the exception is captured and placed inside the returned `Task` object rather than crashing immediately. How you catch it depends on whether you use `await`, `Task.WhenAll`, or synchronous blocking.

**1. Standard `async` / `await` (Single Task)**

For methods returning `Task` or `Task<T>`, put `try-catch` around the `await` expression—not just around the method call that creates the task.

```csharp
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main()
    {
        try
        {
            await DoWorkAsync();
        }
        catch (InvalidOperationException ex)
        {
            // 'await' unwraps the exception directly into the catch block
            Console.WriteLine($"Caught: {ex.Message}");
        }
    }

    static async Task DoWorkAsync()
    {
        await Task.Delay(100);
        throw new InvalidOperationException("Something went wrong asynchronously.");
    }
}
```

**2. Multiple Tasks (`Task.WhenAll`)**

When awaiting `Task.WhenAll`, `await` only rethrows the **first** exception encountered. To inspect **all** exceptions thrown by multiple concurrent tasks, inspect the `Exception` property (`AggregateException`) on the task returned by `Task.WhenAll`.

```csharp
Task allTasks = Task.WhenAll(Task1Async(), Task2Async());

try
{
    await allTasks;
}
catch
{
    // Inspect all exceptions via allTasks.Exception.InnerExceptions
    if (allTasks.Exception != null)
    {
        foreach (var ex in allTasks.Exception.InnerExceptions)
        {
            Console.WriteLine($"Task failed: {ex.Message}");
        }
    }
}
```

**3. Methods Returning `Task` Without `async`**

If a method returns a `Task` directly without the `async` keyword, synchronous exceptions thrown *before* returning the `Task` happen immediately at call time, whereas exceptions placed inside `Task.FromException(...)` happen when awaited.

```csharp
// Best practice: Wrap synchronous failures in Task.FromException so callers
// only need a single try-catch around 'await'
static Task ValidateAndRunAsync(string input)
{
    if (string.IsNullOrEmpty(input))
    {
        return Task.FromException(new ArgumentException("Input cannot be empty."));
    }

    return Task.Delay(100);
}
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the `AggregateException` class and when is it used?

`AggregateException` is a built-in exception class in C# that represents one or more exceptions grouped into a single exception. It is primarily used in parallel and task-based programming, where multiple tasks may fail independently. It provides the `InnerExceptions` property to access individual exceptions and methods such as `Handle()` and `Flatten()` to process them.

It is commonly used in:

- Asynchronous programming
- Parallel programming
- Task Parallel Library (TPL)
- Handling multiple exceptions from concurrent tasks

**Example: `AggregateException` with `Task.WaitAll()`**

```cs
using System;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Task task1 = Task.Run(() =>
        {
            throw new InvalidOperationException("Task 1 failed");
        });

        Task task2 = Task.Run(() =>
        {
            throw new ArgumentException("Task 2 failed");
        });

        try
        {
            Task.WaitAll(task1, task2);
        }
        catch (AggregateException ex)
        {
            foreach (Exception innerEx in ex.InnerExceptions)
            {
                Console.WriteLine(innerEx.Message);
            }
        }
    }
}

// Output:
// Task 1 failed
// Task 2 failed
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between `System.ApplicationException` and `System.SystemException`?

`System.SystemException` is the base class for predefined exceptions thrown by the .NET runtime (CLR), whereas `System.ApplicationException` was originally intended as the base class for custom, user-defined exceptions—though Microsoft now recommends inheriting directly from `System.Exception` instead.

Both classes inherit directly from `System.Exception` and do not add any new properties or methods; they exist purely to differentiate the *source* of an error in the exception hierarchy.

**Difference**

| Feature | `System.SystemException` | `System.ApplicationException` |
| :--- | :--- | :--- |
| **Origin / Thrown By** | Thrown by the .NET Common Language Runtime (CLR) and core libraries. | Intended to be thrown by user applications (non-fatal application errors). |
| **Base Class** | `System.Exception` | `System.Exception` |
| **Added Functionality** | None (identical members to `System.Exception`). | None (identical members to `System.Exception`). |
| **Common Subclasses** | `NullReferenceException`, `IndexOutOfRangeException`, `DivideByZeroException`, `InvalidCastException` | Legacy custom exceptions; even some .NET classes like `TargetInvocationException` inherited from it by mistake. |
| **Modern C# Guidance** | Do not inherit from it in your own code; catch specific subclasses instead. | **Deprecated pattern:** Do not inherit from it; derive custom exceptions directly from `System.Exception`. |

**Exception Class Hierarchy**

```txt
System.Object
    |
System.Exception
    |
    |--- System.ApplicationException
    |
    |--- System.SystemException
            |
            |--- NullReferenceException
            |
            |--- IndexOutOfRangeException
            |
            |--- InvalidCastException
            |
            |--- DivideByZeroException
```

**Example: ApplicationException**

```cs
using System;

class Program
{
    static void Main()
    {
        try
        {
            int age = 15;
            if (age < 18)
            {
                throw new ApplicationException("Age must be 18 or above");
            }
        }
        catch (ApplicationException ex)
        {
            Console.WriteLine(ex.Message);
        }
    }
}

// Output
// Age must be 18 or above
```

**Example: SystemException**

```cs
using System;

class Program
{
    static void Main()
    {
        try
        {
            int[] numbers = { 10, 20, 30 };
            Console.WriteLine(numbers[5]);
        }
        catch (SystemException ex)
        {
            Console.WriteLine("System Exception: " + ex.Message);
        }
    }
}

// Output
// System Exception: Index was outside the bounds of the array.
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What is the difference between `StackOverflowException` and `OutOfMemoryException`?

`StackOverflowException` occurs when the call stack is exhausted, usually because of infinite recursion or excessive nested method calls. It generally cannot be caught and causes application termination.

`OutOfMemoryException` occurs when the .NET runtime cannot allocate the requested memory, commonly because of excessive memory consumption, retained references, or large allocations. It can be caught using a **try-catch** block, although safe recovery is rarely guaranteed.

|Feature        | `StackOverflowException` | `OutOfMemoryException` |
|:--------------|:------------------------|:----------------------|
| **Definition**  |  Occurs when the call stack runs out of space. | Occurs when the runtime cannot allocate the required memory. |
| **Memory Area** | Stack memory | Usually managed heap memory |
| **Common Cause** | Infinite recussion or excessive nested method calls | Large object allocations, memory leaks or insufficient available memory |
| **Recoverable** |  Not catchable (terminates process in .NET) |  Sometimes catchable but rarely recoverable |
| **Common trigger** | Infinite recursion, very deep call chains | Large allocations, memory leaks, huge arrays |
| **Prevention** | Add base cases, use iteration, `Span<T>` | Pool objects, use `ArrayPool`, reduce allocations |

**Example 1: `StackOverflowException`**

```cs
using System;

class Program
{
    static void Main()
    {
        RecursiveMethod();
    }

    static void RecursiveMethod()
    {
        RecursiveMethod(); // Infinite recursion
    }
}

// Output:
// Stack overflow.
```

**Example 2: `OutOfMemoryException`**

```cs
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        try
        {
            List<byte[]> data = new List<byte[]>();

            while (true)
            {
                data.Add(new byte[1024 * 1024]); // Allocates 1 MB repeatedly
            }
        }
        catch (OutOfMemoryException ex)
        {
            Console.WriteLine("Memory allocation failed!");
            Console.WriteLine(ex.Message);
        }
    }
}

// Output:
// Memory allocation failed!
// Exception of type 'System.OutOfMemoryException' was thrown.
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Explain the difference between the `finally` block and the `Finalize` method.

In C#, the **`finally` block** guarantees immediate code execution after a `try` block exits, whereas the **`Finalize` method** (written as a destructor `~ClassName()`) is used by the Garbage Collector to clean up unmanaged resources before an object is destroyed.

**Key Differences**

| Feature | `finally` Block | `Finalize` Method |
| :--- | :--- | :--- |
| **Purpose** | Ensures cleanup code runs regardless of whether an exception occurs. | Frees unmanaged resources (e.g., file handles, database connections) before object destruction. |
| **Syntax** | A code block paired with `try` (and optionally `catch`). | Declared as a destructor using a tilde (`~ClassName()`). |
| **Execution Timing** | **Deterministic:** Runs immediately when control leaves the `try`/`catch` block. | **Non-deterministic:** Runs at an unpredictable time determined by the Garbage Collector (GC). |
| **Who Invokes It** | The runtime flow of the current thread. | The Garbage Collector (GC) on a dedicated finalizer thread. |
| **Performance Impact** | Minimal overhead. | High overhead; promotes objects to an older GC generation and delays memory reclamation. |
| **Preferred alternative** | Inherent to `try` structure | `IDisposable.Dispose` + `using` |

**1. The `finally` Block**

The `finally` block is part of structured exception handling. Code inside `finally` executes whether an exception is thrown, caught, or not thrown at all—even if a `return` statement is encountered inside the `try` or `catch` block.

**Example:**

```cs
void ReadFile(string path)
{
    StreamReader? reader = null;
    try
    {
        reader = new StreamReader(path);
        Console.WriteLine(reader.ReadToEnd());
    }
    catch (IOException ex)
    {
        Console.WriteLine($"Error: {ex.Message}");
    }
    finally
    {
        reader?.Dispose(); // always runs
        Console.WriteLine("finally: reader disposed");
    }
}
```

> **Note:** In modern C#, a `using` statement is preferred over manual `try-finally` blocks for objects implementing `IDisposable`.

**2. The `Finalize` Method**

The `Finalize()` method is associated with Garbage Collection (GC). It allows an object to perform cleanup before its memory is reclaimed. In C#, `Finalize` is implemented using a destructor (`~ClassName()`).

**Example:**

```csharp
class Employee
{
    public Employee()
    {
        Console.WriteLine("Constructor called");
    }

    ~Employee()
    {
        Console.WriteLine("Finalize method called");
    }
}

class Program
{
    static void CreateEmployee()
    {
        Employee emp = new Employee();
    }

    static void Main()
    {
        CreateEmployee();
        GC.Collect();
        GC.WaitForPendingFinalizers();
    }
}

// Output:
// Constructor called
// Finalize method called
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. Can multiple catch blocks execute for a single exception in C#? What are the most commonly used exception types in .NET?

**No**, only one `catch` block can execute for a single exception in C#. The runtime evaluates catch blocks from top to bottom, runs the **first matching block**, and then skips all remaining catch blocks (proceeding directly to `finally`, if present).

**Example: Ordering `catch` Blocks**

```cs
try
{
    string text = File.ReadAllText("numbers.txt");
    int value = int.Parse(text);
}
catch (FileNotFoundException ex) // 1. Most specific
{
    Console.WriteLine("File was not found.");
}
catch (IOException ex)           // 2. More general I/O error
{
    Console.WriteLine($"I/O error: {ex.Message}");
}
catch (FormatException ex)       // 3. Unrelated specific exception
{
    Console.WriteLine("File content is not a valid number.");
}
catch (Exception ex)             // 4. Most general (catch-all)
{
    Console.WriteLine($"Unexpected error: {ex.Message}");
}
```

**Most commonly used exception types in .NET:**

**1. Argument & State Exceptions**

| Exception | Cause |
| :--- | :--- |
| `ArgumentException` | Invalid method argument |
| `ArgumentNullException` | `null` passed where not allowed *(inherits from `ArgumentException`)* |
| `ArgumentOutOfRangeException` | Argument outside valid range *(inherits from `ArgumentException`)* |
| `NullReferenceException` | Accessing a member of a `null` reference |
| `InvalidOperationException` | Object is in an invalid state for the requested operation |
| `NotSupportedException` | Operation is not supported by the object or stream |
| `NotImplementedException` | Method or operation is not yet implemented |

**2. Collections, Parsing & Arithmetic Exceptions**

| Exception | Cause |
| :--- | :--- |
| `IndexOutOfRangeException` | Array or collection index is out of bounds |
| `KeyNotFoundException` | Specified dictionary key was not found |
| `FormatException` | String format is invalid (e.g., `int.Parse("abc")`) |
| `OverflowException` | Arithmetic overflow in a `checked` context |
| `DivideByZeroException` | Integer or `decimal` division by zero |

**3. I/O, Security & Network Exceptions**

| Exception | Cause |
| :--- | :--- |
| `IOException` | General I/O operation failure |
| `FileNotFoundException` | Attempt to access a file that does not exist *(inherits from `IOException`)* |
| `UnauthorizedAccessException` | Operating system denies access due to permissions or an I/O error |
| `HttpRequestException` | HTTP request failure (`System.Net.Http`) |
| `SqlException` | SQL Server error *(from `Microsoft.Data.SqlClient` / `System.Data.SqlClient`)* |

**4. Async, Parallel & Timeout Exceptions**

| Exception | Cause |
| :--- | :--- |
| `TimeoutException` | Time allotted for an operation has expired |
| `OperationCanceledException` | Async or cooperative operation was cancelled |
| `TaskCanceledException` | A `Task` was cancelled *(inherits from `OperationCanceledException`)* |
| `AggregateException` | Wraps one or more exceptions thrown during `Task` or parallel execution |

**5. System & Runtime Exceptions**

| Exception | Cause |
| :--- | :--- |
| `OutOfMemoryException` | Insufficient memory to continue execution (managed heap exhausted) |
| `StackOverflowException` | Execution stack overflowed due to deep or infinite recursion |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are exception filters (`when` clause) in C# and how are they used?

In C#, **Exception filters** (C# 6+) allow you to conditionally catch an exception only when a boolean expression evaluates to `true`. The `when` keyword attaches a filter to a `catch` block. If the filter is `false`, the exception is not caught and continues to propagate — **without unwinding the stack**, which preserves the original call stack for debugging.

**Syntax:**

```cs
try
{
    // Code that may throw
}
catch (ExceptionType ex) when (booleanCondition)
{
    // Runs only if the type matches AND booleanCondition is true
}
```

**Example:**

```cs
try
{
    ProcessFile(path);
}
catch (IOException ex) when (ex.Message.Contains("access denied"))
{
    Console.WriteLine("Check file permissions.");
}
catch (IOException ex) when (ex.Message.Contains("not found"))
{
    Console.WriteLine("File does not exist.");
}
catch (IOException)
{
    Console.WriteLine("Other I/O error.");
}
```

**`when` vs regular `catch`:**

| Aspect | `catch (T ex)` | `catch (T ex) when (condition)` |
|--------|---------------|--------------------------------|
| Stack unwound | Yes | Only if condition is `true` |
| Condition | None | Boolean expression |
| Re-throw fidelity | Needs `throw;` | Stack preserved if not caught |
| Multiple blocks for same type |  Compile error | … Allowed |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are the common built-in exception types in C# and when are they thrown?

Built-in exceptions in C# are standard classes in the .NET base class library (inheriting from `System.Exception`) that the runtime or framework methods throw when specific error conditions occur.

**1. Argument & Null Reference Exceptions**

| Exception Type | When It Is Thrown |
| :--- | :--- |
| **`NullReferenceException`** | Accessing a property, method, or field on an object reference that is `null`. |
| **`ArgumentException`** | A method receives an argument that does not meet its parameter requirements. |
| **`ArgumentNullException`** | A `null` reference is passed to a method that does not allow `null` *(inherits from `ArgumentException`)*. |
| **`ArgumentOutOfRangeException`** | An argument value is outside the allowed range *(inherits from `ArgumentException`)*. |

**2. State & Implementation Exceptions**

| Exception Type | When It Is Thrown |
| :--- | :--- |
| **`InvalidOperationException`** | A method call is invalid for the object\'s current state. |
| **`NotSupportedException`** | An invoked method or operation is not supported by the object. |
| **`NotImplementedException`** | A method or property has been declared (often as a stub) but not yet implemented. |
| **`ObjectDisposedException`** | An operation is performed on an object after `Dispose()` has been called on it. |

**3. Collections, Indexing & Casting Exceptions**

| Exception Type | When It Is Thrown |
| :--- | :--- |
| **`IndexOutOfRangeException`** | Accessing an array or span element with an index `< 0` or `>= Length`. |
| **`KeyNotFoundException`** | Retrieving a key from a dictionary or keyed collection that does not exist. |
| **`InvalidCastException`** | An explicit type conversion or cast fails at runtime. |

**4. Parsing & Arithmetic Exceptions**

| Exception Type | When It Is Thrown |
| :--- | :--- |
| **`FormatException`** | Converting a string to another type fails because the format is invalid. |
| **`DivideByZeroException`** | Dividing an integer or `decimal` value by zero. |
| **`OverflowException`** | An arithmetic operation, cast, or conversion exceeds the target type\'s bounds in a `checked` context. |

**5. I/O, Network & Security Exceptions**

| Exception Type | When It Is Thrown |
| :--- | :--- |
| **`IOException`** | A general input/output error occurs while accessing files, directories, or streams. |
| **`FileNotFoundException`** | Attempting to access a file on disk that does not exist *(inherits from `IOException`)*. |
| **`UnauthorizedAccessException`** | The OS denies access due to insufficient permissions or read-only restrictions. |
| **`HttpRequestException`** | An HTTP request made with `HttpClient` fails due to network, DNS, or server errors. |

**6. Async, Parallel & Timeout Exceptions**

| Exception Type | When It Is Thrown |
| :--- | :--- |
| **`TimeoutException`** | The time allotted for an operation expires before completion. |
| **`OperationCanceledException`** | An asynchronous or cooperative operation is canceled via a `CancellationToken`. |
| **`TaskCanceledException`** | A `Task` is canceled before completion *(inherits from `OperationCanceledException`)*. |
| **`AggregateException`** | One or more exceptions occur during parallel execution (`Parallel.For`, `Task.WaitAll`). |

**7. System & Runtime Exceptions**

| Exception Type | When It Is Thrown |
| :--- | :--- |
| **`OutOfMemoryException`** | The CLR cannot allocate enough memory on the managed heap to continue. |
| **`StackOverflowException`** | The execution stack overflows due to excessively deep or infinite recursion. |

**Example:**

```cs
// 1. ArgumentNullException
static void PrintName(string name)
{
    ArgumentNullException.ThrownIfNull(name);
    Console.WriteLine(name);
}
PrintName(null);

// 2. ArgumentOutOfRangeException
int GetItem(int[] arr, int i)
{
    ArgumentOutOfRangeException.ThrowIfNegative(i);
    ArgumentOutOfRangeException.ThrowIfGreaterThanOrEqual(i, arr.Length);
    return arr[i];
}

// 3. InvalidOperationException (wrong object state)
var emptyList = new List<int>();
try { emptyList.First(); }
catch (InvalidOperationException) { Console.WriteLine("Sequence contains no elements."); }

// 4. NullReferenceException
string name = null;
Console.WriteLine(name.Length);

// 5. IndexOutOfRangeException
int[] numbers = {10, 20, 30};

Console.WriteLine(numbers[5]);

// 6. InvalidCastException
object obj = "hello";

int number = (int)obj;


// 7. OverflowException (requires checked context)
int number = int.MaxValue;
int result = checked(number + 1);

// 8. FileNotFoundException
try { File.ReadAllText("missing.txt"); }
catch (FileNotFoundException) { Console.WriteLine("File not found."); }

// 9. OperationCanceledException / TaskCanceledException
using var cts = new CancellationTokenSource(10);
try { await Task.Delay(1000, cts.Token); }
catch (OperationCanceledException) { Console.WriteLine("Task canceled."); }
```

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>

## Q. What are the best practices for exception handling in C#?

Effective exception handling in C# relies on catching only the errors you can meaningfully recover from, preserving stack traces when rethrowing, and avoiding exceptions for normal program flow.

**Example:**

```cs
// 1. Catch specific exceptions (never swallow with an empty catch)
try
{
    string data = File.ReadAllText("config.json");
}
catch (FileNotFoundException)
{
    Console.WriteLine("Config not found — using defaults.");
}

// 2. Use `using` for automatic IDisposable cleanup
using var reader = new StreamReader("data.csv");
Console.WriteLine(reader.ReadLine());

// 3. Rethrow with `throw;` (not `throw ex;`) to preserve the stack trace
try
{
    File.ReadAllText("data.csv");
}
catch (IOException ex)
{
    Console.Error.WriteLine($"I/O error: {ex.Message}");
    throw; // Preserves original stack trace
}

// 4. Wrap low-level exceptions with `InnerException`
try
{
    File.ReadAllText("users.json");
}
catch (IOException ex)
{
    throw new InvalidOperationException("Failed to load user data.", ex);
}

// 5. Use `when` filters for conditional handling
try
{
    SendRequest();
}
catch (HttpRequestException ex) when (ex.StatusCode == System.Net.HttpStatusCode.NotFound)
{
    Console.WriteLine("Resource not found.");
}

// 6. Use Try* methods instead of exceptions for control flow
int age = int.TryParse(input, out int parsed) ? parsed : -1;

// 7. Log full exception details (`ex`, not just `ex.Message`) with context
try
{
    ProcessOrder(orderId);
}
catch (Exception ex)
{
    Console.Error.WriteLine($"[ERROR] Order {orderId} failed: {ex}");
    throw;
}

// 8. Never catch fatal runtime errors (StackOverflowException, OutOfMemoryException)
// Let the process terminate when critical runtime state is corrupted.

// 9. Catch specific exceptions inside `async` methods
async Task<string> DownloadAsync(string url)
{
    using var client = new HttpClient();
    try
    {
        return await client.GetStringAsync(url);
    }
    catch (HttpRequestException ex)
    {
        Console.Error.WriteLine($"Request failed: {ex.StatusCode}");
        return string.Empty;
    }
}
```

**Best practice checklist:**

| Do | Don\'t |
| :--- | :--- |
| Order `catch` blocks from most specific to most general. | Catch `System.Exception` everywhere or leave `catch` blocks empty. |
| Use `throw;` to preserve the original stack trace. | Use `throw ex;`, which resets the stack trace. |
| Use `TryParse` / `TryGetValue` and null checks to prevent exceptions. | Use `try-catch` blocks for normal business logic or user input validation. |
| Use `using` statements to dispose resources deterministically. | Throw exceptions inside a `finally` block. |
| Throw specific types (`ArgumentException`, `InvalidOperationException`). | Throw `new Exception(...)` or `new NullReferenceException(...)`. |

<div align="right">
    <b><a href="#table-of-contents">↥ back to top</a></b>
</div>
