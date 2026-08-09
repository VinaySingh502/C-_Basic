# C# Extension Methods — Complete Guide & Reference Notes

---

## 🚀 1. What is an Extension Method?

An **Extension Method** allows you to **add brand-new methods to existing types** (`string`, `int`, `DateTime`, `double`, `List<T>`) **WITHOUT modifying their original source code** and without creating a subclass.

It enables clean **Dot Notation** syntax:
- **Without Extension Method:** `StringUtils.WordCount(myText)` ❌ (Clunky)
- **With Extension Method:** `myText.WordCount()` ✅ (Clean & Natural!)

---

## 🛠️ 2. The 3 Golden Rules

To create an Extension Method in C#, you MUST follow 3 rules:

1. **Static Class:** The container class must be `public static class`.
2. **Static Method:** The method itself must be `public static`.
3. **`this` Keyword:** The first parameter must start with `this` followed by the target type (`this string text`, `this int number`).

```csharp
public static class MyExtensionUtilities // Rule 1: Static Class
{
    // Rule 2 & 3: Public Static Method + 'this' on 1st parameter
    public static int WordCount(this string text)
    {
        // Method body
    }
}
```

---

## ❓ 3. Why `this string text`? (How It Works)

The **`this`** keyword acts as a target marker for the C# compiler:

1. **Target Marker:** It tells C# to attach `WordCount()` directly to the `string` type menu.
2. **Automatic Parameter Passing:** When you call `sentence.WordCount()`, C# automatically takes `sentence` from the left of the dot (`.`) and passes it into `this string text`!

```text
 sentence . WordCount ()
    │
    └─────> Automatically passed into (this string text)
```

---

## 💻 4. Practical Code Example (Task 22 Implementation)

```csharp
using System;

namespace CSharpLearningApp;

public static class MyExtensionUtilities
{
    // 📍 Extension #1: Counts words in a string
    public static int WordCount(this string text)
    {
        if (string.IsNullOrWhiteSpace(text))
        {
            return 0;
        }

        return text.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;
    }

    // 📍 Extension #2: Checks if an integer is Prime
    public static bool IsPrime(this int number)
    {
        if (number <= 1)
        {
            return false;
        }

        // Loop from 2 up to (number - 1)
        // (We start at i = 2 because all numbers divide by 1!)
        for (int i = 2; i < number; i++)
        {
            if (number % i == 0) // If divisible by i, it is NOT prime
            {
                return false;
            }
        }

        return true;
    }
}
```

---

## 🔍 5. How C# passes the value under the hood

this is the magic word that turns a normal static method into an Extension Method.

          string sentence = "C# Extension Methods are very powerful";
          Console.WriteLine($"Word Count: {sentence.WordCount()}"); // Output: 5

          int myNum = 11;
          Console.WriteLine($"Is 17 Prime? {myNum.IsPrime()}"); 

---


