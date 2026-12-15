# Shallow Copy vs Deep Copy — Complete Reference Guide (Bank Example)

---

## 1️⃣ Shallow Copy (Joint Bank Account)

### 📖 Explanation:
* **How it works:** Creates a **`new` outer object** (`BankCustomer`), copies simple values (`string`, `double`), and **shares the same reference** for inner objects (`MainAccount = c1.MainAccount`) and collections (`Transactions = c1.Transactions`).
* **When to use:** When you only need a new outer wrapper and **want** to share the same inner object/list.
* **Analogy:** **Joint Bank Account** 👫 — Two customers (`c1` and `cShallow`) sharing **1 balance** and **1 passbook**. If `cShallow` sets balance to `0`, `c1`'s balance becomes `0` too!

---

## 2️⃣ Deep Copy (Independent Bank Account + `List<Transaction>`)

### 📖 Explanation:
* **How it works:** Creates a **`new` outer object** (`BankCustomer`), **`new` inner object** (`new Account`), AND **`new` collection** (`new List<Transaction>()`) with **`new Transaction`** for every item inside.
* **When to use:** When the copied object must be **100% independent** so changes to `cDeep` never affect `c1` (95% of real-world cases).
* **Analogy:** **Brand-New Separate Bank Account** 🏦 — Customer `cDeep` gets their own separate account and passbook. Spending money or adding transactions in `cDeep` never touches `c1`!

---

# Simple Difference

## For a single object

    Transactions = new Transactions
    {
        Description = "salary",
        Amount = 50000
    };

## For a list of objects

    Transactions = new List<Transaction>
                {
                    new Transaction { Description = "Salary", Amount = 50000 },
                    new Transaction { Description = "Rent", Amount = -10000 }
                }

## Remember this rule

- `new Deposit { }` creates one Deposit object.
- `new List<Deposit> { }` creates a list containing Deposit objects.
- That's why you need `new Deposit` inside the list.

### 💻 Full Code Example (Bank Account — Shallow vs Deep Copy):
```csharp
using System;
using System.Collections.Generic;

namespace CSharpLearningApp
{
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
            // 1. SHALLOW COPY (Joint Account — Inner & List Shared)
            // =========================================================
            BankCustomer cShallow = new()              // ✅ O: new Outer (BankCustomer)
            {
                CustomerName = c1.CustomerName,
                MainAccount = c1.MainAccount,          // ❌ Shared! (no 'new Account')
                Transactions = c1.Transactions         // ❌ Shared! (no 'new List')
            };

            cShallow.MainAccount.Balance = 0;          // ⚠️ Also changes c1.MainAccount.Balance to 0!
            cShallow.Transactions.Add(new Transaction { Description = "Shopping", Amount = -5000 }); // ⚠️ c1 Count becomes 3!

            Console.WriteLine($"{c1.MainAccount.Balance},{c1.Transactions.Count},{cShallow.MainAccount.Balance} , {cShallow.Transactions.Count}");

            // =========================================================
            // 2. DEEP COPY (Independent Account — O + I + C all 'new')
            // =========================================================
            BankCustomer cDeep = new()                 // ✅ O: new Outer (BankCustomer)
            {
                CustomerName = c1.CustomerName,
                MainAccount = new Account              // ✅ I: new Inner (Account)
                {
                    AccountNumber = c1.MainAccount.AccountNumber,
                    Balance = c1.MainAccount.Balance
                },
                Transactions = new List<Transaction>() // ✅ C: new Collection (List)
            };

            // ✅ C (Part 2): Loop c1.Transactions and bring values into cDeep with 'new Transaction'
            foreach (var item in c1.Transactions)
            {
                cDeep.Transactions.Add(new Transaction { Description = item.Description, Amount = item.Amount });
            }

            // Test modifications on cDeep — c1 stays 100% safe!
            cDeep.MainAccount.Balance = 99999;
            cDeep.Transactions[0].Amount = 9999;
            cDeep.Transactions[0].Description = "Bonus";
            cDeep.Transactions.Add(new Transaction { Description = "gift", Amount = 2000 });

            Console.WriteLine($"c1:    Balance={c1.MainAccount.Balance}, Count={c1.Transactions.Count}, [0]={c1.Transactions[0].Description}");
            Console.WriteLine($"cDeep: Balance={cDeep.MainAccount.Balance}, Count={cDeep.Transactions.Count}, [0]={cDeep.Transactions[0].Description}");
        }
    }
}
```

---

## 📊 Summary Comparison

| Copy Type | Outer (`BankCustomer`) | Simple Types (`string`, `double`) | Inner Class (`Account`) | Collection (`List<Transaction>`) |
|---|---|---|---|---|
| **Reference (`c2 = c1`)** | ❌ Shared | ❌ Shared | ❌ Shared | ❌ Shared |
| **Shallow Copy** | ✅ `new` | ✅ Copied | ❌ **Shared** | ❌ **Shared** |
| **Deep Copy** | ✅ `new` | ✅ Copied | ✅ **`new`** | ✅ **`new List` + `new Transaction` each** |

---

## 🧠 Summary Table

| Copy Type | Bank Analogy | When to use in C#? |
|---|---|---|
| **Shallow Copy** | Joint Bank Account (1 shared balance & passbook) | Want a new top-level object, okay sharing nested objects |
| **Deep Copy** | Brand-new separate Account & Passbook | Need a 100% independent copy (default safe choice) |

## 🧠 Interview 1-Line Answer

> *"A Shallow Copy creates a new outer object but shares references to nested objects and collections, whereas a Deep Copy creates new instances for the outer object as well as all nested mutable objects and collections so changes in the copy never affect the original."*

---

## 🧠 The "O - I - C" Memory Formula

Whenever you write a **Deep Copy**, remember **O - I - C**:

```
O — Outer Object   (new BankCustomer)
I — Inner Object   (new Account)
C — Collection     (new List<Transaction>() + new Transaction in foreach)
```

### ⚠️ `List<Transaction>` needs `new` TWICE!
1. **`new List<Transaction>()`** (new empty bag)
2. **`Add(new Transaction { ... })`** inside `foreach` (brings values from `c1` into fresh `new` objects)

```csharp
cDeep.Transactions = new List<Transaction>();
foreach (var item in c1.Transactions)
{
    cDeep.Transactions.Add(new Transaction { Description = item.Description, Amount = item.Amount }); // ✅ Must 'new' each item!
}
```

---

## 🛑 The Golden Rule to Remember (The 1-Second Check):

> **"If you copy a class or `List` with just `=` (NO `new`) — IT IS A SHALLOW COPY."**
> **"If you see `new` for Outer, `new` for Inner, AND `new` for Collection + items — IT IS A DEEP COPY!"**

If you ever get confused while coding, check every field in your class:
1. Is it `int`, `double`, `bool`, `string`? $\rightarrow$ Just `=` (safe!).
2. Is it a `class` (`Account`) or `List<Transaction>`? $\rightarrow$ Needs `new` to be a Deep Copy! 💡
