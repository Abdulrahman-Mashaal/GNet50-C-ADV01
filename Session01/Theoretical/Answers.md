# Session 01 – Generics Questions

## Q1. Generic Classes

**a) What is a generic class?**

A generic class is a class declared with one or more type parameters, such as `<T>`. The type parameter is a placeholder, and the actual type is specified when the class is used, not when it is written.

For example:

```csharp
public class Box<T>
{
    public T Value { get; set; }

    public Box(T value)
    {
        Value = value;
    }
}
```

```csharp
// Usage
Box<int> intBox = new Box<int>(123);
Box<string> strBox = new Box<string>("Hi");

Console.WriteLine(intBox.Value); // 123
Console.WriteLine(strBox.Value); // Hi
```

**b) Why use generics?**

- **Type safety:** Type mismatches are caught at compile time instead of runtime.
- **Reusability:** One implementation works with many types.
- **Better performance:** Value types are stored without boxing and unboxing.
- **Cleaner code:** One `Box<T>` replaces separate classes such as `IntBox`, `StringBox`, and `DoubleBox`.

## Q2. Generic Class Container<T>

**Write a generic class `Container<T>` with Add and Get methods.**

The class stores its items in a private `List<T>`. `Add` appends an item, and `Get` returns the item at the given index.

```csharp
public class Container<T>
{
    private readonly List<T> _items = new List<T>();

    public int Count => _items.Count;

    public void Add(T item)
    {
        _items.Add(item);
    }

    public T Get(int index)
    {
        if (index < 0 || index >= _items.Count)
            throw new ArgumentOutOfRangeException(nameof(index));

        return _items[index];
    }
}
```

```csharp
// Usage
Container<string> names = new Container<string>();
names.Add("Ali");
names.Add("Sara");

Console.WriteLine(names.Get(1)); // Sara
Console.WriteLine(names.Count);  // 2
```

## Q3. Multiple Type Parameters

**a) What are multiple type parameters?**

A generic type or method can declare more than one type parameter, separated by commas. Each parameter is independent, so the types can be different or the same.

They are commonly used for key-value pairs, caching, and mapping relationships. A well-known example is `Dictionary<TKey, TValue>`.

**b) Write `Pair<TKey, TValue>`.**

```csharp
public class Pair<TKey, TValue>
{
    public TKey Key { get; set; }
    public TValue Value { get; set; }

    public Pair(TKey key, TValue value)
    {
        Key = key;
        Value = value;
    }
}
```

```csharp
// Usage
Pair<int, string> p1 = new Pair<int, string>(1, "One");
Pair<string, bool> p2 = new Pair<string, bool>("IsActive", true);

Console.WriteLine($"{p1.Key} - {p1.Value}"); // 1 - One
Console.WriteLine($"{p2.Key} - {p2.Value}"); // IsActive - True
```

## Q4. Generic Methods

**a) What is a generic method?**

A generic method is a method that declares its own type parameters, placed after the method name. A method can be generic even if its class is not generic.

Each call can use a different type, and the compiler can usually infer the type from the arguments.

**b) Write the `Swap<T>` method.**

The `ref` keyword is required so that the method changes the caller's variables rather than local copies.

```csharp
public static class SwapHelper
{
    public static void Swap<T>(ref T a, ref T b)
    {
        T temp = a;
        a = b;
        b = temp;
    }
}
```

```csharp
// Usage
int x = 10, y = 20;
SwapHelper.Swap(ref x, ref y); // T is inferred as int

Console.WriteLine($"{x}, {y}"); // 20, 10
```

## Q5. Generic Method FindMax<T>

**Write a generic method `FindMax<T>` that finds the maximum value.**

The method needs the constraint `where T : IComparable<T>`. Without it, the compiler does not know that `T` has a `CompareTo` method, and the code does not compile.

```csharp
public static class MathHelper
{
    public static T FindMax<T>(T[] items) where T : IComparable<T>
    {
        if (items == null || items.Length == 0)
            throw new ArgumentException("The array must contain at least one item.", nameof(items));

        T max = items[0];

        for (int i = 1; i < items.Length; i++)
        {
            if (items[i].CompareTo(max) > 0)
                max = items[i];
        }

        return max;
    }
}
```

