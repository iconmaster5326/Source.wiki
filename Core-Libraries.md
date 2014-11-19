_This page contains references to content that is not currently implemented. As such, any and all content may be subject to change without warning._

### The Core Libraries

As per Source specifications, all Source platforms will have to implement (or at least include no-op references to) a set of core libraries. The set of libraries are as follows:
* core: The core library. Imported into all Source projects without an import statement.
* math: The basic math library.
* system: Miscellaneous system functions, like exiting, environment variables, and time access.
* io: Basic file read/write support.
* fs: Advanced file system operations, like directory manipulation, renaming, etc.
* buffer: A library giving a "raw memory" data type. The 'malloc' of Source.
* pointer: Variable and function pointer support.
* complex: Simple manipulation of complex numbers.
* random: Access to a RNG.
* regex: Simple support for regular expressions

### Limitations

Some platforms are more limited than others. For instance, HPPL has no concept of a file system. Therefore, not all platforms can support all libraries. A good Source platform will either

1. Emulate the concept as well as it can
2. Give an error compile-time
3. Implement the functions, but make them all do nothing