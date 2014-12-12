In Source, just about any operator can be easily overridden for your own data types. Such 'special' functions always begin with an underscore, and are prefaced with the type you are overriding behavior of.

## Operators

* Math operators:
 * `_add`: The `+` operator.
 * `_sub`: The `-` operator.
 * `_mul`: The `*` operator.
 * `_div`: The `/` operator.
 * `_mod`: The `%` operator.
 * `_pow`: The `^` operator.
 * `_bit_and`: The `&` operator.
 * `_bit_or`: The `|` operator.
 * `_neg`: The unary `-` operator.
 * `_bit_not`: The `!` operator.
 * `_concat`: The `~` operator.
* Boolean operators:
 * `_eq`: The `==` operator.
 * `_neq`: The `!=` operator.
 * `_lt`: The `<` operator.
 * `_gt`: The `>` operator.
 * `_le`: The `<=` operator.
 * `_ge`: The `>=` operator.
 * `_and`: The `and` operator.
 * `_or`: The `or` operator.
 * `_not`: The `not` operator.
* Other:
 * `_getindex`: Called when you read an index of an object of the given type.
 * `_setindex`: Called when you write to an index of an object of the given type.

## Examples

    function list._add(lst as list, other as list) {
        return lst.join(other)
    }
    
    @main
    function testOverride() {
        print([1,2,3]+[4,5,6])
    }