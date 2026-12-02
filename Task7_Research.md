# Task 7 — Research Activity

**Module:** CS6004NI Application Development  
**Selected Prompt:** Option A — How constructors help software development

---

## How Constructors Contribute to Software Development

In object-oriented programming, a constructor is a special member invoked automatically whenever an instance of a class is created with `new`. Its primary role is **object initialization**: establishing every required field, property, and invariant before any caller can interact with the object. Rather than relying on callers to remember to set individual fields after instantiation (which risks leaving strings empty, numbers at `0`, or references `null`), a parameterized constructor accepts the required data up front and guarantees that the object starts in a valid, usable state.

This guarantee directly strengthens **code reliability**. Once a class defines a parameterized constructor (without exposing an unsafe parameterless one), the compiler enforces that callers supply all required arguments at creation time. Combined with input validation inside the constructor body and `readonly` fields for immutable state, constructors prevent incomplete or invalid objects from ever entering the rest of the application, dramatically reducing default-value bugs and defensive null/range checks scattered throughout methods.

Constructors also improve long-term **maintainability** by centralizing setup logic in a single, predictable place. If business rules change—for example, requiring an extra dependency, applying a new default value, or adding a validation rule—developers update the constructor once instead of hunting down every creation site across the codebase. Constructor overloading (and optional parameters) further allows a class to support common defaults cleanly while keeping initialization consistent.

---

## Real-World Use Cases

### 1. `BankAccount` — Enforcing Valid Opening State
A financial account should never exist without an owner or with a negative opening balance. A constructor validates both arguments immediately so downstream methods (`Deposit`, `Withdraw`) can rely on valid state.

```csharp
public class BankAccount
{
    public readonly string Owner;
    public decimal Balance;

    public BankAccount(string owner, decimal openingBalance)
    {
        if (string.IsNullOrWhiteSpace(owner))
            throw new ArgumentException("Owner name is required.", nameof(owner));
        if (openingBalance < 0)
            throw new ArgumentOutOfRangeException(nameof(openingBalance), "Opening balance cannot be negative.");

        Owner = owner;
        Balance = openingBalance;
    }
}
```

### 2. `HttpRequest` — Required Parameters with Sensible Defaults
An outgoing HTTP request always needs a target URL and HTTP method, while headers or timeout settings can use safe defaults if omitted. A constructor enforces the mandatory inputs while initializing optional collections so callers never hit a `NullReferenceException`.

```csharp
public class HttpRequest
{
    public string Url;
    public string Method;
    public Dictionary<string, string> Headers;

    public HttpRequest(string url, string method = "GET")
    {
        if (string.IsNullOrWhiteSpace(url))
            throw new ArgumentException("URL is required.", nameof(url));

        Url = url;
        Method = method;
        Headers = new Dictionary<string, string>();
    }
}
```

### 3. `DatabaseConnection` — Validating Configuration Before Any Query Runs
A database connection wrapper depends on a valid connection string before it can open sockets or execute SQL. Requiring the connection string in the constructor ensures no unconfigured connection object can be passed around the application.

```csharp
public class DatabaseConnection
{
    public readonly string ConnectionString;

    public DatabaseConnection(string connectionString)
    {
        if (string.IsNullOrWhiteSpace(connectionString))
            throw new ArgumentException("A valid connection string is required.", nameof(connectionString));

        ConnectionString = connectionString;
    }
}
```

---

## References

- Microsoft Learn. *Constructors (C# programming guide).* https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors
- Microsoft Learn. *Classes and objects (C# fundamentals).* https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/objects
- Microsoft Learn. *Object-Oriented programming (C#).* https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/
- CS6004NI Application Development. [Week 4 Lecture Notes](Week%204%20Lecture%20Notes.md).
