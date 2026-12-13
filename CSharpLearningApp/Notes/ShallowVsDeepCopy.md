# Shallow Copy vs Deep Copy — Complete Reference Guide

---

## 1️⃣ Shallow Copy (Shared Inner Object)

### 📖 Explanation:
* **How it works:** Creates a **`new` outer object**, copies simple values (`int`, `string`), and **shares the same reference** for nested objects (`CarBrand = cs.CarBrand`).
* **When to use:** When you only need a new outer wrapper and **want** to share the same inner object (or inner data is read-only).
* **Analogy:** Two different cars sharing the **same single spare tire**. If you puncture it in Car 2, Car 1's tire is punctured too!

### 💻 Full Code Example:
```csharp
using System;

namespace CSharpLearningApp;

public class CarTier
{
    public string CarName { get; set; }
    public int Price { get; set; }
}

public class CarService
{
    public string CarEngine_name { get; set; }
    public int Type { get; set; }
    public CarTier CarBrand { get; set; }
}

// Program.cs:
public class Program
{
    public static void Main(string[] args)
    {
        CarService cs1 = new CarService
        {
            CarEngine_name = "Ultra",
            Type = 1,
            CarBrand = new CarTier { CarName = "Lux", Price = 12 }
        };

        // ✅ SHALLOW COPY: 'new' CarService, but SAME CarTier!
        CarService cs2 = new CarService
        {
            CarEngine_name = cs1.CarEngine_name,
            Type = cs1.Type,
            CarBrand = cs1.CarBrand   // 👈 Shared! No 'new CarTier()'
        };

        cs2.Type = 2;                   // Only changes cs2.Type
        cs2.CarBrand.CarName = "Basic"; // ⚠️ ALSO changes cs1.CarBrand.CarName!

        Console.WriteLine($"cs1: Type={cs1.Type}, Brand={cs1.CarBrand.CarName}"); // Type=1, Brand=Basic
        Console.WriteLine($"cs2: Type={cs2.Type}, Brand={cs2.CarBrand.CarName}"); // Type=2, Brand=Basic
    }
}
```

---

## 2️⃣ Deep Copy (100% Independent Copy)

### 📖 Explanation:
* **How it works:** Creates a **`new` outer object** **AND** a **`new` inner object** for every nested class (`CarBrand = new CarTier { ... }`).
* **When to use:** When the copied object must be **completely independent** so changes to `cs2` never affect `cs1` (95% of real-world cases).
* **Analogy:** Photocopying a folder **and** buying a brand-new notebook inside it. Writing in the new notebook never touches the old one!

### 💻 Full Code Example:
```csharp
using System;

namespace CSharpLearningApp;

public class CarTier
{
    public string CarName { get; set; }
    public int Price { get; set; }
}

public class CarService
{
    public string CarEngine_name { get; set; }
    public int Type { get; set; }
    public CarTier CarBrand { get; set; }
}

// Program.cs:
public class Program
{
    public static void Main(string[] args)
    {
        CarService cs1 = new CarService
        {
            CarEngine_name = "Ultra",
            Type = 1,
            CarBrand = new CarTier { CarName = "Lux", Price = 12 }
        };

        // ✅ DEEP COPY: 'new' CarService + 'new' CarTier!
        CarService cs2 = new CarService
        {
            CarEngine_name = cs1.CarEngine_name,
            Type = cs1.Type,
            CarBrand = new CarTier               // 👈 Brand new CarTier in memory!
            {
                CarName = cs1.CarBrand.CarName,
                Price = cs1.CarBrand.Price
            }
        };

        cs2.Type = 2;
        cs2.CarBrand.CarName = "Sport"; // ✅ Safe! cs1 stays "Lux"

        Console.WriteLine($"cs1: Type={cs1.Type}, Brand={cs1.CarBrand.CarName}"); // Type=1, Brand=Lux
        Console.WriteLine($"cs2: Type={cs2.Type}, Brand={cs2.CarBrand.CarName}"); // Type=2, Brand=Sport
    }
}
```

---

## 3️⃣ Collections (`List<T>`, Arrays `[]`, `Dictionary`) — Shallow vs Deep Copy

### 📖 Explanation:
* **How it works:** Lists (`List<T>`), Arrays (`int[]`), and Dictionaries (`Dictionary<K, V>`) are **reference types**!
* **Trap 1 (Shallow):** Writing `order2.Items = order1.Items;` shares the **exact same list**. Calling `order2.Items.Add(...)` adds it to `order1` too!
* **Trap 2 (List of Objects):** If you have `List<Product>`, doing `new List<Product>(order1.Products)` only copies the **list container** — the `Product` objects inside are still shared unless you `new Product` for each item!

