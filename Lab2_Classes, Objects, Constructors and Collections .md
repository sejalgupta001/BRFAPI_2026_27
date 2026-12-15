# LAB 2 – Classes, Objects, Constructors and Collection Classes

To create classes and objects in C#, use constructors to initialize objects, store multiple objects in an array, and manage data using `List<T>` and `Dictionary<TKey, TValue>`.

## Required Tools

**Packages:** No additional NuGet package is required. Add `using System.Collections.Generic;` at the top of the file when using `List<T>` or `Dictionary<TKey, TValue>`.

---

## 1. Console Input and Output

Console methods are used to display information and receive input from the user.
| Method | Purpose | Example |
|---|---|---|
| `Console.Write()` | Displays text without moving to the next line. | `Console.Write("Enter name: ");` |
| `Console.WriteLine()` | Displays text and moves to the next line. | `Console.WriteLine("Welcome");` |
| `Console.ReadLine()` | Reads a complete line of input from the user as text. | `string name = Console.ReadLine() ?? "";` |
| `Console.ReadKey()` | Reads a single key press without requiring Enter. | `Console.ReadKey();` |
| `Console.Clear()` | Clears the console window. | `Console.Clear();` |

### Why do we use Convert methods?

`Console.ReadLine()` returns text. When the user enters a number, we convert that text into the required data type.

| Method                | Converts input into | Example                                                   |
| --------------------- | ------------------- | --------------------------------------------------------- |
| `Convert.ToInt32()`   | Integer             | `int age = Convert.ToInt32(Console.ReadLine());`          |
| `Convert.ToDouble()`  | Double              | `double height = Convert.ToDouble(Console.ReadLine());`   |
| `Convert.ToDecimal()` | Decimal             | `decimal salary = Convert.ToDecimal(Console.ReadLine());` |

### Small example

```csharp
Console.Write("Enter your age: ");
int age = Convert.ToInt32(Console.ReadLine());

Console.Write("Enter your name: ");
string name = Console.ReadLine() ?? "";

Console.WriteLine($"Name: {name}, Age: {age}");
```

---

## 2. Class and Object

### Class

A **class is a blueprint used to create objects**.

Real-life example: A car design describes what a car contains, such as its make, model and year. Using that design, a company can create many cars.

### Object

An **object is an instance of a class**. For example, `Car` is a class. A BMW and a Toyota are two objects created from it.

```csharp
class Car
{
    // Fields store information.
    public string Make = "";
    public string Model = "";

    // Method performs an action.
    public void DisplayDetails()
    {
        Console.WriteLine($"{Make} - {Model}");
    }
}
```

Create and use an object:

```csharp
Car car1 = new Car();

car1.Make = "BMW";
car1.Model = "M4";

car1.DisplayDetails();
```

### Fields and Methods

- **Fields** are variables declared inside a class. They store information about an object, such as `Make` and `Model`.
- **Methods** are blocks of code that perform an action. `DisplayDetails()` displays the object's information.
- The dot (`.`) operator is used to access an object's fields and methods.

---

## 3. Methods in a Class

A method contains statements that perform a particular task.

### Method syntax

```csharp
public void MethodName()
{
    // Statements
}
```

- `public` means the method can be accessed from outside the class.
- `void` means the method does not return a value.
- `MethodName` is the name of the method.
- `()` contains parameters, when required.

Call the methods using an object:

```csharp
Faculty faculty1 = new Faculty();

faculty1.GetFacultyDetails();
faculty1.DisplayFacultyDetails();
```

`GetFacultyDetails()` reads and stores values. `DisplayFacultyDetails()` prints those values.

---

## 4. Array of Objects

An **array of objects stores multiple objects of the same class**.

Example: A college needs to store details of five employees. We can create one array that holds five Employee objects.

### Employee class

```csharp
class Employee
{
    public int EmpId;
    public string Name = "";

    public void GetEmpDetails()
    {
        Console.Write("Enter ID: ");
        EmpId = Convert.ToInt32(Console.ReadLine());

        Console.Write("Enter Name: ");
        Name = Console.ReadLine() ?? "";
    }

    public void DisplayEmpDetails()
    {
        Console.WriteLine($"ID: {EmpId}, Name: {Name}");
    }
}
```

