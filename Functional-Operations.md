# Functional Operations

`NonEmptyList<T>` provides a rich set of functional programming operations.

## Map

Transform each element while preserving the non-empty guarantee:

```csharp
NonEmptyList<int> numbers = new(1, 2, 3);
NonEmptyList<string> strings = numbers.Map(x => x.ToString());
// Result: ["1", "2", "3"]

// With index
NonEmptyList<string> indexed = numbers.MapWithIndex((x, i) => $"{i}:{x}");
// Result: ["0:1", "1:2", "2:3"]
```

## FlatMap

Project each element to a NonEmptyList and flatten:

```csharp
NonEmptyList<int> numbers = new(1, 2, 3);
NonEmptyList<int> result = numbers.FlatMap(x => new NonEmptyList<int>(x, x * 10));
// Result: [1, 10, 2, 20, 3, 30]
```

## Reduce

Aggregate all elements using a function. Since the list is never empty, no seed value is needed:

```csharp
NonEmptyList<int> numbers = new(1, 2, 3, 4);

// Sum all elements
int sum = numbers.Reduce((a, b) => a + b);
// Result: 10

// Find maximum
int max = numbers.Reduce((a, b) => a > b ? a : b);
// Result: 4
```

### ReduceRight

Reduce from right to left:

```csharp
NonEmptyList<string> letters = new("a", "b", "c");
string result = letters.ReduceRight((a, b) => $"({a}+{b})");
// Result: "(a+(b+c))"
```

## Fold

Like Reduce, but with a seed value and potentially different result type:

```csharp
NonEmptyList<int> numbers = new(1, 2, 3, 4);

// Sum with initial value
int foldSum = numbers.Fold(10, (acc, x) => acc + x);
// Result: 20

// Build a string
string joined = numbers.Fold("Numbers:", (acc, x) => $"{acc} {x}");
// Result: "Numbers: 1 2 3 4"
```

### FoldRight

Fold from right to left:

```csharp
NonEmptyList<int> numbers = new(1, 2, 3, 4);
string result = numbers.FoldRight("", (x, acc) => acc + x.ToString());
// Result: "4321"
```

## Zip

Combine two lists element by element:

```csharp
NonEmptyList<int> numbers = new(1, 2, 3);
NonEmptyList<string> letters = new("a", "b", "c");

// Zip into tuples
NonEmptyList<(int, string)> zipped = numbers.Zip(letters);
// Result: [(1, "a"), (2, "b"), (3, "c")]

// ZipWith - custom selector
NonEmptyList<string> combined = numbers.ZipWith(letters, (n, l) => $"{n}{l}");
// Result: ["1a", "2b", "3c"]
```

### ZipWithIndex

Pair each element with its index:

```csharp
NonEmptyList<string> words = new("apple", "banana", "cherry");
NonEmptyList<(string Item, int Index)> withIndex = words.ZipWithIndex();
// Result: [("apple", 0), ("banana", 1), ("cherry", 2)]
```

## Partition

Split into two groups based on a predicate:

```csharp
NonEmptyList<int> numbers = new(1, 2, 3, 4, 5, 6);
(List<int> even, List<int> odd) = numbers.Partition(x => x % 2 == 0);
// even: [2, 4, 6]
// odd: [1, 3, 5]
```

## GroupByNonEmpty

Group elements with `NonEmptyList` values (guaranteed non-empty groups):

```csharp
NonEmptyList<string> words = new("apple", "banana", "apricot", "blueberry");
Dictionary<char, NonEmptyList<string>> groups = words.GroupByNonEmpty(w => w[0]);
// 'a' -> ["apple", "apricot"]
// 'b' -> ["banana", "blueberry"]
```

## Next Steps

- Learn about [[Pattern Matching]] for declarative control flow
- Explore [[Async Operations]] for asynchronous versions of these methods
