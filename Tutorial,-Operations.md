Source has a collection of standard operators for you to use and overload.

### Math Operators
<pre>
function mathOps() {
    local a as int
    a = 1 + 1 //addition
    a = a - 2 //subtraction
    a = -a //unary negation
    a = 2 * 3 //multiplication
    a = a / 2 //division
    a = a % 5 //modulo
    a = a ^ 2 //exponent
}
</pre>

### Boolean Operators
<pre>
function boolOps() {
    local a as bool
    a = 1==1 //equality
    a = 1!=2 //inequality
    a = 1<2 //less than
    a = 3>2 //greater than
    a = 1<=1 //less than or equal to
    a = 5>=3 //greater than or equal to
    a = a and true //boolean AND
    a = a or false //boolean OR
    a = not a //unary NOT
    a = 5===5 //raw equality
}
</pre>

### A Note On Equality
Note that the equality operators and raw equality operators may do different things. For example, take strings:

<pre>
function eqTest() {
    local s1 = "string"
    local s2 = "string"
    
    print(s1==s2)  //prints true
    print(s1===s2) //prints false
}
</pre>

The `==` operator compares strings char-for-char, while `===` sees if the variables point to the same thing!

### Bitwise Operators
<pre>
function bitOps() {
    local a as int
    a = a & 16 //binary AND
    a = a | 2 //binary OR
    a = !a //binary NOT
    a = a &lt;&lt; 2 //shift left logical
    a = a >> 4 //shift right logical
    a = a >>> 8 //shift right arithmetic
}
</pre>

### Other Operators
<pre>
function otherOps() {
    local a as int = 5
    
    local b as real = a as real //type casting
    local c as real = a to real //type conversion

    local d as string = "string here"
    d = d ~ " and here" //string concatenation
}
</pre>