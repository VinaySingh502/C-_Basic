# Constructor Chaining — Bank Account Example

## What is Constructor Chaining?

Constructor chaining means one constructor calls another constructor using `: this(...)`.
The constructor being called (the **Master**) always runs **first**, before the body of the calling constructor.

---

## The Golden Rule

> **Master Constructor** = Logic that EVERY object needs, no matter how it is created.
> **Chained Constructor Body** = Extra logic ONLY for that specific scenario.

Let me make it super concrete with a **Bank Account** example:

---

## 🏦 Bank Account — Real Scenario

```csharp
public class BankAccount
{
    public string AccountNumber { get; set; }
    public string AccountType   { get; set; }
    public double Balance        { get; set; }

    // ✅ MASTER — handles ALL the core logic
    public BankAccount(string accountNumber, string accountType, double balance)
    {
        this.AccountNumber = accountNumber;
        this.AccountType   = accountType;
        this.Balance       = balance;

        Console.WriteLine("✅ Account created in database");  // core logic
    }

    // ─────────────────────────────────────────────
    // Called when: new BankAccount()
    // Scenario: Walk-in customer, bank gives defaults
    // ─────────────────────────────────────────────
    public BankAccount() : this("ACC-DEFAULT", "Savings", 0)
    {
        // Master already created the account ✅
        // NOW — extra step ONLY for this scenario:
        Console.WriteLine("📧 Send welcome email to new walk-in customer");
        Console.WriteLine("🎁 Add ₹500 joining bonus for new account");
    }

    // ─────────────────────────────────────────────
    // Called when: new BankAccount("ACC-001", 50000)
    // Scenario: Online customer brings their own account number & balance
    // ─────────────────────────────────────────────
    public BankAccount(string accountNumber, double balance) : this(accountNumber, "Current", balance)
    {
        // Master already created the account ✅
        // NOW — extra step ONLY for this scenario:
        Console.WriteLine("🔐 Enable 2-factor authentication for online user");
        Console.WriteLine("📱 Send OTP to verify mobile number");
    }
}
```

---

## 🔍 Now See What Happens

### Case 1 — Walk-in customer
```csharp
new BankAccount()
```
```
✅ Account created in database       ← Master runs
📧 Send welcome email                ← Parameterless body runs
🎁 Add ₹500 joining bonus            ← Parameterless body runs
```

### Case 2 — Online customer
```csharp
new BankAccount("ACC-001", 50000)
```
```
✅ Account created in database       ← Master runs
🔐 Enable 2-factor authentication   ← 2-param body runs
📱 Send OTP to verify mobile         ← 2-param body runs
```

---

## 💡 The Key Insight

> Walk-in customer should NOT get OTP verification.
> Online customer should NOT get ₹500 joining bonus.

That **specific-to-the-situation** logic — that's what goes in the chained constructor's body.

| Action                  | Walk-in `new BankAccount()` | Online `new BankAccount("ACC-001", 50000)` |
|-------------------------|:---------------------------:|:------------------------------------------:|
| Create account in DB    | ✅ Both                     | ✅ Both                                    |
| Welcome email + bonus   | ✅ Yes                      | ❌ No                                      |
| OTP + 2FA               | ❌ No                       | ✅ Yes                                     |

**Master** = what EVERYONE needs  
**Chained body** = what ONLY THIS TYPE of caller needs

---

## 💻 Full Runnable Implementation — Bank Account Demo (`Program.cs`)

```csharp
using System;

namespace CSharpLearningApp;

public class BankAccount
{
    public string AccountNumber { get; set; }
    public string AccountType   { get; set; }
    public double Balance       { get; set; }

    // ✅ MASTER — handles ALL the core logic (every account needs this)
    public BankAccount(string accountNumber, string accountType, double balance)
    {
        this.AccountNumber = accountNumber;
        this.AccountType   = accountType;
        this.Balance       = balance;

        Console.WriteLine("✅ [Master] Account created in database");
    }

    // ─────────────────────────────────────────────────────────
    // Scenario 1: Walk-in customer, bank assigns default values
    // ─────────────────────────────────────────────────────────
    public BankAccount() : this("ACC-DEFAULT", "Savings", 0)
    {
        // Master already ran first ✅
        // Extra steps ONLY for walk-in scenario:
        Console.WriteLine("📧 Send welcome email to new walk-in customer");
        Console.WriteLine("🎁 Add ₹500 joining bonus for new account");
    }

    // ─────────────────────────────────────────────────────────
    // Scenario 2: Online customer provides account number & deposit
    // ─────────────────────────────────────────────────────────
    public BankAccount(string accountNumber, double balance) : this(accountNumber, "Current", balance)
    {
        // Master already ran first ✅
        // Extra steps ONLY for online scenario:
        Console.WriteLine("🔐 Enable 2-factor authentication for online user");
        Console.WriteLine("📱 Send OTP to verify mobile number");
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        Console.WriteLine("=== SCENARIO 1: Walk-in Customer ===");
        BankAccount walkIn = new BankAccount();

        Console.WriteLine("\n=== SCENARIO 2: Online Customer ===");
        BankAccount online = new BankAccount("ACC-001", 50000);
    }
}
```