### Create five objects and use a loop

```csharp
Employee[] employees = new Employee[5];

// Create each object and read its details.
for (int i = 0; i < employees.Length; i++)
{
    employees[i] = new Employee();
    employees[i].GetEmpDetails();
}

// Display every employee.
for (int i = 0; i < employees.Length; i++)
{
    employees[i].DisplayEmpDetails();
}
```

- `new Employee[5]` creates five array positions.
- `employees[i] = new Employee()` creates an object at that position.
- `employees.Length` gives the number of positions.
- The first position is index `0`, and the last is index `4`.

**Remember:** Creating an array does not automatically create the objects inside it. Each position must be assigned an object before using its methods.

---

## 5. Constructor

A **constructor is a special member of a class that runs automatically when an object is created**. It is commonly used to give initial values to an object's fields.

### Constructor rules

- Its name must be the same as the class name.
- It has no return type—not even `void`.
- It runs when an object is created using `new`.
- It can receive parameters.
- A class can have multiple constructors with different parameter lists. This is called **constructor overloading**.

### Type 1 – Parameterless Constructor

A parameterless constructor does not receive any values.

```csharp
class Car
{
    public string Make;
    public string Model;

    // Parameterless constructor
    public Car()
    {
        Make = "Not Set";
        Model = "Not Set";
    }
}
```

Create an object:

```csharp
Car car1 = new Car();
```

The constructor runs automatically and assigns the initial values.

**Default constructor note:** If no constructor is written in a class, C# provides a default parameterless constructor. Once we write our own constructor, C# does not automatically provide another parameterless constructor.

### Type 2 – Parameterized Constructor

A parameterized constructor receives values when the object is created.

```csharp
class Car
{
    public string Make;
    public string Model;
    public int Year;

    // Parameterized constructor
    public Car(string make, string model, int year)
    {
        Make = make;
        Model = model;
        Year = year;
    }

    public void DisplayDetails()
    {
        Console.WriteLine($"{Make} {Model}, {Year}");
    }
}
```

Create objects by passing values:

```csharp
Car car1 = new Car("BMW", "M4", 2025);
Car car2 = new Car("Toyota", "Fortuner", 2024);

car1.DisplayDetails();
car2.DisplayDetails();
```

### Constructor Overloading – Using Both Types

A class can have both parameterless and parameterized constructors.

```csharp
class Car
{
    public string Make;
    public string Model;

    public Car()
    {
        Make = "Unknown";
        Model = "Unknown";
    }

    public Car(string make, string model)
    {
        Make = make;
        Model = model;
    }
}
```

```csharp
Car car1 = new Car();
Car car2 = new Car("BMW", "M4");
```

| Parameterless constructor            | Parameterized constructor                      |
| ------------------------------------ | ---------------------------------------------- |
| Does not receive parameters          | Receives values through parameters             |
| Assigns default or predefined values | Assigns values supplied during object creation |
| Example: `new Car()`                 | Example: `new Car("BMW", "M4")`                |

---

## 6. List<T> – Shopping Cart

### What is a List?

A `List<T>` stores multiple items of the same type. We can add, find, edit and remove items. Its size changes automatically.

Real-life example: A shopping cart contains products selected by a customer. The customer can add a product, change its quantity or remove it.

### Create a CartItem class and a List

```csharp
class CartItem
{
    public int Id;
    public string Name = "";
    public decimal Price;
    public int Quantity;
}

// List that stores CartItem objects.
List<CartItem> cart = new List<CartItem>();
```

### Add an item

```csharp
CartItem item = new CartItem();

item.Id = 1;
item.Name = "Keyboard";
item.Price = 800;
item.Quantity = 1;

cart.Add(item);
```

### Display items

```csharp
foreach (CartItem x in cart)
{
    Console.WriteLine($"{x.Id} - {x.Name} - {x.Price} - {x.Quantity}");
}
```

### Search an item

```csharp
CartItem? item = cart.Find(x => x.Id == 1);

if (item != null)
{
    Console.WriteLine(item.Name);
}
```

