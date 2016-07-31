## Methods for data retrieval

### count(?string $condition): int
Will return the amount of rows found.

### exists(?string $condition): bool
Returns a bool if a row with the given condition exists.

### findObject(?string $condition): SomeInterface
Returns a row as an harm object. Throws an Exception if no row was found.

### getObjectsBy(?string $condition, ?string $order, ?string addendum): Vector<SomeInterface>
Returns a vector with the selected rows as harm objects.

### getById(?int $id): ?SomeInterface
Searches a row by the primary key and returns it as an harm object.