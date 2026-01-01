# Thread Safety

Understanding the thread safety characteristics of `NonEmptyList<T>` is crucial for multi-threaded applications.

## NonEmptyList<T>

`NonEmptyList<T>` is **NOT thread-safe**, similar to `List<T>`.

### What This Means

- Multiple threads can safely **read** simultaneously
- **Writing** (Add, Remove, etc.) while another thread is reading or writing is **unsafe**
- No internal synchronization is provided

### Example of Unsafe Usage

```csharp
// UNSAFE - Do not do this!
NonEmptyList<int> shared = new(1, 2, 3);

// Thread 1
Task.Run(() => shared.Add(4));

// Thread 2
Task.Run(() => shared.Remove(1));

// Result: Race condition, potential corruption
```

### Safe Usage Patterns

**Option 1: External Locking**

```csharp
NonEmptyList<int> list = new(1, 2, 3);
object lockObj = new();

// Thread-safe add
lock (lockObj)
{
    list.Add(4);
}

// Thread-safe read
lock (lockObj)
{
    int head = list.Head;
}
```

**Option 2: Use ImmutableNonEmptyList**

For concurrent scenarios, prefer `ImmutableNonEmptyList<T>`:

```csharp
ImmutableNonEmptyList<int> list = new(1, 2, 3);

// Safe to share between threads
// Each modification creates a new instance
ImmutableNonEmptyList<int> newList = list.Append(4);
```

## ImmutableNonEmptyList<T>

`ImmutableNonEmptyList<T>` is **thread-safe** for all operations.

### Why It's Safe

- The list is immutable - its state never changes after creation
- All "modification" methods return new instances
- Safe to share references between threads

### Example

```csharp
ImmutableNonEmptyList<int> shared = new(1, 2, 3);

// Thread 1 - Creates new list, doesn't modify shared
var list1 = shared.Append(4);

// Thread 2 - Also creates new list
var list2 = shared.Append(5);

// shared is still [1, 2, 3]
// list1 is [1, 2, 3, 4]
// list2 is [1, 2, 3, 5]
```

## Async Operations

Async extension methods are safe for **concurrent reads** but not concurrent modifications:

```csharp
NonEmptyList<int> list = new(1, 2, 3);

// Safe - concurrent reads
var results = await list.MapParallelAsync(async x =>
{
    await Task.Delay(100);
    return x * 2;
});

// UNSAFE - modifying while async operation runs
var task = list.MapAsync(async x => { await Task.Delay(100); return x; });
list.Add(4); // Don't do this!
await task;
```

## Recommendations

| Scenario | Recommendation |
|----------|----------------|
| Single-threaded | Use `NonEmptyList<T>` |
| Read-heavy, rare writes | Use `NonEmptyList<T>` with locking |
| Frequent concurrent access | Use `ImmutableNonEmptyList<T>` |
| Async processing | Don't modify during async operations |

## Next Steps

- Learn about [[ImmutableNonEmptyList]] for thread-safe scenarios
- Explore [[Async Operations]] for asynchronous processing
