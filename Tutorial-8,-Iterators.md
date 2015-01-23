If you recall the [the tutorial on for loops]( https://github.com/iconmaster5326/Source/wiki/Tutorial%205,%20List%20Operations), you might remember the fact that I mentioned custom iteration variables. Well, this is possible with iterators.

Iterators are similar to functions, except you declare them with the `iterator` keyword:
<pre>
iterator testIter(arg1,arg2,arg3) {
    //you'll need to return somewhere here!
}
</pre>

Unlike functions, iterators use the `return` statement differently. When you return in an iterator, you don't actually return. You yield to the for loop that's calling you instead. Here's an example:
<pre>
@main
function basicIterTest() {
    for i in testIter() {
        print(i)
    }
}

iterator testIter() {
    return 1
    return 2
    return 3
}
</pre>
Due to `testIter`, the [print]( core.print) function will be called 3 times, given 1 the first time, 2 the second, etc. With each `return` in `testIter`, the body of the above loop is being called with the returned value.

Also unlike functions, iterators can return multiple values. To do this, you have to explicitly define the types that are being returned, however:
<pre>
iterator multiRet() as (int,int,int) {
    return 1,2,3
}
</pre>
Note that the parenthesis around multiple types are not optional. This defines a iterator that will yield only once (not much of an iterator, eh?), but it will fill 3 values in the for loop, like this:
<pre>
function testMultiRet() {
    for a,b,c in multiRet() {
        print(a,b,c)
    }
}
</pre>

Iterators are a flexible way to loop over data. Just for fun, let's define the [pairs]( core.list.pairs) function ourselves:
<pre>
iterator list.pairs[T](li as list[T]) as (int,T) {
    for i as int in range(1,li.size()) {
        return i,li[i]
    }
}
</pre>

One last note: there is an overload iterator as well. When an object instead of an iterator is given to a for loop, it uses the type function `_iter`:
<pre>
@main
function countUp() {
    for num in 5 {
        print(num)
    }
}

iterator int._iter(n as int) as (int) {
    for i as int in range(1,n) {
        return i
    }
}
</pre>