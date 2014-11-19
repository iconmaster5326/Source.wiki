_This page contains references to content that is not currently implemented. As such, any and all content may be subject to change without warning._

**buffer** is a data type from the [buffer]( buffer) package. It inherits from [?]( core.%3F-(type)). It represents a raw area of memory; a non-terminated array of bytes, basically. Note that buffers are _0-indexed_, not 1-indexed!

### Constructor

See [buffer._new]( buffer.buffer._new).

### Functions

* from [buffer]( buffer):
 * [copyInto]( buffer.buffer.copyInto): Copies a string into this buffer at a given index.
 * [fill]( buffer.buffer.fill): Fills a given region in this buffer with a single value.
 * [getString]( buffer.buffer.getString): Gets a string representing a the contents of a certain range of the buffer.
 * [bytes]( buffer.buffer.bytes): Gets an array of bytes representing a the contents of a certain range of the buffer.
 * [chars]( buffer.buffer.chars): Gets an array of one-character strings representing a the contents of a certain range of the buffer.

### Properties

* Is indexable.
 * [Get]( buffer.buffer._getindex): Reads a byte from the buffer at the given index.
 * [Set]( buffer.buffer._setindex): Writes a byte to the buffer at the given index.