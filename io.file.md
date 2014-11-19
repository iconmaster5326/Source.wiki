_This page contains references to content that is not currently implemented. As such, any and all content may be subject to change without warning._

**file** is a data type from the [io]( io) package. It inherits from [?]( core.%3F-(type)). It represents the handle of a file, used to read and write from it. You create files with [open]( io.open).

### Functions

* from [io]( io):
 * [read]( io.file.read): Reads a single character from this file.
 * [readLine]( io.file.readLine): Reads a newline-terminated string from this file.
 * [readAll]( io.file.readAll): Reads the entire contents of this file a a string.
 * [write]( io.file.write): Writes a character or string into this file.
 * [writeLine]( io.file.writeLine): Writes a newline-terminated string or character to this file.
 * [flush]( io.file.flush): Flushes the written contents of this file to output.
 * [close]( io.file.close): Closes this file, freeing this handle.
 * [eof]( io.file.eof): Returns whether or not the file is out of data to read.
 * [lines]( io.file.lines): Returns all the newline-terminated lines read from this file in a list.
 * [chars]( io.file.chars): Returns all the single-character strings read from this file in a list.
 * [bytes]( io.file.bytes): Returns all the characters read from this file in a list.