### 💻 Full Code Example (`List<string>`, `int[]`, and `List<Item>`):
```csharp
using System;
using System.Collections.Generic;

namespace CSharpLearningApp;

public class Item
{
    public string Name { get; set; }
}

public class Order
{
    public List<string> Tags { get; set; }      // List of simple values (strings)
    public int[] Prices { get; set; }           // Array
    public List<Item> Items { get; set; }       // List of objects (nested class!)
}

// Program.cs:
public class Program
{
    public static void Main(string[] args)
    {
        Order order1 = new Order
        {
            Tags = new List<string> { "Fast", "Sale" },
            Prices = new int[] { 100, 200 },
            Items = new List<Item>
            {
                new Item { Name = "Laptop" },
                new Item { Name = "Mouse" }
            }
        };

        // ❌ SHALLOW COPY OF COLLECTIONS (All collections shared!)
        Order shallowOrder = new Order
        {
            Tags = order1.Tags,
            Prices = order1.Prices,
            Items = order1.Items
        };
        shallowOrder.Tags.Add("VIP");          // ⚠️ Also added to order1.Tags!
        shallowOrder.Prices[0] = 999;          // ⚠️ Also changes order1.Prices[0]!
        shallowOrder.Items[0].Name = "Phone";  // ⚠️ Also changes order1.Items[0].Name!

        // Reset values for Deep Copy demo
        order1.Tags.Remove("VIP");
        order1.Prices[0] = 100;
        order1.Items[0].Name = "Laptop";

        // ✅ DEEP COPY OF COLLECTIONS
        Order deepOrder = new Order
        {
            // 1. Deep copy List<string>: pass old list into 'new List<string>(...)'
            Tags = new List<string>(order1.Tags),

            // 2. Deep copy Array: '(int[])order1.Prices.Clone()' or loop
            Prices = (int[])order1.Prices.Clone(),

            // 3. Deep copy List<Item> (List of Objects): 'new List' + 'new Item' for each!
            Items = new List<Item>()
        };

        foreach (Item item in order1.Items)
        {
            deepOrder.Items.Add(new Item { Name = item.Name }); // 👈 'new Item' for each!
        }

        // Modify deepOrder — order1 stays 100% safe!
        deepOrder.Tags.Add("New");
        deepOrder.Prices[0] = 500;
        deepOrder.Items[0].Name = "Tablet";

        Console.WriteLine($"order1: Tags={order1.Tags.Count}, Price[0]={order1.Prices[0]}, Item[0]={order1.Items[0].Name}");
        // Output: order1: Tags=2, Price[0]=100, Item[0]=Laptop ✅

        Console.WriteLine($"deep:   Tags={deepOrder.Tags.Count}, Price[0]={deepOrder.Prices[0]}, Item[0]={deepOrder.Items[0].Name}");
        // Output: deep:   Tags=3, Price[0]=500, Item[0]=Tablet ✅
    }
}
```

---

## 4️⃣ Bank Example (Joint Account vs Independent Account)

### 📖 Explanation:
* **Outer (`O`):** `BankCustomer` (the customer folder)
* **Inner (`I`):** `MainAccount` (`Account` class — `AccountNumber`, `Balance`)
* **Collection (`C`):** `Transactions` (`List<Transaction>` — `Description`, `Amount`)
* **Analogy:**
  * **Shallow Copy = Joint Bank Account** 👫 — 2 customers sharing **1 balance** and **1 passbook**. If Customer 2 sets balance to `0`, Customer 1 loses all money too!
  * **Deep Copy = Brand-New Separate Account** 🏦 — Customer 2 gets a **`new Account`**, **`new List<Transaction>()`**, and **`new Transaction`** for every item. Customer 1 stays 100% safe!

