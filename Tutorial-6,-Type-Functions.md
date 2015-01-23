Source has types. Some types have operations you perform on them a lot; finding the size of a list, for instance. To make operations on potentially complex data types simple, Source has a robust system for turning functions into type methods.

Let us take this code into consideration:
<pre>
function func() {
    local a as list = []
    return a.size()
}
</pre>

Here, `size` is a method of the type `list`. You call the function with the name `a.size`. However, the function you're calling when you call `a.size` is actually called `list.size`. What gives?

You just called a type function. You can make your own type functions:
<pre>
function test() {
    local x as int = 3
    return x.increment() //returns 4
}

function int.increment(self as int) {
    return self + 1
}
</pre>
This is equivalent to:
<pre>
function test() {
    local x as int = 3
    return int.increment(x) //returns 4
}

function int.increment(self as int) {
    return self + 1
}
</pre>

This way, you can define new methods for any type, even one you did not make yourself.

Type methods are integral to [operator overloading]( Overloadable Operators). Normally, this program will not run:
<pre>
function overloadTest() {
    return 1 + 2.3 //ERROR: cannot add int with real
}
</pre>
However, we can make it run:
<pre>
function overloadTest() {
    return 1 + 2.3 //It works now!
}

function int._add(i as int, r as real) {
    return i + (r to int)
}
</pre>
All we did is include a type function of `int` called `_add`. All overloads begin their names with a `_`. Note that it explicitly takes a left-value argument as an int and a right-value argument as a real.

Finally, type parentage affects type functions. For instance, giving the type [?]( core.?) a function will give _all_ entities this function:
<pre>
function allTest() {
    print((1).func())
    print("wow".func())
}

function ?.func(item as ?) {
    return 1
}
</pre>