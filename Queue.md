# Queue
This wraps an [SList](SList) in such a way that a unidirectional circular queue can be implemented.  Since it normally is based on the SList structure, the node inheritance requirement will still apply but the wrapper can also use a standard [List](List) to avert that problem.

See also the [dequeue](dequeue) structure for a bidirectional version.