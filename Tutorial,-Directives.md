What is a directive? I implore you to recall your first Source program:
<pre>
@main
function hello() {
    print("Hello, Source!")
}
</pre>

Remember talking about `@main`? Well, [@main]( @main) is a directive. A directive starts with a `@` and ends with any whitespace character.

There are two kinds of directives: Global and local directives. `@main` is a local directive. Local directives are 'attached' to the element in front of it; in the above example, @main is attached to the function `hello`. Local directives have different meanings depending on what's after the @ and what it's attached to.

For instance, `@main` attaches to functions, and specifies that that function is the one to be ran when you run the compiled Source program. Other local directives go other places and do other things.

[@inline]( @inline) is another directive. You can apply it to functions and local variables to turn them into constants. As constants, they are inlined into the code directly when they are referenced:
<pre>
@inline function inlinedFunc(arg as int) {
    return arg + 1
}

function inlineExample() {
    @inline
    local x = 2
    print(inlinedFunc(x))
}
</pre>
This is equivalent to:
<pre>
@inline function inlinedFunc(arg as int) {
    return arg + 1
}

function inlineExample() {
    print(inlinedFunc(2))
}
</pre>
Which is, in turn, equivalent to:
<pre>
function inlineExample() {
    print(inlinedFunc(2 + 1))
}
</pre>

[@safe]( @safe) is another. You apply it to functions to make them explicitly typed; that is, any `local` without an `as` is an error:
<pre>
@safe
function safeMode() {
    local a as int = 2 //valid
    local b = 3 //ERROR: @safe mode is on!
}
</pre>

Global directives are like local ones, except that they begin with `@@` instead of `@`. They also do not attach to anything. They instead attach to _everything_:
<pre>
@@safe

function func1() {
    local x as real = 2.5 //valid
}

function func2() {
    local y = 3.14 //ERROR: @safe mode is on!
}
</pre>
In this example, `@@safe` makes _all_ of your functions `@safe`.

Luckily for you, you can always disable directives with antidirectives:
<pre>
@@safe

function func1() {
    local x as real = 2.5 //still valid
}

@!safe
function func2() {
    local y = 3.14 //now valid.
}
</pre>
An antidirective is prefaced with a `!` and removes the directive placed earlier on it.

Of course, you could have simply done this:
<pre>
@@safe

function func1() {
    local x as real = 2.5
}

@@!safe

function func2() {
    local y = 3.14
}
</pre>

You can also use directives for conditional compilation. Define a string with [@def]( @def), and use [@ifdef]( @ifdef) or [@ifndef]( @ifndef) to include a function or not:
<pre>
@@def=thing

@ifdef=thing
function willCompile() {
    
}

@ifdef=other_thing
function willNotCompile() {
    
}
</pre>
You can also use [@undef]( @undef) to undefine definitions:
<pre>
@@def=thing

@ifdef=thing
function willCompile() {
    
}

@@undef=thing

@ifndef=thing
function willCompileToo() {
    
}
</pre>