### 🖥️ Bank Account Console Output

```text
=== SCENARIO 1: Walk-in Customer ===
✅ [Master] Account created in database
📧 Send welcome email to new walk-in customer
🎁 Add ₹500 joining bonus for new account

=== SCENARIO 2: Online Customer ===
✅ [Master] Account created in database
🔐 Enable 2-factor authentication for online user
📱 Send OTP to verify mobile number
```

---

## 🚀 Advanced Chaining: Combining `: base()` and `: this()` (Inheritance Chaining)

When working with inheritance, constructor chaining can span across both the **same class** (`: this`) and the **parent class** (`: base`).

### 💻 Code from `Program.cs`

```csharp
using System;

namespace CSharpLearningApp;

// 1. BASE (PARENT) CLASS
public class Parent
{
    public Parent()
    {
        // Executes FIRST
        Console.WriteLine("--> [1] Parent constructor (:base) executed first");
    }
}

// 2. CHILD CLASS
public class Child : Parent
{
    // Calling constructor uses ': this("Hello")'
    public Child()
        : this("Hello from Child")
    {
        // Executes LAST
        Console.WriteLine("--> [3] Child parameterless constructor body executed last");
    }

    // Chained constructor uses ': base()'
    public Child(string message)
        : base()
    {
        // Executes SECOND
        Console.WriteLine(
            $"--> [2] Child parameterized constructor (:this target) received: \"{message}\""
        );
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        Console.WriteLine("Creating: Child c = new Child();\n");
        Child c = new Child();
    }
}
```

### 🖥️ Expected Console Output

```text
Creating: Child c = new Child();

--> [1] Parent constructor (:base) executed first
--> [2] Child parameterized constructor (:this target) received: "Hello from Child"
--> [3] Child parameterless constructor body executed last
```

---

## ⏱️ Execution Order Under the Hood (Why [1] ➔ [2] ➔ [3]?)

When `new Child()` is invoked, the call sequence unfolds like this:


---

## ⚖️ Quick Comparison: `: this()` vs `: base()`

| Feature | `: this(...)` | `: base(...)` |
| :--- | :--- | :--- |
| **Target** | Another constructor in the **same class** | A constructor in the **parent/base class** |
| **Purpose** | Code reuse, default parameter values | Base class initialization |
| **Execution Timing** | Target constructor runs **before** caller's body | Base constructor runs **before** child constructor's body |
| **Can use both in 1 declaration?** | ❌ No (Syntax Error) | ❌ No (Syntax Error) |
| **Can be chained together?** | ✅ Yes! (`Child()` ➔ `: this` ➔ `Child(msg)` ➔ `: base` ➔ `Parent()`) |

---

## 🎓 Top Interview Questions & Traps

> [!IMPORTANT]
> **Q1: Can a constructor have both `: this()` and `: base()` on the same header?**  
> **Answer:** **No.** C# syntax allows only one constructor initializer per constructor (`: this(...)` OR `: base(...)`). Attempting to write both results in a compile error. You can, however, chain them sequentially across multiple constructors as demonstrated in `Child`.

> [!NOTE]
> **Q2: What happens if a child constructor omits `: base()`?**  
> **Answer:** The C# compiler automatically injects an implicit call to `: base()` (the parameterless parent constructor). If the parent class has defined an explicit parameterized constructor and NO parameterless constructor, compilation fails with: `CS7036: There is no argument given that corresponds to the required parameter`.

> [!WARNING]
> **Q3: Can constructor chaining cause an infinite loop?**  
> **Answer:** No, the C# compiler detects recursive constructor calls at compile time:  
> `CS0518: Constructor '...' cannot call itself` (directly or indirectly).


