# Conversion Methods

`NonEmptyList<T>` provides methods to convert to various .NET collection types.

## ToArray

Convert to a standard array:

```csharp
NonEmptyList<int> list = new(1, 2, 3);
int[] array = list.ToArrayNonEmpty();
// Result: [1, 2, 3]
```

## ToHashSet

Convert to a HashSet (removes duplicates):

```csharp
NonEmptyList<int> list = new(1, 2, 2, 3, 3);
HashSet<int> set = list.ToHashSet();
// Result: {1, 2, 3}
```

## ToDictionary

Convert to a Dictionary using a key selector:

```csharp
NonEmptyList<string> words = new("apple", "banana", "cherry");
Dictionary<char, string> dict = words.ToDictionary(w => w[0]);
// Result: {'a': "apple", 'b': "banana", 'c': "cherry"}
```

With both key and value selectors:

```csharp
NonEmptyList<string> words = new("apple", "banana");
Dictionary<char, int> dict = words.ToDictionary(
    w => w[0],           // Key selector
    w => w.Length        // Value selector
);
// Result: {'a': 5, 'b': 6}
```

## ToQueue

Convert to a Queue (FIFO):

```csharp
NonEmptyList<int> list = new(1, 2, 3);
Queue<int> queue = list.ToQueue();

int first = queue.Dequeue(); // 1
int second = queue.Dequeue(); // 2
```

## ToStack

Convert to a Stack (LIFO):

```csharp
NonEmptyList<int> list = new(1, 2, 3);
Stack<int> stack = list.ToStack();

int top = stack.Pop(); // 3
int next = stack.Pop(); // 2
```

## ToLinkedList

Convert to a LinkedList:

```csharp
NonEmptyList<int> list = new(1, 2, 3);
LinkedList<int> linked = list.ToLinkedList();
```

## AsReadOnly

Get a read-only view:

```csharp
NonEmptyList<int> list = new(1, 2, 3);
IReadOnlyList<int> readOnly = list.AsReadOnly();
```

## ToImmutable

Convert to an immutable variant:

```csharp
NonEmptyList<int> mutable = new(1, 2, 3);
ImmutableNonEmptyList<int> immutable = mutable.ToImmutable();
```

## Next Steps

- Learn about [[Utility Methods]] for additional operations
- Explore [[ImmutableNonEmptyList]] for the immutable variant
