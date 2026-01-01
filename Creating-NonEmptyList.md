# Creating NonEmptyList

## Constructor

The primary way to create a `NonEmptyList<T>` is through its constructor, which requires at least one element:

```csharp
// Single element
NonEmptyList<int> single = new(1);

// Multiple elements
NonEmptyList<int> multiple = new(1, 2, 3, 4, 5);

// With params array
NonEmptyList<string> words = new("hello", "world");
```

## From Enumerable

Convert an existing enumerable to a `NonEmptyList<T>`:

```csharp
int[] array = { 1, 2, 3 };
NonEmptyList<int> list = NonEmptyList<int>.From(array);

// Throws ArgumentException if empty
NonEmptyList<int>.From(Array.Empty<int>()); // Throws!
```

## TryFrom (Safe Creation)

Safely attempt to create from an enumerable:

```csharp
IEnumerable<int> source = GetNumbers(); // May be empty

if (NonEmptyList<int>.TryFrom(source, out NonEmptyList<int>? result))
{
    Console.WriteLine($"Created list with {result.Count} elements");
}
else
{
    Console.WriteLine("Source was empty");
}
```

## Singleton

Create a list with exactly one element:

```csharp
NonEmptyList<int> single = NonEmptyList<int>.Singleton(42);
// Equivalent to: new NonEmptyList<int>(42)
```

## Repeat

Create a list by repeating an element:

```csharp
NonEmptyList<int> sevens = NonEmptyList<int>.Repeat(7, 5);
// Result: [7, 7, 7, 7, 7]

NonEmptyList<string> hello = NonEmptyList<string>.Repeat("hello", 3);
// Result: ["hello", "hello", "hello"]
```

## From ImmutableNonEmptyList

Convert from the immutable variant:

```csharp
ImmutableNonEmptyList<int> immutable = new(1, 2, 3);
NonEmptyList<int> mutable = immutable.ToMutable();
```

## Next Steps

- Learn about [[Functional Operations]] to transform your lists
- Explore [[Collection Operations]] for combining and manipulating lists
