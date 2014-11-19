_This page contains references to content that is not currently implemented. As such, any and all content may be subject to change without warning._

**string** is a data type from the [core]( core) package. It inherits from [?]( core.%3F-(type)). It represents an immutable array of characters.

### Constructors

See [string._new]( core.string._new).

### Static Functions

* [string.char]( core.string.char): Given a character, returns a string representing that character.

### Functions

* from [core]( core):
 * [string.copy]( core.string.copy): Returns a substring of a string with a given beginning index and size.
 * [string.empty]( core.string.empty): Returns whether or not this string is an empty string.
 * [string.size]( core.string.size): Returns the number of characters in this string.
 * [string.find]( core.string.find): Returns the index of a substring in this string, or -1 if not found.
 * [string.has]( core.string.has): Retuns whether or not a substring is in this string.
 * [string.byte]( core.string.ord): Returns the character value of the first character in the string.
 * [string.split]( core.string.split): Returns a list of strings delinated by a seperator.
 * [string.replace]( core.string.replace): Replaces a substring of a sting with another string.
 * [string.lower]( core.string.lower): Converts a string to lowercase.
 * [string.upper]( core.string.upper): Converts a string to uppercase.
 * [string.bytes]( core.string.bytes): Returns a list of characters in the string.
 * [string.chars]( core.string.chars): Returns a list of single-character strings that compose this string.

### Properties

* Castable from:
 * [?]( core.%3F-(type)): Converts any object to a string representing it.
