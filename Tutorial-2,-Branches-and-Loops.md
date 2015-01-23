Source, being a programming language, needs a method to execute code conditionally. This is provided by an `if` statement:
<pre>
function ifExample() {
    local a = 1
    if a==1 {
        //this is always called, as a is always 1
    }

    if a==5 {
        //this is never called, as a is never 5
    } else {
        //this is always called, as a is always not 5
    }
}
</pre>

We have chained elseif branches as well:
<pre>
function elseifExample() {
    local x = 1
    if x==1 {
        //code
    } elseif x==2 {
        //more code
    } elseif x&lt;0 {
        //even more code
    } else {
        //last bit of code
    }
}
</pre>

Source has booleans as a specific type, and uses boolean operators:
<pre>
function booleanExample() {
    local b = true
    if b {
        //a is true, this is called
    }

    if not b {
        //never called, not b is false
    }

    if false and true {
        //never called
    }

    if true or false {
        //always called
    }
}
</pre>

Source also has loops. Here is a while loop:
<pre>
function whileExample() {
    local iter = 1
    while iter &lt; 10 {
        print(iter)
        iter += 1
    }
}
</pre>
Note that `iter += 1` is equivalent to `iter = iter + 1`.

Repeat loops also exist:
<pre>
function repeatExample() {
    local iter = 1
    repeat {
        print(iter)
        iter += 1
    } until iter &gt; 10
}
</pre>

Source has for (and for-each) loops as well, but more on that later.