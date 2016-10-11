Require Path: `'TypeFilter'`

# Creating a TypeFilter
+ `TypeFilter.where([string] [, object])`  
The string is taken as a type name, and the object is interpreted as a [[type parameters filter object|TypeFilter#parameters-object]]. Any parameters included in the string get added to this, too.  
If the category or subtype is `*`, this means match any.  
If the string is not specified, this is the same as `'*/*'`.
+ `TypeFilter.where(string1, string2 [, object])`  
Equivalent to `TypeFilter.where(string1 + '/' + string2 [, object])`.
+ `TypeFilter.where(RegExp [, RegExp] [, object])`  
Similar to `(string, string [, object])` except using regular expressions to match the category and subtype  
**Note:** unlike with strings, even when there is a single regular expression, it is only used the match the `'category/subtype'` part, **not** the type parameters -- the [[object|TypeFilter#parameters-object]] must be specified for those
+ `TypeFilter.where(string, RegExp [, object])`, `TypeFilter.where(RegExp, string [, object])`  
Same as `(RegExp, RegExp [, object])` with the strings representing an exact match (or `'*'` for "any").
+ `TypeFilter.where(true)`  
A filter that matches anything.  
Same as `'*/*'`, or no parameters at all).
+ `TypeFilter.where(false)`  
A filter that matches nothing.  
This may be useful if you want a starting point to build up a filter iteratively using the `.or()` method.
+ `TypeFilter.where(TypeFilter)`  
An existing TypeFilter object just gets returned as itself.
+ `TypeFilter.except(...)`  
The same as `TypeFilter.where(true).except(...)`

## Parameters Object
A TypeFilter parameters object has ordinary string keys for parameter names (these should *not* be percent-encoded) and the value one of:
+ a string: parameter must have this exact value
+ a regular expression: parameter value must match this, using `.test()`
+ `true`: parameter must be present
+ `false`: parameter must not be present

Any parameters not named explicitly in the parameters object are ignored by the filter.

## Methods
+ `.or(...)`: the parameter(s) are passed to `TypeFilter.where()` to create another TypeFilter, which is then combined with this current filter, to create a third filter which passes if *either* this or the other one passes. The third filter is returned.
+ `.where(...)`: the parameter(s) are passed to TypeFilter.where() to create another TypeFilter, which is then combined with this current filter, to create a third filter which passes if *both* this and the other one passes. The third filter is returned.
+ `.except(...)`: the parameter(s) are passed to TypeFilter.where() to create another TypeFilter, which is then combined with this current filter, to create a third filter which passes if this filter does pass but the other one does not. The third filter is returned.
+ `.accepts(typeString [, parameters])`  
`.accepts(category, subtype [, parameters])`  
Returns `true` or `false` for whether the filter accepts the specified type.

## Examples

For any known audio format except WAV:

    TypeFilter.where('audio/*').except('audio/wav')

If you are only interested in the "header" chunk, not any other chunks:

    TypeFilter.where('chunk/*, {which: 'header'});
