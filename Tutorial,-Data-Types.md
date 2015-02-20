Source is a strictly typed language. All the data types it uses must be lined up to the compiler. However, Source gives you extreme flexibility in typing; most type data is inferenced in Source.

However, if you want to work with types, you can use the `as` keyword:
<pre>
function typesExample1() {
    local a as int = 2

    local a as int, b as int = 3,4
}
</pre>

The `as` keyword works differently in the left-hand side of an assignment than the right. In these `local` statements, these variables are being assigned explicit types by you, the programmer.

Functions also use `as` to declare argument and return types:
<pre>
function typesExample2(arg1 as real, arg2 as string) as int {
    //code here
}
</pre>
This describes a function that takes two arguments, a real number and a string, as input and returns an integer as output.

In expressions, `as` is a casting operator:
<pre>
function func(arg1 as int) {
    //process our arguments here
    return 3
}

function typesExample3() {
    func("3") //ERROR: Expected int argument, got string
    func("3" as int) //Not an error (well, not compile-time, at least)
}
</pre>
An important note: **`as` is not a conversion operator!** It merely tells the compiler to treat one data type as another. The second line of the above function will probably not run well, as arg1 is technically a string.

To do conversion, use the `to` operator:
<pre>
function typesExample4() {
    func("3" as int) //Will probably do nasty things.
    func("3" to int) //Will convert this string to an int properly.
}
</pre>

There are two main numeric types: `int` and `real`. They have a subtle difference in how they are initialized:
<pre>
function typesExample5() {
    local a as int = 3
    local b as real = 3.
}
</pre>
Notice the decimal in the declaration of `b`? That is what makes a real constant a real constant rather than an int one.

There are other types as well:
<pre>
function typesExample6() {
    local a as bool = true
    local b as char = '!'
    local c as string = "Hello, Source!"
    local d as array = [1,2,3]
}
</pre>

Finally, concerning operators: All mathematical operators must take 2 arguments of the same type, except for `~`, the concatenation operator. `~` takes 2 arguments of any type, and returns a string:
<pre>
function concatExample() {
    print("Hello "+"World") //valid, produces "Hello World"
    print("Hello "~"World") //valid, produces "Hello World"
    print("Hello "+3) //ERROR: attempt to add string and ints
    print("Hello "~3) //valid, produces "Hello 3"
}
</pre>