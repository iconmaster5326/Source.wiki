Sequential data access is important. Source, being an important language, includes lists and arrays as a means to store arrays of data.

You declare lists with square brackets:
<pre>
function initLists() {
    local a = [] //empty list
    local b = [1] //one item
    local c = [1,2,3] //many items
    local d = [1,"str",2.] //many items, many types
}
</pre>

You also get and set items in lists with square brackets:
<pre>
function indexLists() {
    local a = [7,8,9]
    print(a[2]) //prints 8
    a[3] = 42
    print(a[3]) //prints 42
}
</pre>
Note that lists are 1-indexed.

There are [several operations]( core.list) for you to do on lists:
<pre>
function listOps() {
    local a = [7,8,9]
    a.append(10) //a is now [7,8,9,10]
    a.prepend(6) //a is now [6,7,8,9,10]
    a.insert(2,7.5) //a is now [6,7,7.5,8,9,10]
    a.pop() //a is now [6,7,7.5,8,9]
    a.remove(3) //a is now [6,7,8,9]
    a.reverse() //a is now [9,8,7,6]
    a.clear() //a is now []
}
</pre>

Getting the size of a list is simple:
<pre>
function listSize() {
    local a = ["s","f","!"]
    return a.size() //returns 3
}
</pre>

There is another type of list in Source: An [array]( core.array). Unlike lists, arrays have a fixed initial size. This means that arrays are faster to access than lists, but have more limited operations.
<pre>
function createArray() {
    local a = [1,2,3,5] as array //the 'as array' there is important!
}

function arraysOps() {
     local a = [5,6,7] as array
     a.size() //returns 3
     a.first() //returns 5
     a.last() //returns 7
     a.empty() //returns false
     
     a.fill(42) //fills the array with 42s
     a.copy(2,2) //returns [6,7] as array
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

You can also make your own custom set of iteration variables with a iterator function, but more on that in a later tutorial.