`Find()` returns the first matching item. It returns `null` when no item matches.

### Edit an item

Find the object and change its fields:

```csharp
CartItem? item = cart.Find(x => x.Id == 1);

if (item != null)
{
    item.Quantity = 3;
    item.Price = 750;
}
```

### Remove an item

```csharp
CartItem? item = cart.Find(x => x.Id == 1);

if (item != null)
{
    cart.Remove(item);
}
```

### Clear all items

```csharp
cart.Clear();
```

### Common List methods and properties

| Member                      | Purpose                                    | Example                                        |
| --------------------------- | ------------------------------------------ | ---------------------------------------------- |
| `Add(item)`                 | Adds an item                               | `cart.Add(item)`                               |
| `AddRange(items)`           | Adds multiple items                        | `cart.AddRange(otherCart)`                     |
| `Insert(index, item)`       | Inserts at a position                      | `cart.Insert(0, item)`                         |
| `InsertRange(index, items)` | Inserts multiple items                     | `cart.InsertRange(0, otherCart)`               |
| `Remove(item)`              | Removes the first matching item            | `cart.Remove(item)`                            |
| `RemoveAt(index)`           | Removes by index                           | `cart.RemoveAt(0)`                             |
| `RemoveAll(condition)`      | Removes all matching items                 | `cart.RemoveAll(x => x.Price == 0)`            |
| `RemoveRange(index, count)` | Removes a range of items                   | `cart.RemoveRange(0, 2)`                       |
| `Clear()`                   | Removes all items                          | `cart.Clear()`                                 |
| `Contains(item)`            | Checks whether an item exists              | `cart.Contains(item)`                          |
| `Exists(condition)`         | Checks whether an item matches a condition | `cart.Exists(x => x.Id == 1)`                  |
| `Find(condition)`           | Finds the first matching item              | `cart.Find(x => x.Id == 1)`                    |
| `FindAll(condition)`        | Finds all matching items                   | `cart.FindAll(x => x.Price > 500)`             |
| `FindIndex(condition)`      | Gets the index of the first matching item  | `cart.FindIndex(x => x.Id == 1)`               |
| `IndexOf(item)`             | Gets the index of an item                  | `cart.IndexOf(item)`                           |
| `Sort()`                    | Sorts the list                             | `numbers.Sort()`                               |
| `Reverse()`                 | Reverses the list                          | `numbers.Reverse()`                            |
| `ToArray()`                 | Converts the list to an array              | `CartItem[] items = cart.ToArray()`            |
| `ForEach(action)`           | Runs an action for every item              | `cart.ForEach(x => Console.WriteLine(x.Name))` |
| `Count`                     | Gets the number of items                   | `cart.Count`                                   |
| `Capacity`                  | Gets the allocated capacity                | `cart.Capacity`                                |

**Note:** To edit an item, find its object and assign new values to its fields. `List<T>` does not have a method named `Edit()`.

---

## 7. Dictionary<TKey, TValue> – Product Catalog

### What is a Dictionary?

A `Dictionary<TKey, TValue>` stores data as **key-value pairs**.

Real-life example: A shop uses a unique product code to find a product. The product code is the key, and the Product object is the value.

- `TKey` is the key's data type.
- `TValue` is the value's data type.
- Every key must be unique.

### Create a Product class and Dictionary

```csharp
class Product
{
    public string Name = "";
    public decimal Price;
    public int Stock;
}

// Product code is the key; Product object is the value.
Dictionary<string, Product> products =
    new Dictionary<string, Product>();
```

### Add a product

```csharp
Product product = new Product();

product.Name = "Keyboard";
product.Price = 800;
product.Stock = 10;

products.Add("P101", product);
```

### Search a product

First use `ContainsKey()` to check whether the product code exists. Then use the key to get the product object.

```csharp
if (products.ContainsKey("P101"))
{
    Product p = products["P101"];
    Console.WriteLine(p.Name);
}
else
{
    Console.WriteLine("Product not found.");
}
```

### Add a new value or update an existing key

The dictionary indexer can add a new key or replace the value of an existing key.

