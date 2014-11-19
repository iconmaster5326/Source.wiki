_This page contains references to content that is not currently implemented. As such, any and all content may be subject to change without warning._

**open_mode** is an enumeration from the [io]( io) package. It represents the method in which you want a given file to be opened in. It is used with [open]( io.open).

### Values

* `READ`: Read mode. File is opened and read from the beginning.
* `WRTIE`: Write mode. File is opened, cleared, and written to from the beginning.
* `APPEND`: Append mode. File is opened and written to from the end.
* `READ_UPDATE`: Update mode. File is opened and can be written from or read to.
* `WRITE_UPDATE`: Update mode. File is opened, cleared, and can be written from or read to.
* `APPEND_UPDATE`: Update mode. File is opened and can be written from or read to from the end.