```csharp
// Usage
Console.WriteLine(MathHelper.FindMax(new[] { 5, 20, 10 }));         // 20
Console.WriteLine(MathHelper.FindMax(new[] { "apple", "banana" })); // banana
```

## Q6. Generic Interfaces

**a) What is a generic interface?**

A generic interface is an interface declared with one or more type parameters that are used in its members. A class that implements it either specifies the actual type, such as `IRepository<Product>`, or is itself generic and passes its own type parameter.

It promotes abstraction and reusability while keeping strong typing across all implementations.

**b) Write `IRepository<T>`.**

```csharp
public interface IRepository<T>
{
    void Add(T item);
    T? Get(int id);
    List<T> GetAll();
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
}

public class ProductRepository : IRepository<Product>
{
    private readonly List<Product> _products = new List<Product>();

    public void Add(Product item) => _products.Add(item);
    public Product? Get(int id) => _products.Find(p => p.Id == id);
    public List<Product> GetAll() => _products;
}
```

```csharp
// Usage
IRepository<Product> repo = new ProductRepository();
repo.Add(new Product { Id = 1, Name = "Laptop" });

Console.WriteLine(repo.Get(1)?.Name); // Laptop
```

## Q7. The struct Constraint

**a) What is the `struct` constraint?**

The `struct` constraint (`where T : struct`) allows only non-nullable value types, such as `int`, `double`, `bool`, `DateTime`, enums, and custom structs.

Reference types such as classes, strings, and arrays are not allowed. Nullable value types such as `int?` are not allowed either.

**b) Write an example.**

```csharp
public class ValueBox<T> where T : struct
{
    public T Value { get; set; }

    public ValueBox(T value)
    {
        Value = value;
    }
}
```

```csharp
// Usage
ValueBox<int> b1 = new ValueBox<int>(10);        // OK
ValueBox<double> b2 = new ValueBox<double>(5.5); // OK

// ValueBox<string> b3 = new ValueBox<string>("Hi"); // Error: string is a reference type
// ValueBox<int?> b4 = new ValueBox<int?>(10);       // Error: int? is a nullable value type
```

## Q8. The class Constraint

**a) What is the `class` constraint?**

The `class` constraint (`where T : class`) allows only reference types, such as classes, strings, arrays, interfaces, and delegates. Value types such as `int`, `bool`, and structs are not allowed.

Because `T` is always a reference type, a `T?` variable can hold `null` and can be compared with `null`.

**b) Write an example.**

```csharp
public class Holder<T> where T : class
{
    public T? Item { get; private set; }

    public void Set(T item) => Item = item;
    public void Clear() => Item = null; // Allowed because T is a reference type
}
```

```csharp
// Usage
Holder<string> holder = new Holder<string>(); // OK
holder.Set("Hello");
Console.WriteLine(holder.Item); // Hello

// Holder<int> h2 = new Holder<int>(); // Error: int is a value type
```

## Q9. The new() Constraint

**a) What is the `new()` constraint?**

The `new()` constraint (`where T : new()`) requires the type to have a public parameterless constructor. It allows creating instances inside the generic code using `new T()`.

Types without a public parameterless constructor, such as `string`, as well as interfaces and abstract classes, are not allowed.

**b) Write an example.**

```csharp
public class Factory<T> where T : new()
{
    public T Create()
    {
        return new T(); // Allowed because of the new() constraint
    }
}

public class Product
{
    public int Id { get; set; }

    public Product()
    {
        Id = 100;
    }
}
```

```csharp
// Usage
Factory<Product> factory = new Factory<Product>();
Product product = factory.Create();
Console.WriteLine(product.Id); // 100

// Factory<string> bad = new Factory<string>(); // Error: no public parameterless constructor
```

## Q10. The Interface Constraint

**a) What is the interface constraint?**

The interface constraint (`where T : IMyInterface`) requires the type argument to implement the specified interface, directly or indirectly. It allows the generic code to call the interface members on `T` safely.

