# Equality and Comparison

`NonEmptyList<T>` implements `IEquatable<NonEmptyList<T>>` and provides equality operators.

## Equals Method

Compare two lists for equality:

```csharp
NonEmptyList<int> list1 = new(1, 2, 3);
NonEmptyList<int> list2 = new(1, 2, 3);
NonEmptyList<int> list3 = new(1, 2, 4);

bool equal = list1.Equals(list2);     // true
bool notEqual = list1.Equals(list3);  // false
```

## Equality Operators

Use `==` and `!=` operators:

```csharp
NonEmptyList<int> list1 = new(1, 2, 3);
NonEmptyList<int> list2 = new(1, 2, 3);
NonEmptyList<int> list3 = new(1, 2, 4);

bool op1 = list1 == list2;  // true
bool op2 = list1 != list3;  // true
```

## Custom Comparers

Use `SequenceEqual` with a custom comparer:

```csharp
NonEmptyList<string> list1 = new("A", "B", "C");
NonEmptyList<string> list2 = new("a", "b", "c");

// Default comparison (case-sensitive)
bool defaultEqual = list1 == list2;  // false

// Case-insensitive comparison
bool caseInsensitive = list1.SequenceEqual(list2, StringComparer.OrdinalIgnoreCase);
// true
```

## GetHashCode

`GetHashCode` is implemented for use in dictionaries and hash sets:

```csharp
NonEmptyList<int> list1 = new(1, 2, 3);
NonEmptyList<int> list2 = new(1, 2, 3);

// Equal lists have the same hash code
int hash1 = list1.GetHashCode();
int hash2 = list2.GetHashCode();
bool sameHash = hash1 == hash2;  // true

// Can be used as dictionary keys
var dict = new Dictionary<NonEmptyList<int>, string>();
dict[list1] = "first";
string value = dict[list2];  // "first"
```

## Equality Rules

Two `NonEmptyList<T>` instances are equal if:
1. They have the same number of elements
2. All elements at corresponding positions are equal (using `EqualityComparer<T>.Default`)

```csharp
new NonEmptyList<int>(1, 2, 3) == new NonEmptyList<int>(1, 2, 3)  // true
new NonEmptyList<int>(1, 2, 3) == new NonEmptyList<int>(1, 2)     // false (different count)
new NonEmptyList<int>(1, 2, 3) == new NonEmptyList<int>(1, 3, 2)  // false (different order)
```

## ImmutableNonEmptyList Equality

Works the same for `ImmutableNonEmptyList<T>`:

```csharp
ImmutableNonEmptyList<int> list1 = new(1, 2, 3);
ImmutableNonEmptyList<int> list2 = new(1, 2, 3);

bool equal = list1 == list2;  // true
```

## Use in Collections

### HashSet

```csharp
var set = new HashSet<NonEmptyList<int>>();
set.Add(new NonEmptyList<int>(1, 2, 3));
set.Add(new NonEmptyList<int>(1, 2, 3));  // Not added (duplicate)
set.Add(new NonEmptyList<int>(4, 5, 6));

Console.WriteLine(set.Count);  // 2
```

### Dictionary

```csharp
var dict = new Dictionary<NonEmptyList<string>, int>();
dict[new NonEmptyList<string>("a", "b")] = 1;
dict[new NonEmptyList<string>("c", "d")] = 2;

int value = dict[new NonEmptyList<string>("a", "b")];  // 1
```

## Next Steps

- Learn about [[Error Handling]] behavior
- Explore [[Thread Safety]] considerations
