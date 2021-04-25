# Repository Design (outdated)

Most common repository should have 3 methods `Add`, `Update` and `Remove`.

## Add

Creates and persists new Domain instance. Might generate Domain Event.
Accepts all parameters required to create specific object.

**Note:** Consider using [Introduce Parameter Object](https://refactoring.com/catalog/introduceParameterObject.html) refactoring when number of parameters grows big.

Returns fully instantiated and valid Domain entity instance.

## Update

Performs update within boundaries of given aggregate root.
Accepts modified Domain object instance.

Throws `ConcurrencyException` if entity with provided `Id` is not found.

Throws `ConcurrencyException` if EF reports optimistic concurrency exception.

Re-throws any other EF exception.

## Delete

Performs remove.
Accepts entity id.

Throws `ConcurrencyException` if entity with provided `Id` is not found.

Re-throws any other EF exception.