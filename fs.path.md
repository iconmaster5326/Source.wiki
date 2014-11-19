_This page contains references to content that is not currently implemented. As such, any and all content may be subject to change without warning._

**path** is a data type from the [fs]( fs) package. It inherits from [?]( core.%3F-(type)). It represents an abstract path in the file system. Paths are used to get information about the state of files in the file system, and to do common file system actions.

### Constructor

See [path._new]( fs.path._new).

### Functions

* from [fs]( fs):
 * [isFile]( fs.path.isFile): Returns whether or not this path is pointing to a file.
 * [isFolder]( fs.path.isFolder): Returns whether or not this path is pointing to a folder.
 * [exists]( fs.path.exists): Returns whether or not this path is pointing to a valid file system object.
 * [open]( fs.path.open): Opens the file at this path.
 * [chdir]( fs.path.chdir): Relatively changes the destination this path represents.
 * [updir]( fs.path.updir): Relatively changes the destination this path represents upward.
 * [mkdir]( fs.path.mkdir): Creates a directory at this path if none exists.
 * [remove]( fs.path.remove): Removes the file or folder at this path.
 * [name]( fs.path.name): Returns the name of the terminal term of this path.
 * [absolute]( fs.path.absolute): Alters the path to be an absolute path.
 * [rename]( fs.path.rename): Renames the file or folder at this path.
 * [getAttrib]( fs.path.getAttrib): Gets an attribute of the file at this path.
 * [setAttrib]( fs.path.setAttrib): Sets an attribute of the file at this path.
 * [files]( fs.path.files): Returns a list of all files and folders in this path if this path is a directory.
 * [move]( fs.path.move): Moves the file or folder at this path to a new path.
 * [copy]( fs.path.copy): Copies the file or folder at this path to a new path.

 ### Properties

* Castable from:
 * [string]( core.string): Converts a string to the path the string represents.

* Castable to:
 * [string]( core.string): Converts a path to the string of the path.