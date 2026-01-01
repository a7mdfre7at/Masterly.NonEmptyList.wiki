# JSON Serialization

`NonEmptyList<T>` and `ImmutableNonEmptyList<T>` have built-in support for System.Text.Json.

## Basic Serialization

### NonEmptyList

```csharp
using System.Text.Json;

NonEmptyList<int> list = new(1, 2, 3);

// Serialize
string json = JsonSerializer.Serialize(list);
// Output: [1,2,3]

// Deserialize
NonEmptyList<int> deserialized = JsonSerializer.Deserialize<NonEmptyList<int>>(json);
// Result: [1, 2, 3]
```

### ImmutableNonEmptyList

```csharp
ImmutableNonEmptyList<int> immutable = new(1, 2, 3);

string json = JsonSerializer.Serialize(immutable);
// Output: [1,2,3]

ImmutableNonEmptyList<int> deserialized =
    JsonSerializer.Deserialize<ImmutableNonEmptyList<int>>(json);
```

## Complex Types

Works with complex objects:

```csharp
public record Person(string Name, int Age);

NonEmptyList<Person> people = new(
    new Person("Alice", 30),
    new Person("Bob", 25)
);

string json = JsonSerializer.Serialize(people);
// Output: [{"Name":"Alice","Age":30},{"Name":"Bob","Age":25}]

NonEmptyList<Person> deserialized =
    JsonSerializer.Deserialize<NonEmptyList<Person>>(json);
```

## Custom Options

Use JsonSerializerOptions for customization:

```csharp
var options = new JsonSerializerOptions
{
    WriteIndented = true,
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase
};

NonEmptyList<int> list = new(1, 2, 3);
string json = JsonSerializer.Serialize(list, options);
// Output:
// [
//   1,
//   2,
//   3
// ]
```

## Error Handling

Deserializing an empty array throws `InvalidOperationException`:

```csharp
string emptyJson = "[]";

try
{
    var list = JsonSerializer.Deserialize<NonEmptyList<int>>(emptyJson);
}
catch (InvalidOperationException ex)
{
    // "Cannot create NonEmptyList from empty collection"
}
```

## Nested Collections

Works with nested NonEmptyLists:

```csharp
NonEmptyList<NonEmptyList<int>> matrix = new(
    new NonEmptyList<int>(1, 2),
    new NonEmptyList<int>(3, 4)
);

string json = JsonSerializer.Serialize(matrix);
// Output: [[1,2],[3,4]]
```

## Integration with Web APIs

### ASP.NET Core

```csharp
[HttpPost]
public IActionResult CreateOrder([FromBody] NonEmptyList<OrderItem> items)
{
    // items is guaranteed to have at least one element
    return Ok(ProcessOrder(items));
}
```

### HTTP Client

```csharp
var items = await httpClient.GetFromJsonAsync<NonEmptyList<Product>>("/api/products");
// items is guaranteed non-empty if deserialization succeeds
```

## Entity Framework Core

For EF Core integration, see [[EF Core Integration]] which covers:
- Value converters for storing as JSON
- Relationship configuration
- Query extensions

## Next Steps

- Learn about [[EF Core Integration]] for database storage
- Explore [[Equality and Comparison]] for comparing lists
