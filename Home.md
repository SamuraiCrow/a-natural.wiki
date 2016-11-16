# Welcome to the **A Natural** wiki!
[Dependencies](Build-Dependencies) are minimal for this framework.  Also see our [roadmap](Roadmap).

## Primitive Types

### Integers
BOOL, BYTE, UBYTE, WORD, UWORD, LONG, ULONG, LLONG and ULLONG

### Typeless Pointer
[IPTR](IPTR) should be used in all new code.  [APTR](APTR) and [BPTR](BPTR) are considered deprecated.

### Primitive Structure
Array, Struct, Tuple and Enumeration

### Code
Function and Operator

***

## Derived Types

### Containers
Class, Map ([Ordered](Ordered-Map), [Unordered](Unordered-Map) and [Perfect](Perfect-Map)\*), Vector, [List](List), [SList](SList)\*, [IList](IList)\*, Sets\* ([bit](Bit-Set) and [hash](Hash-Set) ) and Graph\*

### Wrappers and Abstractions
[Dequeue](Dequeue), [Comparison](Comparison-interface-class)\*, Iterator, Box\*, [Queue](Queue)\*, Heap\* and Tree\*

### Code
Method and Lambda\*

## Algorithms
Search and Sort

\* Units marked with an asterisk are not standard C++ data structures