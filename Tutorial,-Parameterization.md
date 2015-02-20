Earlier, you learned what the [list]( core.list) type was. In it, you could have elements of mixed data type:
<pre>
function validList() {
    local a as list = [1,"wow",false,[2,5]]: //totally valid list
}
</pre>

What if you wanted to make sure the elements of a list are all of the same type? Well, there's a way:
<pre>
function validList() {
    local a as list = [1,"wow",false,[2,5]]: //valid
    local b as list[int] = [1,"wow",false,[2,5]]: //ERROR: not all types of list are ints!
}
</pre>
This is an example of type parameterization in action. To detonate any type as having parameters, you put square brackets next to the base type and insert any parameter types. In our example, `b` is of type list. This type has one parameter of int.
With lists, this first parameter indicates the type that the list holds. In reality, when you say something is of type `list`, you're really saying something is of type `list[?]`. Since [?]( core.?) is the base type of all Source types, anything can go in a list of `?`s.

Let's see how the list function [append]( core.list.append) reacts to parameters:
<pre>
function appendTest() {
    local li as list[real] = []:
    li.append(2.) //valid
    li.append("HELLO") //ERROR: parameter 1 mismatch: expected real, got string
}
</pre>
As you can see, `append` has been modified so that it only accepts parameters that are valid for this input list.

How does `append` do this? Well, if `append` was expressed in Source notation, it would look like this:
<pre>
function list.append[T](li as list[T], item as T) {
    //do appendy stuff here
}
</pre>
The `[T]` after the function name tells us that we are creating a parameterized function. We have one parameter, which we arbitrarily called `T`. In the arguments, we specify that we take a list of `T` and that the item we insert is of type `T`. Since `T` is the same parameter, any calls to `list.append` must be called with arguments that match our definitions: The item to be inserted must be the same as the parameter of the input list.

Right now, the parameter `T` above could represent any type possible. What if we want to be more specific? The possible types for parameters can be narrowed down to a type and it's subtypes as follows:
<pre>
function paramTest[A as int](a1 as A,a2 as A) {
    return a1+a2
}
</pre>
Here, we create a function with a parameter that has to be an [int]( core.int) or a subtype of int. This way, we can add them in the code without trouble.

Parameters can get quite complex. Here's a function to flatten a list:
<pre>
function list.flatten[T](self as list[list[T]]) as list[T] {
    local res as list[T] = []:
    for li as list[T] in self {
        res.appendAll(li)
    }
    return res
}
</pre>