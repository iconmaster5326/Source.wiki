As you may know, Source compiles to bytecode. This bytecode is the Source Intermediate Language, or SIL.

All SIL instructions are composed of:
* The range in code it was generated from
* The type the operation is acting upon
* An opcode
* A list of arguments

## Instruction Set

### MOV
Format: **MOV R0 R1**  
Moves the value of the register R1 into R0.
### MOVN
Format: **MOVN R0 N**  
Moves the number N into R0.
### MOVS
Format: **MOVS R0 S**  
Moves the literal [string]( core.string) S into R0.
### MOVL
Format: **MOVL R0 I1 I2 I3...**  
Creates a [list]( core.list) containing I1,I2,I3... and puts it in R0.
### MOVA
Format: **MOVA R0 I1 I2 I3...**  
Creates an [array]( core.array) containing I1,I2,I3... and puts it in R0.
### RAWEQ
Format: **RAWEQ R0 R1 R2**  
Since `===` has no overload, it appears in SIL. Places in R0 the result of `R1===R2`.
### BEGIN
Format: **BEGIN**  
Creates a new lexical scope.
### END
Format: **END**  
Ends a scope created with BEGIN.
### NATIVE
Format: **NATIVE L C**  
This is a conversion of the [@lang]( @lang) directive. This tells the assembler to treat the string C in the language L.
### PROP
Format: **PROP R0 D**  
Indicates that the register R0 was tagged with the unknown directive D.
### CALL
Format: **CALL R0 F A1 A2 A3...**  
Calls the function F with arguments A1,A2,..., and puts the return result in R0.
### RET
Format: **RET R0 R1 R2...**  
In a function, returns the first argument.
In an iterator, yields all the arguments specified.
### TRUE
Format: **TRUE R0**  
Places the boolean true into R0.
### FALSE
Format: **FALSE R0**  
Places the boolean false into R0.
### LABEL
Format: **LABEL L**  
Defines a label called L.
### GOTO
Format: **GOTO L**  
Moves execution to the label L.
### GOTOT
Format: **GOTOT R0 L**  
Moves execution to the label L, but only if the register R0 contains true.
### GOTOF
Format: **GOTOF R0 L**  
Moves execution to the label L, but only if the register R0 contains false.
### DO
Format: **DO**  
Used to precede IF, WHILE, etc. to set up the conditionals necessary for execution.
### IF
Format: **IF R0**  
If R0 is false, skip execution to the enclosing ELSE or ENDB.
### ELSE
Format: **ELSE**  
Used with IF. Skip execution to the enclosing ELSE or ENDB.
### WHILE
Format: **WHILE R0**  
While R0 is true, execute the ENDB-enclosing code.
### REP
Format: **REP R0**  
Execute the ENDB-enclosing code until R0 is false.
### FOR
Format: **FOR R0 R1 R2...**  
Begins a for loop, with data given from the above ITER opcode. R0, R1, etc. are the iteration variables. The function of FOR is undefined if there is no ITER operation above it.
### ITER
Format: **ITER F R0 R1 R2...**  
Specifies what iterator a FOR loop will employ. F is the name of the iterator. R0, R1, etc. are the arguments to the iterator. The function of ITER is undefined if there is no FOR operation below it.
### ENDB
Format: **ENDB**  
Ends a block construct.
### BRK
Format: **BRK**  
Breaks out of a loop construct.
### CONT
Format: **CONT**  
Cycles in a loop construct.