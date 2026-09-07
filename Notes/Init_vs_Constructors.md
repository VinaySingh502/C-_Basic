# `init` vs Constructors in C# — Complete Guide & Interview Notes

---

## 🎯 1-Sentence Core Difference

* **Constructor `(...)`**: A **method** that runs **FIRST** when an object is created to enforce mandatory data and initial validation.
* **`init` Property `{ get; init; }`**: An **accessor** that allows setting a property **ONLY during object creation** and locks it as **IMMUTABLE (read-only)** forever after.

---

## 📊 Quick Comparison (Memorize for Interviews)

### 1️⃣ Parameterized Constructor `(...)`
* **Syntax:** `new User("Vinay")`
* **Execution Order:** 🥇 **1st** (Runs first when object is created)
* **Immutability:** 🔒 Immutable (when paired with `{ get; }`)
* **Is it Mandatory?:** ✅ **Yes** — The compiler forces the caller to pass the arguments.
* **Where Validation Lives:** Inside the constructor body (`if (name == null) throw ...`)
* **Best Used For:** Core Business Entities, Domain Models, Banking logic.
* **C# Version:** C# 1.0 (Day one of .NET)

---

### 2️⃣ `init` Property `{ get; init; }`
* **Syntax:** `new User { Name = "Vinay" }`
* **Execution Order:** 🥈 **2nd** (Runs immediately after constructor finishes)
* **Immutability:** 🔒 **Immutable** (Permanently locked after creation window closes)
* **Is it Mandatory?:** ❌ **No** — Optional (unless marked with `required`).
* **Where Validation Lives:** Inside the `init { if (value == null) throw ... }` block.
* **Best Used For:** DTOs, Web API Request/Response models, JSON Deserialization.
* **C# Version:** C# 9.0 (.NET 5+)

---

### 3️⃣ Standard `set` Property `{ get; set; }`
* **Syntax:** `user.Name = "Vinay"`
* **Execution Order:** ⏳ Anytime throughout the application lifetime.
* **Immutability:** 🔓 **Mutable** (Can be changed anytime, anywhere).
* **Is it Mandatory?:** ❌ **No** — Can be assigned whenever needed.
* **Where Validation Lives:** Inside the `set { ... }` block.
* **Best Used For:** Entities whose state genuinely changes over time (e.g. `OrderStatus`).
* **C# Version:** C# 1.0 (Day one of .NET)

---

## 💻 Code Examples (Bite-Sized)

### 1️⃣ Option A: Constructor Arguments (`Mandatory Data`)
Use when an object **cannot exist** without this data:

```csharp
public class BankAccount
{
    public string AccountNumber { get; }

    // Constructor enforces mandatory input:
    public BankAccount(string accountNumber)
    {
        if (string.IsNullOrWhiteSpace(accountNumber))
            throw new ArgumentException("Account number is required!");
        
        AccountNumber = accountNumber;
    }
}

// In Program.cs:
var acc = new BankAccount("ACC-1001"); // ✅ Clean & Mandatory
```

---

### 2️⃣ Option B: `init` with Object Initializer (`Flexible & Immutable`)
Use when you want immutability **without writing long constructors** (e.g., DTOs):

```csharp
public class UserDto
{
    public string Name { get; init; }
    public string Email { get; init; }
}

// In Program.cs:
var user = new UserDto
{
    Name = "Vinay",
    Email = "vinay@example.com"
};

// ❌ COMPILE ERROR later in code:
// user.Name = "Rahul"; // Cannot assign to init-only property outside creation!
```

---

### 3️⃣ Option C: Adding Validation inside `init`
You can validate values inside `init` using the `value` keyword:

```csharp
public class Customer
{
    private int _age;

    public int Age
    {
        get => _age;
        init
        {
            if (value < 18)
                throw new ArgumentException("Customer must be at least 18 years old.");
            
            _age = value;
        }
    }
}

// In Program.cs:
var c1 = new Customer { Age = 25 }; // ✅ Valid
var c2 = new Customer { Age = 15 }; // 💥 Throws ArgumentException!
```

---

### 4️⃣ Option D: Combining Both (Mandatory + Optional Immutable)

```csharp
public class Order
{
    public string OrderId { get; }          // 1. Mandatory (Constructor)
    public string DiscountCode { get; init; } // 2. Optional & Immutable (init)

    public Order(string orderId)
    {
        OrderId = orderId;
    }
}

// In Program.cs:
var order = new Order("ORD-999") // 1️⃣ Constructor runs 1st
{
    DiscountCode = "FESTIVE50"   // 2️⃣ Object Initializer runs 2nd
};
```

---

## ⏱️ Execution Order Under the Hood

When you write:
```csharp
var obj = new Customer("Vinay") { Email = "vinay@test.com" };
```

The C# compiler secretly converts it to:
```csharp
// 1️⃣ Step 1: Constructor runs FIRST
Customer temp = new Customer("Vinay");

// 2️⃣ Step 2: Object Initializer runs SECOND
temp.Email = "vinay@test.com";

// 3️⃣ Step 3: Reference assigned
Customer obj = temp;
```

---

## 🧠 Real-World Analogies to Remember

* **`init` is like Wet Cement:**
  You can write your name in it while it is wet (during creation). Once it dries, it is locked in stone forever.
* **`set` is like a Whiteboard:**
  You can write, erase, and overwrite as many times as you want.
* **Constructor is a Birth Certificate:**
  You cannot be born without filling out the essential mandatory details (Name, Date of Birth).

---

## 🎓 Top 5 Interview Questions & Answers

### Q1: What is the difference between `set` and `init`?
> **Answer:** Both assign values during object creation. However, `set` allows modifications anytime throughout the object's lifetime (Mutable), whereas `init` permanently locks the property once object creation completes (Immutable).

### Q2: What is the execution order between Constructor and Object Initializer?
> **Answer:** The **Constructor always executes first**. After the constructor finishes, the **Object Initializer assigns properties second**.

### Q3: Why was `init` introduced in C# 9 when Constructors already existed?
> **Answer:** To support **immutability with Object Initializers `{ }`** without requiring boilerplate constructors with 10+ parameters, especially for DTOs and JSON deserialization.

### Q4: Can we add validation inside an `init` accessor?
> **Answer:** Yes! By declaring a private backing field and checking conditions against the `value` keyword inside `init { if (value ...) throw ... }`.

### Q5: What is the difference between Mutable and Immutable?
> **Answer:** 
> * **Mutable:** State can be changed at any time after creation (`get; set;`, `List<T>`).
> * **Immutable:** State cannot be modified once created (`get; init;`, `readonly`, `string`, `record`).
