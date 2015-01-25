_This page contains references to content that is not currently implemented. As such, any and all content may be subject to change without warning._

### Overview

**list** is a data type from the [core]( core) package. It inherits from [?]( core.%3F-(type)). It represents a variable-length list of values of the same type. Lists in Source are 1-indexed.

### Type Parameters

* `T`: The type of the items this list contains.
 
### Constructor

See [list._new]( core.list._new).

### Functions

* from [core]( core):
 * [size]( core.list.size): Returns the size of the list.
 * [first]( core.list.first): Returns the first item in the list.
 * [last]( core.list.last): Returns the last item in the list.
 * [concat]( core.list.concat): Converts the list to a string, with an optional separator string.
 * [empty]( core.list.empty): Returns whether or not an list is empty.
 * [inBounds]( core.list.inBounds): Given an index, returns whether or not that index is a valid reference into this list.
 * [find]( core.list.find): Returns the index of an item in this list, or -1 if not found.
 * [has]( core.list.has): Returns whether or not an item exists in this list.
 * [copy]( core.list.copy): Returns a shallow copy of this list or a section of this list.
 * [append]( core.list.append): Adds a new value to the end of this list.
 * [prepend]( core.list.prepend): Adds a new value to the beginning of this list.
 * [pop]( core.list.pop): Takes the last value off of this list and returns it.
 * [popFirst]( core.list.popFirst): Takes the first value off of this list and returns it.
 * [insert]( core.list.insert): Inserts an item into this list at a given index.
 * [remove]( core.list.remove): Removes an item from this list at a given index and returns it.
 * [appendAll]( core.list.appendAll): Adds all the items from a list into this one from the end.
 * [prependAll]( core.list.prependAll): Adds all the items from a list into this one from the start.
 * [insertAll]( core.list.insertAll): Adds all the items from a list into this one from a given index.
 * [reverse]( core.list.reverse): Returns the list with its elements reversed.
 * [sort]( core.list.sort): Sorts the list in ascending order.
 * [clear]( core.list.clear): Clears the contents of this list, making it empty.

### Iterators

* From [core]( core):
 * [pairs]( core.list.pairs): Iterates over each item in this list, giving the index and the value.
 * [revpairs]( core.list.revpairs): Like pairs, but in reverse.

### Properties

* Castable from:
 * [array]( core.array): Turns an array into an list, making the length dynamic.

* Is indexable:
 * [Get]( core.list._getindex): Gets the ith item in this list.
 * [Set]( core.list._setindex): Sets the ith item in this list.