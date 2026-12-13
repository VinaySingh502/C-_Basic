# C# Concept: Class and Object

## 1. Important Points

1. **Class:** A blueprint. Defining a class does not automatically create an object.
2. **`new`:** Creates an object and calls its constructor.
3. **Reference-type property:** A property whose type is a class is `null` by default unless initialized.
4. **Nested object:** Creating an `Employee` object does not automatically create an `Address` object.

## 2. Example Classes

```csharp
public class Employee
{
    public string Name { get; set; }
    public Address Address { get; set; }
}

public class Address
{
    public string City { get; set; }
}
```

## 3. Creating Objects

```csharp
Employee e1 = new Employee(); // Creates Employee object

e1.Name = "Vinay";

// e1.Address.City = "Mumbai"; // NullReferenceException: Address is null

e1.Address = new Address(); // Creates Address object

e1.Address.City = "Mumbai";

Console.WriteLine($"{e1.Name} {e1.Address.City}");
```

**Output:**

```text
Vinay Mumbai
```

## 4. Initialize Address Automatically

You can initialize `Address` when the `Employee` object is created by giving the property an initializer:

```csharp
public class Employee
{
    public string Name { get; set; }
    public Address Address { get; set; } = new Address();
}
```

Now this works without another `new Address()` statement:

```csharp
Employee e1 = new Employee();
e1.Address.City = "Mumbai";
```

> **Note:** This example assumes the `Address` class from section 2. In projects with nullable reference types enabled, you may also want to initialize `Name` and `City` or declare them nullable.

## Golden Rule to Remember

- **Class = Blueprint**
- **`new` = Object creation**
- **Reference-type property = `null` until initialized (by default)**
- **Creating one object does not automatically create another object.**

**Remember:** C# creates an object when your code instructs it to, not simply because a class is defined.

