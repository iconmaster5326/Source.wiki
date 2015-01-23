So, if you've seen the [basics on getting Source set up]( Getting Started With Source), you might have seen this function:
<pre>
@main
function hello() {
    print("Hello, Source!")
}
</pre>
Well, this function alone is a valid Source program; this one prints out a message and then exits.

A Source program consists of, at the topmost level, a series of functions and fields. No actual Source code execution occurs outside of a function or field initialization. The [@main]( @main) directive simply shows Source what function is executed on run time (more on directives later).

Functions are declared at the basic level as shown:
<pre>
function name(arg1,arg2,...) {
    code goes here
}
</pre>

The most basic thing you can manipulate in Source are variables. You create new variables with the `local` keyword:
<pre>
function localExample1() {
    local var = 3
}
</pre>
In that example, we set the variable `var` to the integer `3`.

You can create multiple variables on one line:
<pre>
function localExample2() {
    local a,b,c = 1,2,3
}
</pre>
Here, `a` is set to `1`, `b` is set to `2`, etc.

You don't need to assign to declare:
<pre>
function localExample3() {
    local var
}
</pre>

However, you need to assign to a variable to use it. Assigning values is simple:
<pre>
function assignExample1() {
    local var,a,b
    var = 2
    a,b = 5,6
}
</pre>

However, you must assign to a variable before you can use it elsewhere:
<pre>
function assignExample2() {
    local a
    print(a) //ERROR!
    a = 2
    print(a) //not error.
}
</pre>

As seen in the above example, you can (of course!) call other functions from within a function.
<pre>
@main
function func1() {
    print("Function 1!")
    func2()
}

function func2() {
    print("Function 2!")
}
</pre>

Functions can return values with the `return` keyword:
<pre>
@main
function func3() {
    print(func4())
}

function func4() {
    return "print this!"
}
</pre>

As a last note, you can use Source assignment syntax to swap two variables with one statement:
<pre>
@main
function swap() {
    local a,b = 1,2
    a,b = b,a
    print(a)
    print(b)
}
</pre>