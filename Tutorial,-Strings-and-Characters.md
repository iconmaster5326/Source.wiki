Source has built-in support for handling strings.

As expected, you use `"` to declare strings:
<pre>
function makeStrings() {
    local s as string = "Hello, Source!"
    print(s)
}
</pre>

Strings in Source are an array of UTF-8 characters. [Operations on strings]( core.string) include the following:
<pre>
function stringOps() {
    local s as string = "Hello, Source!"
    
    s.copy(5,3) //returns "o, "
    s.size() //returns 14
    s.find("Source") //returns 8
    s.empty() //returns false
}
</pre>

Unlike in traditional languages, normal strings are mutable constructs. You can do this:
<pre>
function stringOps2() {
    local s as string = "Hello, Source!"
    
    s.replace("World",8) //s becomes "Hello, World!"
    s.upper() //s becomes "HELLO, WORLD!"
}
</pre>

Strings are composed of [characters]( core.char). You can declare char constants like so:
<pre>
function makeChar() {
    local c as char = 'H'
    c = '!'
    c = '\n'
}
</pre>

Strings are indexable as well:
<pre>
function stringIndex() {
    local s = "ABCDE"
    print(s[4]) //prints 'D' 
    s[2] = 'H' //s is now "AHCDE"
}
</pre>

Characters also have their own functions for you:
<pre>
function charOps() {
    local a,b,c = 'H','$','4'
    
    a.isLetter() //returns true
    a.isSpace() //returns false

    b.isSymbol() //returns true
    b.isAlphanumeric() //returns false

    c.isDigit() //returns true
    c.isControl() //returns false
}
</pre>