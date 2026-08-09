# C# Memory Management — Stack, Heap & Garbage Collector (GC)

---

## 🔑 1. The Simple House & Key Analogy

| Real-World Analogy | C# Memory Term | What it stores in Code |
|---|---|---|
| **The Key in your pocket 🔑** | **STACK RAM** | Local variables & Reference Pointers (`savings`) |
| **The House on land 🏠** | **HEAP RAM** | Actual Objects created with `new` (`SavingsAccount`) |
| **The Demolition Crew 🧹** | **Garbage Collector (GC)** | Cleans up Houses on Heap when all Keys are gone |

---

## 📖 2. Official Formal Definitions (For Interviews)

### ⚡ Stack Memory
> **"Stack Memory is a fast, structured, LIFO (Last-In, First-Out) memory region managed directly by the CPU. In C#, it stores method execution frames, local value-type variables (`int`, `bool`), and reference pointers pointing to Heap objects."**

### 📦 Heap Memory
> **"Heap Memory is a large, unstructured, dynamic memory pool managed by the .NET Common Language Runtime (CLR). In C#, it stores all reference-type objects created using `new` (classes, interfaces, arrays) along with their internal instance fields and properties."**

### 🧹 Garbage Collector (GC)
> **"The Garbage Collector is an automatic memory management engine inside the .NET CLR. It continuously tracks object references on the Heap and automatically reclaims memory occupied by unreferenced objects."**

---

## 📌 3. Where Do Variables Live? (The Golden Rule)

| Where is it declared? | Name | Where does it live in RAM? |
|---|---|---|
| **Inside a Method** | Local Variable (`int age = 25`) | **STACK RAM** |
| **Inside a Class** | Field / Property (`public double Balance`) | **HEAP RAM** (Inside the Object) |

---

## 🔗 4. The Chain Reaction (Stack triggers Heap cleanup)

```text
Step 1: Method finishes executing 🔚
   │
   ▼
Step 2: Pointer variable is erased from STACK RAM 💨
   │
   ▼
Step 3: Object on HEAP now has ZERO active pointers ❌
   │
   ▼
Step 4: Garbage Collector (GC) cleans object from HEAP RAM 🧹
```

---

## 💻 5. Code Example from Your Project

```csharp
using System;

namespace CSharpLearningApp;

public class Program
{
    public static void Main(string[] args)
    {
        // 📍 STACK: 'savings' pointer variable (~8 bytes)
        // 📍 HEAP:  'new SavingsAccount(...)' object (~86 bytes)
        SavingsAccount savings = new SavingsAccount("SA-101", "Vinay", 5000);

        // Uses STACK pointer to update HEAP Balance to 7000
        savings.Deposit(2000);

        // Disconnect pointer
        savings = null;

        // Manually inspect or trigger GC if needed
        GC.Collect(); // Forces GC cleanup
    }
}
```

---

## 🧠 1-Line Summary for Interviews

> *"**Stack** stores fast local variables and object pointers; **Heap** stores the actual objects created with `new`; and the **Garbage Collector** automatically cleans Heap objects when Stack pointers disappear."*
