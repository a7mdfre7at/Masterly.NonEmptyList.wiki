# Pattern Matching

`NonEmptyList<T>` supports pattern matching for elegant control flow.

## Match Method

The `Match` method provides a functional way to handle single-element vs multi-element lists:

```csharp
NonEmptyList<int> list = new(1, 2, 3);

string result = list.Match(
    single: x => $"Single element: {x}",
    multiple: (head, tail) => $"Head: {head}, Tail count: {tail.Count}"
);
// Result: "Head: 1, Tail count: 2"
```

### Single Element Case

```csharp
NonEmptyList<int> single = new(42);

string result = single.Match(
    single: x => $"Only one: {x}",
    multiple: (head, tail) => $"Many elements"
);
// Result: "Only one: 42"
```

### Practical Example

```csharp
NonEmptyList<string> errors = GetValidationErrors();

string message = errors.Match(
    single: error => $"Error: {error}",
    multiple: (first, rest) => $"Multiple errors: {first} and {rest.Count} more"
);
```

## Deconstruction

`NonEmptyList<T>` supports C# deconstruction syntax.

### Two-Element Deconstruction

Split into head and tail:

```csharp
NonEmptyList<int> list = new(1, 2, 3, 4, 5);

(int head, NonEmptyList<int>? tail) = list;
// head: 1
// tail: [2, 3, 4, 5]
```

### Three-Element Deconstruction

Split into first, second, and rest:

```csharp
NonEmptyList<int> list = new(1, 2, 3, 4, 5);

(int first, int second, IEnumerable<int> rest) = list;
// first: 1
// second: 2
// rest: [3, 4, 5]
```

### Usage in Pattern Matching

```csharp
void ProcessList(NonEmptyList<int> list)
{
    var (head, tail) = list;

    Console.WriteLine($"Processing {head}");

    if (tail != null)
    {
        ProcessList(tail); // Recursive processing
    }
}
```

## Next Steps

- Explore [[Collection Operations]] for list manipulation
- Learn about [[Functional Operations]] for transformations
