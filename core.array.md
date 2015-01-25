_This page contains references to content that is not currently implemented. As such, any and all content may be subject to change without warning._

### Overview

**array** is a data type from the [core]( core) package. It inherits from [?]( core.%3F-(type)). It represents a length-terminated array of values of the same type. Arrays in Source are 1-indexed.

### Type Parameters

* `T`: The type of the items this array contains.
 
### Constructor

See [array._new]( core.array._new).

### Functions

* from [core]( core):
 * [size]( core.array.size): Returns the size of the array.
 * [first]( core.array.first): Returns the first item in the array.
 * [last]( core.array.last): Returns the last item in the array.
 * [concat]( core.array.concat): Converts the array to a string, with an optional separator string.
 * [empty]( core.array.empty): Returns whether or not an array is of length 0.
 * [inBounds]( core.array.inBounds): Given an index, returns whether or not that index is a valid reference into this array.
 * [find]( core.array.find): Returns the index of an item in this array, or -1 if not found.
 * [has]( core.array.has): Returns whether or not an item exists in this array.
 * [copy]( core.array.copy): Returns a shallow copy of this array or a section of this array.
 * [fill]( core.array.fill): Sets all elements of this array to a given value.
 * [join]( core.array.join): Returns a array that is the combination of copies of the 2 argument arrays.
 * [replace]( core.array.replace): Replaces a range of values in an array with new values.

### Iterators

* From [core]( core):
 * [pairs]( core.array.pairs): Iterates over each item in this array, giving the index and the value.
 * [revpairs]( core.array.revpairs): Like pairs, but in reverse.

### Properties

* Castable from:
 * [list]( core.list): Turns a list into an array, making the length static.

* Is indexable:
 * [Get]( core.array._getindex): Gets the ith item in this array.
 * [Set]( core.array._setindex): Sets the ith item in this array.