Require Path: `'TypeDescriptor'`

## Creating a TypeDescriptor

### `new TypeDescriptor( descriptorString [, parametersObject] )`

`descriptorString` must at least include the `'category/subtype'` part. If it also has any `name=value` parameters after that, these will be extracted, percent-decoded and added to the TypeDescriptor's `.parameters` object.

All properties set on `parametersObject` will also be extracted, and have their values converted to strings. Do not percent-encode values set on `parametersObject` as they will not be decoded at this point, and so will end up double-encoded when the full descriptor string is reconstructed later.

If the same parameter happens to be set in both `descriptorString` and `parametersObject`, the value in `parametersObject` will take priority. If the same parameter appears more than once in `descriptorString`, only the final value will be used.

## Properties

For a descriptor representing type `'category/subtype; param1=value1; param2=value2'`:
+ `.name`: `'category/subtype'`
+ `.category`: `'category'`
+ `.subtype`: `'subtype'`
+ `.parameters`: `{param1:"value1", param2:"value2"}`

## Methods

### `.toString()`

Returns the full type descriptor string, with parameters percent-encoded as necessary.

### `.test( other )`

Returns `true` if the other type descriptor:
+ has the same name (category and subtype) as this one, and
+ for every parameter that this one has, has a parameter with the same name and value

...or `false`, if not.

If the other descriptor includes parameters that this one does not have, they are ignored. This means, if we have two descriptors `a` and `b`, this:

    if (a.test(b) === true && b.test(a) === false) ...

...is not a contradiction -- `b` might have parameters that `a` does not.

Instead of passing another TypeDescriptor object, you can also pass the same arguments as in `new TypeDescriptor(...)` to describe the `other` type to test.

### Descriptor-as-Filter Methods

There are some additional TypeDescriptor methods that mirror the ones on a [[TypeDescriptor.Filter object|TypeDescriptor#filters]] (see below), with the intended aim that a descriptor can be used interchangeably with a filter.

These methods essentially convert the descriptor to a filter, then call the equivalent method on that filter and return the result.

`filterOrDescriptor` may be a descriptor object, a filter object, the arguments for creating a descriptor, or the arguments for creating a filter.

+ `.or( filterOrDescriptor )`
+ `.filter( filterOrDescriptor )`
+ `.except( filterOrDescriptor )`
+ `.count( number )`
+ `.reset()`

# Filters
The **type filter** is a similar concept to the type descriptor, but it describes a range of types, instead of a specific one.

## Creating a Filter
Unlike type descriptors, you do not call a `new` constructor directly in order to get a filter object.
### `TypeDescriptor.filter([namePattern] [, parameterPatterns])`
+ `namePattern`: a regular expression or string to match against the `'category/subtype'` part  
If `namePattern` is a string, `*` can be used as a wildcard. For example `'audio/*'` for any type in the `audio` category.  
If `namePattern` is not specified, it is taken to be `'*/*'`.
+ `parameterPatterns:` an object where each key is a parameter name and each value can be:
  + a string: match this exact value
  + a regular expression: test that this matches against the value
  + `true`: the parameter must be present (but can have any value)
  + `false`: the parameter must not be present at all
### `TypeDescriptor.except(...)`  
Takes the same parameters as `TypeDescriptor.filter(...)` but returns a filter that matches every type except the ones that `.filter(...)` would match on.

## Special Filters
+ `TypeDescriptor.any`: Matches any type.
+ `TypeDescriptor.none`: Never matches any type.

## Methods

For `.filter()`, `.except()` and `.or()`, you can also pass the same arguments as `TypeDescriptor.filter(...)` to describe the `other` filter, instead of having to create one explicitly.

Similarly for `.test()` you can pass the same arguments as `new TypeDescriptor(...)` instead of an existing descriptor object.

### `.test(descriptor)`  
Returns `true` or `false` indicating whether this filter accepts the specified type.

### `.filter(other)`
Creates a new filter which matches successfully if **both** this filter and the `other` filter match a type.

### `.except(other)`
Creates a new filter which matches successfully if this filter matches, but the `other` filter does not.

### `.or(other)`
Creates a new filter which matches successfully if **either** this filter or the `other` filter matches.

### `.count(number)`
Creates a filter similar to this one except that it will only match successfully the given `number` of times, and then always fails. In order to reset the counter, use `.reset()`.

### `.reset()`
Returns a filter where the `.count()` is reset. If there was no `.count()`, returns itself.

## Examples

For any known audio format except WAV:

    TypeFilter.where('audio/*').except('audio/wav')

If you are only interested in the "header" chunk, not any other chunks:

    TypeFilter.where('chunk/*, {which: 'header'});
