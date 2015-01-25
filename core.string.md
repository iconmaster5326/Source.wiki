_This page contains references to content that is not currently implemented. As such, any and all content may be subject to change without warning._

**string** is a data type from the [core]( core) package. It inherits from [?]( core.%3F). It represents a mutable array of characters.

### Constructors

See [string._new]( core.string._new).

### Functions

* from [core]( core):
 * [string.copy]( core.string.copy): Returns a substring of a string with a given beginning index and size.
 * [string.empty]( core.string.empty): Returns whether or not this string is an empty string.
 * [string.size]( core.string.size): Returns the number of characters in this string.
 * [string.find]( core.string.find): Returns the index of a substring in this string, or -1 if not found.
 * [string.has]( core.string.has): Returns whether or not a substring is in this string.
 * [string.split]( core.string.split): Returns a list of strings delimited by a separator.
 * [string.replace]( core.string.replace): Replaces a range of values in an string with new values.
 * [string.lower]( core.string.lower): Converts a string to lowercase.
 * [string.upper]( core.string.upper): Converts a string to uppercase.
 * [string.chars]( core.string.chars): Returns a list of characters that compose this string.

### Properties

* Castable from:
 * [?]( core.%3F): Converts any object to a string representing it.
* Castable to:
 * [int]( core.int): Converts a string to an int. Can fail.
 * [real]( core.real): Converts a string to a real. Can fail.
* Is indexable:
 * [Get]( core.string._getindex): Given the index i, returns the ith character.
 * [Set]( core.string._setindex): Sets the character at the given index.
* Is iterable:
 * [Iterate]( core.string._iter): Iterates over the characters in the string.