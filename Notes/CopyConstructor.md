# Copy Constructor in C# — Complete Guide & Interview Notes

A **Copy Constructor** is a specialized constructor that takes an existing object of the **same class** as its parameter and creates a **brand-new, independent instance** by copying all the property/field values from the original.

```csharp
public ClassName(ClassName other)   // ← Takes instance of same class
{
    this.Property1 = other.Property1;
    this.Property2 = other.Property2;
}
```

---

## ❓ 1. Why Does It Exist? (The Reference Trap)

In C#, a `class` is a **Reference Type**.

When you write:
```csharp
Product copy = original;   // ❌ NOT a copy — both point to the SAME object on Heap!
```

You are only copying the memory address (pointer) on the **Stack**. Both variables point to the **exact same memory location on the Heap**.  
If you mutate `copy.Price = 99999;`, `original.Price` is modified too!

A **Copy Constructor** solves this by allocating **new independent memory on the Heap** and transferring values over.

---

## 🧠 2. Memory Breakdown (Stack vs Heap)

### ❌ Reference Assignment (`Product copy = original;`)
```text
STACK (Pointers)                 HEAP (Data)
┌──────────────┐
│ original     │───────────────┐
└──────────────┘               ▼
┌──────────────┐       ┌───────────────────────┐
│ copy         │──────►│ Name: "Laptop"        │ (Shared Memory Address: 0x10)
└──────────────┘       │ Price: 75000          │
                       └───────────────────────┘
```
> Modifying `copy.Price` changes `original.Price` because they point to the exact same block!

### ✅ Copy Constructor (`Product copy = new Product(original);`)
```text
STACK (Pointers)                 HEAP (Data)
┌──────────────┐       ┌───────────────────────┐
│ original     │──────►│ Name: "Laptop"        │ (Address: 0x10)
└──────────────┘       │ Price: 75000          │
                       └───────────────────────┘
┌──────────────┐       ┌───────────────────────┐
│ copy         │──────►│ Name: "Laptop"        │ (Address: 0x20 - NEW Heap Object!)
└──────────────┘       │ Price: 75000          │
                       └───────────────────────┘
```
> Modifying `copy.Price` only affects `0x20`. `original` at `0x10` remains completely untouched!

---

## 🛠️ 3. When To Use a Copy Constructor?

| Scenario | Reason |
| :--- | :--- |
| **Object Duplication** | Create a fresh, independent clone of an existing object. |
| **Defensive Copying** | Modify properties of a copy without causing unwanted side effects to the original. |
| **Object Templating** | Use a pre-configured object as a baseline template, copy it, and adjust only what's needed. |
| **State Snapshots / Undo** | Take a snapshot of an object's current state before performing operations (undo/history feature). |
| **Thread Isolation** | Pass an independent duplicate into a background thread to prevent race conditions. |

---

## 💻 4. Full C# Implementation — Product Inventory

```csharp
using System;

namespace CSharpLearningApp;

public class Product
{
    public string Name     { get; set; }
    public double Price    { get; set; }
    public string Category { get; set; }
    public bool   InStock  { get; set; }

    // 1️⃣ Master / Parameterized Constructor
    public Product(string name, double price, string category, bool inStock)
    {
        this.Name     = name;
        this.Price    = price;
        this.Category = category;
        this.InStock  = inStock;
    }

    // 2️⃣ Copy Constructor (Takes same class as parameter)
    public Product(Product other)
    {
        if (other == null)
            throw new ArgumentNullException(nameof(other), "Original product cannot be null");

        this.Name     = other.Name;
        this.Price    = other.Price;
        this.Category = other.Category;
        this.InStock  = other.InStock;
    }

    // 💡 Pro Tip: You can also chain the copy constructor to the master constructor:
    // public Product(Product other) : this(other.Name, other.Price, other.Category, other.InStock) { }
}
```

---

## 🚀 5. Execution Demo (`Program.cs`)

```csharp
using System;

namespace CSharpLearningApp;

public class Program
{
    public static void Main(string[] args)
    {
        // Step 1: Create original product
        Product original = new Product("Laptop", 75000, "Electronics", true);

        // Step 2: Create a true copy using the Copy Constructor
        Product copy = new Product(original);

        // Step 3: Modify only the copy
        copy.Name  = "Laptop Pro";
        copy.Price = 95000;

        // Step 4: Verify that original remains untouched
        Console.WriteLine("--- ORIGINAL ---");
        Console.WriteLine($"Name:  {original.Name}");   // Laptop (Untouched ✅)
        Console.WriteLine($"Price: {original.Price}");  // 75000  (Untouched ✅)

        Console.WriteLine("\n--- COPY ---");
        Console.WriteLine($"Name:  {copy.Name}");       // Laptop Pro (Updated ✅)
        Console.WriteLine($"Price: {copy.Price}");      // 95000      (Updated ✅)
    }
}
```

