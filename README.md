# JavaScript Sorted Array

A JavaScript array extension that keeps numeric values ordered and provides fast position lookup for sorted data.

Create an ascending or descending sorted array, insert values in order, find exact values or insertion positions, and locate index ranges without sorting the entire collection after each insertion.

## Features

- Supports ascending and descending order.
- Inserts numeric values in their correct sorted position.
- Finds exact values and calculated insertion positions.
- Provides minimum, maximum, first, and last accessors.
- Includes range lookup with `findAll()`.
- Supports membership checks, removal, and clearing.

## API overview

- `new SortedArray("ASC")` — create an ascending array (the default).
- `new SortedArray("DESC")` — create a descending array.
- `add(value)` — insert a numeric value in sorted order.
- `find(value)` — return the matching index or the calculated position for the value.
- `findIndex(value, align)` — locate an insertion/search position.
- `findAll(start, end)` — return the index range for a value interval.
- `has(value)`, `remove(value)`, and `clear()` — manage values.

## Use cases

Useful when application data needs to remain numerically ordered while values are added over time, and when callers frequently need to locate values or insertion points.

## Notes

The current implementation coerces inserted values to numbers. Review its boundary and empty-array behavior before relying on it for critical workloads.
