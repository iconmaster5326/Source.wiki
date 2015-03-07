_This page contains references to content that is not currently implemented. As such, any and all content may be subject to change without warning._

### Overview

**map** is a data type from the [core]( core) package. It inherits from [?]( core.%3F-(type)). It represents a map data type, mapping key to values.

### Type Parameters

* `K`: The key type.
* `V`: The value type.
 
### Constructor

See [map._new]( core.map._new).

### Functions

* from [core]( core):
 * [size]( core.map.size): Returns the number of entries in this map.
 * [empty]( core.map.empty): Returns whether or not this map is empty.
 * [getKey]( core.map.getKey): Finds the key corresponding to a value. Can fail.
 * [hasKey]( core.map.hasKey): Returns whether or not a key exists in this map.
 * [hasValue]( core.map.hasValue): Returns whether or not a value exists in this map.
 * [copy]( core.map.copy): Returns a shallow copy of this map.
 * [clear]( core.map.clear): Clears the contents of this map, making it empty.

### Iterators

* From [core]( core):
 * [keys]( core.map.keys): Iterates over the keys in this map.
 * [values]( core.map.values): Iterates over the values in this map.

### Properties

* Is indexable:
 * [Get]( core.map._getindex): Gets a value in the map.
 * [Set]( core.map._setindex): Sets a value in the map.
* Is iterable:
 * [Iterate]( core.map._iter): Iterates over both keys and values.