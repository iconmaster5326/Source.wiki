In Source, just about any operator can be easily overridden for your own data types. Such 'special' functions always begin with an underscore, and are prefaced with the type you are overriding behavior of.

## Operators

* Math operators:
 * `_add`: The `+` operator.
 * `_sub`: The `-` operator.
 * `_mul`: The `*` operator.
 * `_div`: The `/` operator.
 * `_mod`: The `%` operator.
 * `_pow`: The `^` operator.
 * `_neg`: The unary `-` operator.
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
* Bit operators:
 * `_band`: The `&` operator.
 * `_bor`: The `|` operator.
 * `_bnot`: The `!` operator.
 * `_sll`: The `<<` operator.
 * `_srl`: The `>>` operator.
 * `_sra`: The `>>>` operator.
* Other:
 * `_cast`: The `to` operator.

## Indexing
 * `_getindex`: Called when you read an index of an object of the given type.
 * `_setindex`: Called when you write to an index of an object of the given type.

## Iterators
 * `_iter`: Called when a non-iterator is given after the `in` in a for loop.

## Types and Structs
 * `_new`: Called when a new instance of a type is created.

## Examples

    function list._add(lst as list, other as list) {
        return lst.join(other)
    }
    
    @main
    function testOverride() {
        print([1,2,3]+[4,5,6])
    }