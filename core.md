_This page contains references to content that is not currently implemented. As such, any and all content may be subject to change without warning._

### Overview

**core** is a Source standard package. It is unique in being the package that is loaded on startup; any Source programs have access to it without an import statement. It contains general functions that are used often in Source; things like lists, strings, etc.

### Data Types

* [?]( core.%3F): The base data type for all Source objects. It's the 'Object' or '*void' of Source.
* [int]( core.int): The integer data type.
 * [int8]( core.int8), [int16]( core.int16), [int32]( core.int32), [int64]( core.int64): Specific sizes of integers.
* [real]( core.real): The floating-point data type.
 * [real32]( core.real32), [real64]( core.real64): Specific sizes of reals.
* [bool]( core.bool): The boolean data type.
* [string]( core.string): The string data type.
* [char]( core.char): The character data type.
* [array[T]]( core.array): A static-length, length-delineated array type.
* [list[T]]( core.list): A variable-length array type.
* [map[V]]( core.map): A variable-length map type.

### Functions

* [print]( core.print): Prints an (optionally) newline-terminated string to standard output.
* [input]( core.input): Reads a string from standard input.
* [error]( core.error): Generates an error.
* [ifte]( core.ifte): An equivalent to the if-then-else ternary operator.
* [typeof]( core.typeof): Generates the data type of object compile-time.
* [sizeof]( core.sizeof): Gives the size of a data type in bytes compile-time.
* [range]( core.range): Generates a list of values between two numbers.

### Fields

None.

### Iterators

* [range]( core.range): Iterates a certain number of times.