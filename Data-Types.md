Every Source object may just be a number (literal or pointer), but Source is able to work with data in different ways. Source uses a robust type system that's automatic, flexible, and easily compilable. Any Source library can add their own data types to the system.

### Standard Package Types

* From [core]( core):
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
* from [io]( io):
 * [file]( io.file): A file handle.
 * [open_mode]( io.open_mode): An enum representing the file opening mode.
* from [fs]( fs):
 * [path]( fs.path): A reference to a possible file system location.
 * [attribute]( fs.attribute): An enum representing a file attribute.
* from [buffer]( buffer):
 * [buffer]( buffer.buffer): An allocated area of memory.
* from [pointer]( pointer):
 * [ptr[V]]( pointer.ptr): A pointer to a variable.
 * [fptr[F,A...]]( pointer.fptr): A pointer to a function.
* from [complex]( complex):
 * [complex]( complex.complex): A complex number.
* from [random]( random):
 * [rng]( random.rng): A random number generator.