**b) Write an example.**

```csharp
public interface IPrintable
{
    void Print();
}

public class Document : IPrintable
{
    public void Print()
    {
        Console.WriteLine("Document printed");
    }
}

public class Printer<T> where T : IPrintable
{
    public void PrintItem(T item)
    {
        item.Print(); // Allowed because T implements IPrintable
    }
}
```

```csharp
// Usage
Printer<Document> printer = new Printer<Document>();
printer.PrintItem(new Document()); // Document printed

// Printer<string> bad = new Printer<string>(); // Error: string does not implement IPrintable
```

## Q11. The Base Class Constraint

**a) What is the base class constraint?**

The base class constraint (`where T : BaseClass`) requires the type argument to be the specified class or a class derived from it. It allows the generic code to access the accessible members of the base class on `T`.

**b) Write an example.**

```csharp
public class Person
{
    public string Name { get; set; } = "";
}

public class Employee : Person { }

public class PersonService<T> where T : Person
{
    public void Greet(T person)
    {
        Console.WriteLine($"Hello, {person.Name}"); // Name comes from Person
    }
}
```

```csharp
// Usage
PersonService<Employee> service = new PersonService<Employee>();
service.Greet(new Employee { Name = "Ali" }); // Hello, Ali

// PersonService<string> bad = new PersonService<string>(); // Error: string does not inherit from Person
```

## Q12. Multiple Constraints

**a) How do you apply multiple constraints?**

Multiple constraints are written after `where T :` and separated by commas. The type argument must satisfy all of them.

The order matters:
1. The base class, `class`, or `struct` constraint comes first.
2. The interface constraints come next, in any order.
3. The `new()` constraint comes last. It cannot be combined with `struct`, which already guarantees a parameterless constructor.

If there is more than one type parameter, each one has its own `where` clause.

**b) Write an example.**

```csharp
public interface IAuditable
{
    void Audit();
}

public class BaseEntity
{
    public int Id { get; set; }
}

public class Order : BaseEntity, IAuditable
{
    public void Audit()
    {
        Console.WriteLine($"Order {Id} audited");
    }
}

public class EntityFactory<T> where T : BaseEntity, IAuditable, new()
{
    public T Create(int id)
    {
        T entity = new T(); // Allowed by new()
        entity.Id = id;     // Allowed by BaseEntity
        entity.Audit();     // Allowed by IAuditable
        return entity;
    }
}
```

```csharp
// Usage
EntityFactory<Order> orders = new EntityFactory<Order>();
Order order = orders.Create(5); // Order 5 audited
```

## Q13. The default Keyword

**What does the `default` keyword do in generics?**

The `default` keyword returns the default value of a type. It is useful in generics because the actual type of `T` is unknown when the code is written, so we cannot simply return `null` or `0`.

- **Reference types:** `null`
- **Numeric types:** `0`
- **bool:** `false`
- **Structs:** A value with all fields set to their default values
- **Nullable value types:** `null`

It can be written as `default(T)`, or as `default` when the compiler can infer the type.

For example:

```csharp
public static class DefaultHelper
{
    public static T? GetDefault<T>()
    {
        return default(T);
    }
}
```

```csharp
// Usage
Console.WriteLine(DefaultHelper.GetDefault<int>());            // 0
Console.WriteLine(DefaultHelper.GetDefault<bool>());           // False
Console.WriteLine(DefaultHelper.GetDefault<string>() == null); // True
```

## Q14. Generic Class SafeList<T>

**Write a `SafeList<T>` that returns default when the index is invalid.**

Instead of throwing an exception, `Get` checks the index and returns `default` if it is out of range.

```csharp
public class SafeList<T>
{
    private readonly List<T> _items = new List<T>();

    public int Count => _items.Count;

    public void Add(T item)
    {
        _items.Add(item);
    }

    public T? Get(int index)
    {
        if (index < 0 || index >= _items.Count)
            return default;

        return _items[index];
    }
}
```

