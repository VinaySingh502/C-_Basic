# C# Notes: Reference Assignment, Shallow Copy, Deep Copy, Value Types, and Reference Types

Vinay, here are simple **C# notes you can save and remember** about reference assignment, shallow copy, deep copy, value types, and reference types.

## 1. Reference Assignment

**Meaning:** Two variables refer to the same object.

```csharp
Student a = new Student();
a.Age = "20";

Student b = a; // Reference assignment
b.Age = "30";

Console.WriteLine(a.Age); // 30
Console.WriteLine(b.Age); // 30
```

**Remember:**

```csharp
Student b = a; // Same object, no new object
```

## 2. Shallow Copy

**Meaning:** Creates a new outer object but shares nested reference objects.

```csharp
Employee emp2 = new Employee();
emp2.Name = emp1.Name;
emp2.Address = emp1.Address; // Shared reference
```

Now:

```csharp
emp2.Address.City = "Pune";

Console.WriteLine(emp1.Address.City); // Pune
Console.WriteLine(emp2.Address.City); // Pune
```

**Remember:**

```csharp
emp2.Address = emp1.Address;
```

This is reference assignment of the nested object, which is part of the shallow copy.

## 3. Deep Copy

**Meaning:** Creates new objects so changes don't affect the original.

```csharp
Employee emp2 = new Employee();
emp2.Name = emp1.Name;
emp2.Address = new Address();
emp2.Address.City = emp1.Address.City;
```

Now:

```csharp
emp2.Address.City = "Pune";

Console.WriteLine(emp1.Address.City); // Mumbai
Console.WriteLine(emp2.Address.City); // Pune
```

**Remember:**

```csharp
emp2.Address = new Address(); // New object
```

## 4. Value Type

**Meaning:** Assignment copies the actual value.

```csharp
int a = 10;
int b = a;
b = 20;

Console.WriteLine(a); // 10
Console.WriteLine(b); // 20
```

**Remember:**

```csharp
int b = a; // Copies value, not reference
```

Examples:

- `int`
- `double`
- `bool`
- `struct`

## 5. Reference Type

**Meaning:** Assignment copies the reference to an object.

```csharp
List<int> a = new() { 10, 20 };
List<int> b = a; // Reference assignment

b[0] = 100;

Console.WriteLine(a[0]); // 100
Console.WriteLine(b[0]); // 100
```

**Remember:**

```csharp
List<int> b = a; // Same list object
```

Examples:

- `class`
- `List<T>`
- `array`
- `string`

**Special case:** `string` is immutable, so you cannot modify its existing characters.

## Final conclusion: Remember these 5 rules

| Concept | Meaning |
|---|---|
| Reference assignment | Same object |
| Shallow copy | New outer object, shared nested objects |
| Deep copy | New outer object, independent nested objects |
| Value type | Copies actual value |
| Reference type | Copies reference |

## Most important lines to remember

```csharp
// 1. Reference assignment
Student b = a;

// 2. Shallow copy
Employee emp2 = new Employee();
emp2.Address = emp1.Address;

// 3. Deep copy
Employee emp2 = new Employee();
emp2.Address = new Address();
emp2.Address.City = emp1.Address.City;

// 4. Value type
int b = a;

// 5. Reference type
List<int> b = a;
```

**One key connection:** Shallow copy and deep copy describe *how objects are copied*. Value type and reference type describe *what assignment copies*.

That's the foundation of all five concepts in C#.

