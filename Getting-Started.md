# Getting Started

## Installation

Install the [Masterly.NonEmptyList NuGet Package](https://www.nuget.org/packages/Masterly.NonEmptyList).

### Package Manager Console

```
Install-Package Masterly.NonEmptyList
```

### .NET Core CLI

```
dotnet add package Masterly.NonEmptyList
```

## Quick Start

```csharp
using Masterly.NonEmptyList;

// Create a NonEmptyList with a single element
NonEmptyList<int> list = new(1);
Console.WriteLine(list.Head); // Output: 1

// Create a NonEmptyList with multiple elements
NonEmptyList<int> numbers = new(1, 2, 3, 4, 5);
Console.WriteLine(numbers.Head);  // Output: 1
Console.WriteLine(numbers.Last);  // Output: 5
Console.WriteLine(numbers.Tail);  // Output: NonEmptyList: [2, 3, 4, 5]
```

## Why NonEmptyList?

Traditional collections like `List<T>` can be empty, which often leads to:
- Null reference exceptions when accessing `First()` or `Last()`
- Defensive coding with `.Any()` checks everywhere
- Business logic bugs when empty collections slip through

`NonEmptyList<T>` solves this by **guaranteeing at least one element** at compile time:

```csharp
// This compiles but is a runtime error with List<T>
List<int> empty = new();
int first = empty.First(); // Throws InvalidOperationException!

// NonEmptyList requires at least one element at construction
NonEmptyList<int> guaranteed = new(1); // Compiler enforces this
int first = guaranteed.Head; // Always safe!
```

## Next Steps

- Learn about [[Core Concepts]] like `Head`, `Tail`, and `Init`
- Explore [[Creating NonEmptyList]] for different ways to create lists
- Discover [[Functional Operations]] like `Map`, `Reduce`, and `Fold`
