Sequential data access is important. Source, being an important language, includes arrays and lists as a means to store arrays of data.

Let us begin with arrays. An array is a collection of fixed size. You declare arrays with square brackets:
<pre>
function initArrays() {
    local a = [] //empty array
    local b = [1] //one item
    local c = [1,2,3] //many items
    local d = [1,"str",2.] //many items, many types
}
</pre>

You also get and set items in lists with square brackets:
<pre>
function indexArrays() {
    local a = [7,8,9]
    print(a[2]) //prints 8
    a[3] = 42
    print(a[3]) //prints 42
}
</pre>
Note that arrays and lists are 1-indexed in Source.

Getting the size of an array is simple:
<pre>
function arraySize() {
    local a = ["s","f","!"]
    return a.size() //returns 3
}
</pre>

There are [several operations]( core.array) for you to do on arrays:
<pre>
function arraysOps() {
     local a = [5,6,7]
     a.size() //returns 3
     a.first() //returns 5
     a.last() //returns 7
     a.empty() //returns false
     
     a.fill(42) //fills the array with 42s
     a.copy(2,2) //returns [6,7] as array
}
</pre>

Lists are another collection, except with dynamic length. You declare lists using the `as` operator in a special manner:
<pre>
function initLists() {
    local a as list = [1,2,3] as list //The `as list` is important!
}
</pre>

Lists have some of the [same operations]( core.list) as arrays. They also have their own functions for adding or removing elements:
<pre>
function listOps() {
    local a = [7,8,9] as list
    a.append(10) //a is now [7,8,9,10]
    a.prepend(6) //a is now [6,7,8,9,10]
    a.insert(2,7.5) //a is now [6,7,7.5,8,9,10]
    a.pop() //a is now [6,7,7.5,8,9]
    a.remove(3) //a is now [6,7,8,9]
    a.reverse() //a is now [9,8,7,6]
    a.clear() //a is now []
}
</pre>

For loops can be used to iterate over the contents of a list or an array:
<pre>
function forEach() {
    local a = [5,546,4554,12,3]
    for number in a {
        print(number)
    }
}
</pre>

Your basic for loops found in normal languages can be replaced with the function [range]( core.range). Here's a loop to count from 1 to 10:
<pre>
function forLoop() {
    for i in range(1,10) {
        print(i)
    }
}
</pre>

Here's one going from 10 to 1:
<pre>
function forLoop2() {
    for i in range(10,1,-1) {
        print(i)
    }
}
</pre>

Now, on to more advanced for loops: The [pairs]( core.pairs) function lets you get the index _and_ value of a list's elements:
<pre>
function forEach() {
    local a = [5,546,4554,12,3]
    for index,number in a.pairs() {
        print("index is "~index~", value is "~number)
    }
}
</pre>

[revpairs]( core.revpairs) works in reverse:
<pre>
function forEach() {
    local a = [5,546,4554,12,3]
    for index,number in a.revpairs() {
        print("index is "~index~", value is "~number)
    }
}
</pre>

You can also make your own custom set of iteration variables with a iterator function, but more on that in a [later tutorial](Tutorial, Iterators).