```csharp
// Usage
SafeList<int> numbers = new SafeList<int>();
numbers.Add(10);

Console.WriteLine(numbers.Get(0));  // 10
Console.WriteLine(numbers.Get(5));  // 0
Console.WriteLine(numbers.Get(-1)); // 0
```

## Q15. Covariance

**a) What is covariance?**

Covariance allows a generic type of a derived class to be used where a generic type of its base class is expected. If `Dog` inherits from `Animal`, then `IProducer<Dog>` can be assigned to `IProducer<Animal>`.

This is safe because a producer of dogs always returns animals.

**b) Explain the `out` keyword.**

The `out` keyword marks a type parameter as covariant, which means that it is used only as output.

- `T` can be used as a method return type or a property getter type.
- `T` cannot be used as a method parameter type.

It can be applied only to interfaces and delegates, and the variance works only with reference types. A built-in example is `IEnumerable<out T>`.

For example:

```csharp
public interface IProducer<out T>
{
    T Get(); // T is used as output only
}

public class Animal
{
    public string Name { get; set; } = "";
}

public class Dog : Animal { }

public class DogProducer : IProducer<Dog>
{
    public Dog Get() => new Dog { Name = "Buddy" };
}
```

```csharp
// Usage
IProducer<Dog> dogProducer = new DogProducer();
IProducer<Animal> animalProducer = dogProducer; // Allowed because of out

Console.WriteLine(animalProducer.Get().Name); // Buddy
```

## Q16. Contravariance

**a) What is contravariance?**

Contravariance allows a generic type of a base class to be used where a generic type of its derived class is expected. If `Dog` inherits from `Animal`, then `IProcessor<Animal>` can be assigned to `IProcessor<Dog>`.

This is safe because a processor that can handle any animal can also handle a dog.

**b) Explain the `in` keyword.**

The `in` keyword marks a type parameter as contravariant, which means that it is used only as input.

- `T` can be used as a method parameter type.
- `T` cannot be used as a method return type or a property getter type.

Like `out`, it can be applied only to interfaces and delegates, and the variance works only with reference types. Built-in examples are `IComparer<in T>` and `Action<in T>`.

For example:

```csharp
public interface IProcessor<in T>
{
    void Process(T item); // T is used as input only
}

public class Animal
{
    public string Name { get; set; } = "";
}

public class Dog : Animal { }

public class AnimalProcessor : IProcessor<Animal>
{
    public void Process(Animal item)
    {
        Console.WriteLine($"Processing animal: {item.Name}");
    }
}
```

```csharp
// Usage
IProcessor<Animal> animalProcessor = new AnimalProcessor();
IProcessor<Dog> dogProcessor = animalProcessor; // Allowed because of in

dogProcessor.Process(new Dog { Name = "Buddy" }); // Processing animal: Buddy
```

## Q17. Covariance vs Contravariance

**What is the difference between covariance and contravariance?**

The difference is the direction of the allowed conversion and how the type parameter is used:

| | Covariance | Contravariance |
|---|---|---|
| **Keyword** | `out` | `in` |
| **T is used as** | Output (return type) | Input (method parameter) |
| **Allowed conversion** | Derived to base | Base to derived |
| **Example** | `IProducer<Dog>` to `IProducer<Animal>` | `IProcessor<Animal>` to `IProcessor<Dog>` |
| **Role** | Produces values | Consumes values |
| **Built-in example** | `IEnumerable<out T>` | `IComparer<in T>` |

If neither keyword is used, the type parameter is invariant. For example, `List<Dog>` cannot be assigned to `List<Animal>`.

## Q18. Static Members in Generic Types

**How do static members work in generic types?**

In a non-generic class, a static member is shared by all objects of the class. In a generic class, each closed constructed type has its own separate copy of the static members.

This means that `Counter<int>` and `Counter<string>` do not share the same static field, while all objects of `Counter<int>` do. A static constructor also runs once for each closed type.

For example:

```csharp
public class Counter<T>
{
    public static int Count = 0;

    public void Increment()
    {
        Count++;
    }
}
```

