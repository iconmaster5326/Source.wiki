In Source, any base data type is extensible. You can create your own types with the `type` keyword:

<pre>
type myType {
    function doThing(this as myType) {
        print("Thing done!")
    }
}
</pre>
This creates a new type, myType. It can't have fields, but it can have functions. The function `doThing` is now called by `myType.doThing`:
<pre>
function typeTest1(mt as myType) {
    myType.doThing(mt)
    mt.doThing()
}
</pre>

You create new instances of types with the `new` keyword:
<pre>
function typeTest2() {
    local mt = new myType()
    mt.doThing()
}
</pre>

You can define what happens with the `new` operator with the overload function `_new`:
<pre>
type myType2 {
    function _new(this as myType2) {
        print("Created a myType2!")
    }

    function _new(this as myType2, a) {
        print("Created a myType2 with "~a~"!")
    }
}

function typeTest3() {
    local mt1 = new myType()
    local mt2 = new myType("an argument")
}
</pre>

You can also extend other types with the `extends`, gaining their functionality:
<pre>
type vector2 extends list {
	function _new(this as vector2,x as int,y as int) {
		this.append(x)
		this.append(y)
	}

	function getX(this as vector2) {
		return this[1]
	}

	function getY(this as vector2) {
		return this[2]
	}
}

@main
function v2test() {
	local v2 = new vector2(5,8)
	print("X: "~v2.getX())
	print("Y: "~v2.getY())
}
</pre>