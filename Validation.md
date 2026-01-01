# Validation

`NonEmptyList<T>` provides methods to validate all elements against a predicate.

## Validate

Validates all elements and throws if any fail:

```csharp
NonEmptyList<int> numbers = new(1, 2, 3, 4, 5);

// All pass - returns the list
NonEmptyList<int> validated = numbers.Validate(
    x => x > 0,
    "All numbers must be positive"
);

// Some fail - throws ArgumentException
NonEmptyList<int> invalid = new(-1, 2, 3);
invalid.Validate(x => x > 0, "All numbers must be positive");
// Throws: ArgumentException with message "All numbers must be positive"
```

## TryValidate

Safely validates without throwing, returns the first failing element:

```csharp
NonEmptyList<int> numbers = new(1, 2, 5, 3, 4);

if (!numbers.TryValidate(x => x < 5, out int? failingElement))
{
    Console.WriteLine($"Validation failed for: {failingElement}");
    // Output: "Validation failed for: 5"
}
else
{
    Console.WriteLine("All elements are valid");
}
```

## Practical Examples

### Input Validation

```csharp
public void ProcessUserIds(NonEmptyList<int> userIds)
{
    // Ensure all IDs are positive
    userIds.Validate(id => id > 0, "User IDs must be positive");

    // Process validated IDs...
}
```

### Business Rules

```csharp
NonEmptyList<Order> orders = GetOrders();

// Check all orders have valid amounts
if (!orders.TryValidate(o => o.Amount > 0, out Order? invalidOrder))
{
    throw new BusinessException($"Order {invalidOrder?.Id} has invalid amount");
}
```

### Chained Validation

```csharp
NonEmptyList<string> emails = GetEmails();

emails
    .Validate(e => !string.IsNullOrWhiteSpace(e), "Email cannot be empty")
    .Validate(e => e.Contains("@"), "Email must contain @")
    .Validate(e => e.Length <= 255, "Email too long");
```

## Next Steps

- Learn about [[Error Handling]] behavior
- Explore [[Thread Safety]] considerations