```csharp
// Usage
Counter<int> c1 = new Counter<int>();
Counter<int> c2 = new Counter<int>();
Counter<string> c3 = new Counter<string>();

c1.Increment();
c2.Increment();
c3.Increment();

Console.WriteLine(Counter<int>.Count);    // 2
Console.WriteLine(Counter<string>.Count); // 1
```

## Q19. Generic Inheritance

**How can you inherit from a generic class?**

There are three common ways:

- **Keep the type parameter open:** The derived class is also generic and passes its type parameter to the base class.
- **Close the type parameter:** The derived class is not generic and specifies the actual type for the base class.
- **Add new type parameters:** The derived class passes the base type parameter and declares additional ones.

If the base class has constraints on its type parameter, a derived class that keeps the parameter open must repeat them.

For example:

```csharp
public class Entity<T>
{
    public T? Id { get; set; }
}

// 1. Keep the type parameter open
public class AuditableEntity<T> : Entity<T>
{
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}

// 2. Close the type parameter
public class User : AuditableEntity<int>
{
    public string Name { get; set; } = "";
}

// 3. Add a new type parameter
public class DetailedEntity<T, TDetails> : Entity<T>
{
    public TDetails? Details { get; set; }
}
```

```csharp
// Usage
User user = new User { Id = 1, Name = "Ali" };
Console.WriteLine($"{user.Id} - {user.Name}"); // 1 - Ali

DetailedEntity<int, string> entity = new DetailedEntity<int, string> { Id = 2, Details = "Extra data" };
Console.WriteLine($"{entity.Id} - {entity.Details}"); // 2 - Extra data
```

## Q20. Complete Exercise – Cache<TKey, TValue>

**Create a generic `Cache<TKey, TValue>` with Add, Get, Remove, Contains, and expiration support.**

The cache stores each value in a dictionary together with its expiration time.

- **Add:** Stores a value with an optional duration. If the key already exists, its value is replaced. If no duration is given, the item never expires.
- **Get:** Returns the value, or `default` if the key does not exist or has expired.
- **Remove:** Deletes the item and returns `true` if the key was found.
- **Contains:** Returns `true` only if the key exists and has not expired.

Expired items are removed when they are accessed through `Get` or `Contains`. The `notnull` constraint is used because dictionary keys cannot be `null`.

```csharp
public class Cache<TKey, TValue> where TKey : notnull
{
    private class CacheItem
    {
        public TValue Value { get; }
        public DateTime? ExpiresAt { get; }

        public bool IsExpired => ExpiresAt.HasValue && DateTime.UtcNow >= ExpiresAt.Value;

        public CacheItem(TValue value, DateTime? expiresAt)
        {
            Value = value;
            ExpiresAt = expiresAt;
        }
    }

    private readonly Dictionary<TKey, CacheItem> _items = new Dictionary<TKey, CacheItem>();

    public void Add(TKey key, TValue value, TimeSpan? duration = null)
    {
        DateTime? expiresAt = null;

        if (duration.HasValue)
            expiresAt = DateTime.UtcNow.Add(duration.Value);

        _items[key] = new CacheItem(value, expiresAt);
    }

    public TValue? Get(TKey key)
    {
        if (!Contains(key))
            return default;

        return _items[key].Value;
    }

    public bool Remove(TKey key)
    {
        return _items.Remove(key);
    }

    public bool Contains(TKey key)
    {
        if (!_items.TryGetValue(key, out CacheItem? item))
            return false;

        if (item.IsExpired)
        {
            _items.Remove(key);
            return false;
        }

        return true;
    }
}
```

```csharp
// Usage
Cache<string, string> cache = new Cache<string, string>();
cache.Add("user", "Ali");                                  // Never expires
cache.Add("token", "abc123", TimeSpan.FromSeconds(1));     // Expires after 1 second

Console.WriteLine(cache.Get("user"));       // Ali
Console.WriteLine(cache.Contains("token")); // True

Thread.Sleep(1500);

Console.WriteLine(cache.Contains("token")); // False
Console.WriteLine(cache.Get("token") == null); // True

Console.WriteLine(cache.Remove("user"));    // True
Console.WriteLine(cache.Contains("user"));  // False
```
