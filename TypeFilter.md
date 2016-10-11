Require Path: `'TypeFilter'`

`TypeFilter.where()` can be called using any of the following parameter patterns:
+ `([string] [, object])`: the string is taken as a type name, and the object is interpreted as a [[parameters object|TypeFilter#parameters-object]]. Any parameters included in the string are added too.  
If the category or subtype is `*` this means match any.  
If the string is not specified, this is the same as `'*/*'`.
+ `(string, string [, object])`: the strings are concatenated with a `/` between them, otherwise the same as `(string [, object])`
+ `(RegExp [, RegExp] [, object])`: similar to `(string, string [, object])` except using regular expressions to match the category and subtype  
**Note:** unlike with strings, even when there is a single regular expression, it is only used the match the `'category/subtype'` part, **not** the type parameters -- an object must be specified for those
+ `(string, RegExp [, object])`, `(RegExp, string [, object])`: same as `(RegExp, RegExp [, object])` with the strings representing an exact match (or `'*'` for any)
+ `(true)`: a filter that matches anything.  
Same as `'*/*'`, or no parameters at all).
+ `(false)`: a filter that matches nothing.  
This may be useful if you want a starting point to build up a filter iteratively using the `.or()` method.
+ `(TypeFilter)`: an existing TypeFilter object just gets returned as itself.

`TypeFilter.except(...)` is the same as `TypeFilter.where(true).except(...)`

## Parameters Object
A TypeFilter parameters object has ordinary string keys for parameter names (these should *not* be percent-encoded) and the value one of:
+ a string: parameter must have this exact value
+ a regular expression: parameter value must match this, using `.test()`
+ `true`: parameter must be present
+ `false`: parameter must not be present

## Methods
+ `.or()`: the parameter(s) are passed to `TypeFilter.where()` to create another TypeFilter, which is then combined with this current filter, to create a third filter which passes if *either* this or the other one passes. The third filter is returned.
+ `.where()`: the parameter(s) are passed to TypeFilter.where() to create another TypeFilter, which is then combined with this current filter, to create a third filter which passes if *both* this and the other one passes. The third filter is returned.
+ `.except()`: the parameter(s) are passed to TypeFilter.where() to create another TypeFilter, which is then combined with this current filter, to create a third filter which passes if this filter does pass but the other one does not. The third filter is returned.

## Examples

    TypeFilter.where('audio/*').except('audio/wav')