### 🖥️ Expected Console Output

```text
--- ORIGINAL ---
Name:  Laptop
Price: 75000

--- COPY ---
Name:  Laptop Pro
Price: 95000
```

---

## ⚖️ 6. Side-by-Side: Reference Assignment vs Copy Constructor

```csharp
// ❌ SCENARIO A: Reference Assignment (Dangerous Mutation)
Product copy = original;
copy.Price = 99999;
Console.WriteLine(original.Price); // 99999 ➔ 💥 Original was accidentally changed!

// ✅ SCENARIO B: Copy Constructor (Safe & Independent)
Product copy = new Product(original);
copy.Price = 99999;
Console.WriteLine(original.Price); // 75000 ➔ 🛡️ Original remains safe and intact!
```

---

## 🔥 7. The Big Interview Trap: Shallow Copy vs Deep Copy

> [!WARNING]
> A basic copy constructor only copies **value types** and **reference pointers**.  
> If your class contains **nested reference types** (e.g., `List<T>`, custom classes), a naive copy constructor produces a **Shallow Copy**!

### ⚠️ The Shallow Copy Trap:
```csharp
public class Order
{
    public int OrderId { get; set; }
    public List<string> Items { get; set; }

    // ❌ SHALLOW COPY:
    public Order(Order other)
    {
        this.OrderId = other.OrderId; // int copied by value ✅
        this.Items   = other.Items;   // ⚠️ Pointer copied! Both share SAME List on Heap!
    }
}

// Result:
var copy = new Order(original);
copy.Items.Add("Headphones"); 
// 💥 "Headphones" is now added to original.Items too!
```

### ✅ The Fix: Deep Copy:
```csharp
public class Order
{
    public int OrderId { get; set; }
    public List<string> Items { get; set; }

    // ✅ DEEP COPY:
    public Order(Order other)
    {
        this.OrderId = other.OrderId;
        // Allocate a brand-new List instance on Heap:
        this.Items   = new List<string>(other.Items);
    }
}
```

---

## 💡 8. Modern C# Alternatives (C# 9+)

In modern C#, you don't always need to write manual copy constructors:

### 1. `record` Types and the `with` Expression (C# 9+)
`record` types have built-in support for non-destructive mutation. The compiler synthesizes a protected copy constructor behind the scenes!

```csharp
public record ProductRecord(string Name, double Price);

var original = new ProductRecord("Laptop", 75000);
var copy = original with { Price = 95000 }; // ✅ Native clone with modification
```

### 2. `ICloneable` & `Object.MemberwiseClone()`
- `MemberwiseClone()` is a `protected` method on `System.Object` that creates a **shallow copy**.
- However, `ICloneable` is generally discouraged in modern .NET because it does not clarify whether the clone is shallow or deep. Explicit Copy Constructors are preferred.

---

## 🎓 9. Top Interview Questions & Answers

> [!IMPORTANT]
> **Q1: Does C# provide a default copy constructor like C++?**  
> **Answer:** **No.** C++ generates an implicit copy constructor if none is defined. C# does **not** provide any automatic copy constructor for classes; you must explicitly define one.

> [!TIP]
> **Q2: Can a copy constructor chain to another constructor?**  
> **Answer:** **Yes.** You can chain a copy constructor to the master constructor using `: this(...)`:  
> `public Product(Product other) : this(other.Name, other.Price, other.Category, other.InStock) { }`  
> This avoids duplicating property validation and assignment logic.

> [!CAUTION]
> **Q3: What is the difference between Shallow Copy and Deep Copy?**  
> **Answer:** 
> - **Shallow Copy:** Copies value types by value, but copies references as references (both objects point to the same child objects).
> - **Deep Copy:** Recursively duplicates all nested objects, creating completely independent copies at all levels.

> [!NOTE]
> **Q4: How does constructor chaining differ between copy constructors and inheritance?**  
> **Answer:** A copy constructor uses `: this(...)` to reuse internal constructor logic within the same class, whereas inheritance uses `: base(...)` to call the parent class constructor.

---

## 🧠 One-Line Formula to Remember

> **`=` copies the pointer (shared reference on Heap) ❌**  
> **`new ClassName(other)` copies the data into a brand-new Heap allocation ✅**