```csharp
Product product = new Product();

product.Name = "Wireless Keyboard";
product.Price = 1200;
product.Stock = 15;

// Adds P101 if it is new; replaces its value if it already exists.
products["P101"] = product;
```

Use `Add()` when the key must be new. Use `dictionary[key] = value` when you want to add or replace the value.

### Remove a product

```csharp
if (products.ContainsKey("P101"))
{
    products.Remove("P101");
}
```

### Display all products

```csharp
foreach (KeyValuePair<string, Product> pair in products)
{
    Console.WriteLine(
        $"{pair.Key} - {pair.Value.Name} - {pair.Value.Price} - {pair.Value.Stock}");
}
```

### Clear all products

```csharp
products.Clear();
```

### Common Dictionary methods and properties

| Member                    | Purpose                                       | Example                            |
| ------------------------- | --------------------------------------------- | ---------------------------------- |
| `Add(key, value)`         | Adds a new key-value pair; key must not exist | `products.Add("P101", product)`    |
| `TryAdd(key, value)`      | Adds only when the key does not already exist | `products.TryAdd("P101", product)` |
| `ContainsKey(key)`        | Checks whether a key exists                   | `products.ContainsKey("P101")`     |
| `ContainsValue(value)`    | Checks whether a value exists                 | `products.ContainsValue(product)`  |
| `Remove(key)`             | Removes a pair using its key                  | `products.Remove("P101")`          |
| `Clear()`                 | Removes all pairs                             | `products.Clear()`                 |
| `dictionary[key]`         | Gets the value stored under a key             | `Product p = products["P101"]`     |
| `dictionary[key] = value` | Adds a new pair or replaces an existing value | `products["P101"] = product`       |
| `Count`                   | Gets the number of pairs                      | `products.Count`                   |
| `Keys`                    | Gets all keys                                 | `products.Keys`                    |
| `Values`                  | Gets all values                               | `products.Values`                  |

**Important:** `Add()` throws an exception if the key already exists. Check with `ContainsKey()` first, or use the indexer when you want to add or update.

---

## 8. Run() Method and Program.cs

A `Run()` method is a method that we create to start a particular practical. It is not a special C# keyword.

### Example: Faculty.cs

```csharp
namespace ConsoleApp1_lab2
{
    public class Faculty
    {


        public int Id;
        public string Name = "";
        public int Age;

        public void GetFacultyDetails()
        {
            Console.Write("Enter ID: ");
            Id = Convert.ToInt32(Console.ReadLine());

            Console.Write("Enter Name: ");
            Name = Console.ReadLine() ?? "";

            Console.Write("Enter Age: ");
            Age = Convert.ToInt32(Console.ReadLine());
        }

        public void DisplayFacultyDetails()
        {
            Console.WriteLine($"ID: {Id}");
            Console.WriteLine($"Name: {Name}");
            Console.WriteLine($"Age: {Age}");
        }
         public static void Run()
        {
            Faculty faculty = new Faculty();

            faculty.GetFacultyDetails();
            faculty.DisplayFacultyDetails();
        }
    }
}
```

### Program.cs

`Program.cs` is the starting point of the console application. Call the practical's static `Run()` method from `Main()`.

```csharp
using ConsoleApp1_lab2;

class Program
{
    static void Main(string[] args)
    {
        Faculty.Run();

        // Run one practical at a time.
        // Employee.Run();
        // Car.Run();
        // ShoppingCart.Run();
        // ProductCatalog.Run();
    }
}
```

To run another practical, comment the current call and uncomment the required class's `Run()` call.

For this pattern, each practical class must contain its own `public static void Run()` method.

---

## 9. Project Folder Structure

Create a **Console App** project in Visual Studio.

```text
ConsoleApp1_lab2/
│
├── Models/
│   ├── Faculty.cs
│   ├── Employee.cs
│   ├── Car.cs
│   ├── CartItem.cs
│   └── Product.cs
│
├── Operations/
│   ├── ShoppingCart.cs
│   └── ProductCatalog.cs
│
├── Program.cs
└── ConsoleApp1_lab2.csproj
```