### 💻 Full Code Example:
```csharp
using System;
using System.Collections.Generic;

namespace CSharpLearningApp;

public class Account
{
    public required string AccountNumber { get; set; }
    public double Balance { get; set; }
}

public class Transaction
{
    public required string Description { get; set; }
    public double Amount { get; set; }
}

public class BankCustomer
{
    public required string CustomerName { get; set; }
    public required Account MainAccount { get; set; }
    public List<Transaction> Transactions { get; set; } = new();
}

// Program.cs:
public class BankApp
{
    public static void Main()
    {
        BankCustomer c1 = new()
        {
            CustomerName = "Vinay",
            MainAccount = new Account { AccountNumber = "ACC101", Balance = 50000 },
            Transactions = new List<Transaction>
            {
                new Transaction { Description = "Salary", Amount = 50000 },
                new Transaction { Description = "Rent", Amount = -10000 }
            }
        };

        // =========================================================
        // 1. SHALLOW COPY (Joint Account — Inner & List Shared!)
        // =========================================================
        BankCustomer cShallow = new()
        {
            CustomerName = c1.CustomerName,
            MainAccount = c1.MainAccount,     // ❌ Shared! (no 'new Account')
            Transactions = c1.Transactions    // ❌ Shared! (no 'new List')
        };

        cShallow.MainAccount.Balance = 0; // ⚠️ Also changes c1.MainAccount.Balance to 0!
        cShallow.Transactions.Add(new Transaction { Description = "Shopping", Amount = -5000 }); // ⚠️ c1 Count becomes 3!

        Console.WriteLine($"Shallow -> c1 Balance={c1.MainAccount.Balance}, Count={c1.Transactions.Count}");
        Console.WriteLine($"Shallow -> cShallow Balance={cShallow.MainAccount.Balance}, Count={cShallow.Transactions.Count}");

        // Reset c1 Balance before testing Deep Copy
        c1.MainAccount.Balance = 50000;

        // =========================================================
        // 2. DEEP COPY (Independent Account — O + I + C all 'new'!)
        // =========================================================
        BankCustomer cDeep = new() // ✅ O: new Outer (BankCustomer)
        {
            CustomerName = c1.CustomerName,
            MainAccount = new Account // ✅ I: new Inner (Account)
            {
                AccountNumber = c1.MainAccount.AccountNumber,
                Balance = c1.MainAccount.Balance
            },
            Transactions = new List<Transaction>() // ✅ C: new Collection (List)
        };

        // ✅ C (Part 2): Loop c1.Transactions and bring values into cDeep with 'new Transaction'
        foreach (var item in c1.Transactions)
        {
            cDeep.Transactions.Add(new Transaction
            {
                Description = item.Description,
                Amount = item.Amount
            });
        }

        // Modify cDeep — c1 stays 100% safe!
        cDeep.MainAccount.Balance = 99999;
        cDeep.Transactions[0].Description = "Bonus";
        cDeep.Transactions[0].Amount = 9999;
        cDeep.Transactions.Add(new Transaction { Description = "Gift", Amount = 2000 });

        Console.WriteLine($"\nDeep -> c1    Balance={c1.MainAccount.Balance}, Count={c1.Transactions.Count}, [0]={c1.Transactions[0].Description}");
        Console.WriteLine($"Deep -> cDeep Balance={cDeep.MainAccount.Balance}, Count={cDeep.Transactions.Count}, [0]={cDeep.Transactions[0].Description}");
    }
}
```

---

## 📊 Summary Comparison

| Copy Type | Outer Object | Simple Types (`int`, `string`) | Nested Class (`CarTier`) | Collection (`List`, `Array`) |
|---|---|---|---|---|
| **Reference (`a = b`)** | ❌ Shared | ❌ Shared | ❌ Shared | ❌ Shared |
| **Shallow Copy** | ✅ `new` | ✅ Copied | ❌ **Shared** | ❌ **Shared** |
| **Deep Copy** | ✅ `new` | ✅ Copied | ✅ **`new`** | ✅ **`new` (+ `new` each item if objects)** |

---

## 🧠 Summary Table

| Copy Type | Real-Life Analogy | When to use in C#? |
|---|---|---|
| **Shallow Copy** | Two cars sharing 1 spare tire | Want a new top-level object, okay sharing nested objects |
| **Deep Copy** | Photocopying folder + buying a new notebook inside | Need a 100% independent copy (default safe choice) |
| **Collection Deep Copy** | Buying a new bag + putting new items inside | Copying `List<T>`, `int[]`, or `Dictionary<K,V>` safely |

## 🧠 Interview 1-Line Answer

> *"A Shallow Copy creates a new outer object but shares references to nested objects and collections, whereas a Deep Copy creates new instances for the outer object as well as all nested mutable objects and collections so changes in the copy never affect the original."*

---

## 🧠 The "O - I - C" Memory Formula

Whenever you write a **Deep Copy**, remember **O - I - C**:

```
O — Outer Object   (new outer class)
I — Inner Objects  (new every nested class)
C — Collections    (new List / Array + new each object inside)
```

### 1️⃣ Simple `List<string>` / `List<int>` (List of values)
```csharp
copy.Tags = new List<string>(original.Tags); // ✅ One line!
```

### 2️⃣ Array (`int[]`, `string[]`)
```csharp
copy.Prices = (int[])original.Prices.Clone(); // ✅ One line!
```

### 3️⃣ `List<MyClass>` (List of objects — needs `new` TWICE!)
1. **`new List<Transaction>()`** (new empty bag)
2. **`Add(new Transaction { ... })`** inside `foreach` (brings values from `c1` into fresh `new` objects)

```csharp
copy.Transactions = new List<Transaction>();
foreach (var item in c1.Transactions)
{
    copy.Transactions.Add(new Transaction { Description = item.Description, Amount = item.Amount }); // ✅ Must 'new' each item!
}
```

---

## 🛑 The Golden Rule to Remember (The 1-Second Check):

> **"If you copy a class, `List`, or array with just `=` (NO `new`) — IT IS A SHALLOW COPY."**
> **"If you see `new` for the outer object, `new` for inner objects, AND `new` for collections — IT IS A DEEP COPY!"**

If you ever get confused while coding, just check every field in your class:
1. Is it `int`, `double`, `bool`, `string`? $\rightarrow$ Just `=` (safe!).
2. Is it a `class`, `List<>`, or `[]` array? $\rightarrow$ Needs `new` to be a Deep Copy! 💡
