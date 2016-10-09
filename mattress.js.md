**mattress.js** is a component of Drowsy intended to make it easier to deal with numerically-typed variables, particularly for interpreting code that expects certain common semantics that are not trivial to get right in JavaScript.

_(Please keep in mind that the main goal of this module is to get the right logic/semantics, not high performance. Do not be surprised if code that uses these features is significantly slower than equivalent code that just uses plain JavaScript variables and operators. It is not recommended to use this module if you can avoid it.)_

The basic types involved are: `Int8`, `Int16`, `Int32`, `Int64`, `Uint8`, `Uint16`, `Uint32`, `Uint64`, `Float32`, `Float64`, `Boolean`

# Boxed Types

You can create a boxed type by using `.as<Type>` property of a number or boolean literal:

    var intX = (0).asBoxedInt32;
    var booleanY = (true).asBoxedBoolean;

For 64-bit types, use a string-enclosed number literal (if using a -/+ sign symbol, remember to keep it _inside_ the string). Preferably make it hexadecimal, using the `0x` prefix, but decimal (and binary) will work as well:

    var ulongZ = ('0x8888888800000000').asBoxedUint64;

Once you have a boxed type, you can use the `.set()` method to replace its value:

    intX.set(10);
    booleanY.set(false);
    longY.set('0x4242424242424242');

The `.set()` method will return the new value in *normalized* form. For `Int64` and `Uint64` values, this means the boxed value itself is returned, but for all other types this means the basic type (Number or Boolean) that it contains.

You can also mutate a boxed value by using a number of variants of the form `.set_<op>()`:

    intX.set_add(20); // add 20 to the current value
    intX.set_lshift(3); // binary-shift the value, 3 bits to the left

Here is the full list of available mutate operations:

* `set_add(v)`: add
* `set_sub(v)`: subtract
* `set_mul(v)`: multiply
* `set_div(v)`: divide
* `set_mod(v)`: modulus
* `set_bor(v)`; bitwise OR
* `set_band(v)`: bitwise AND
* `set_bxor(v)`: bitwise XOR
* `set_lshift(count)`: left bit-shift
* `set_rshift(count)`: right bit-shift, logical
* `set_arshift(count)`: right bit-shift, arithmetic

Like `.set()`, these variants return the new value in normalized form.