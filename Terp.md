Require Path: `Terp`

A *Terp* (short for "interpreter") is an object that manages the execution of code that cannot be run directly.

# SquareScript

SquareScript is a domain-specific language based on JavaScript arrays. It is JSON-compatible.

There are two fundamental elements of SquareScript:
+ *Step*: An array where the first element is a string (the instruction name of the step), followed by zero or more parameter values, each of which are one of the following:
 + string
 + numbers
 + boolean
 + `null`
 + Step
 + Block
+ *Block*: An array of steps. May be empty. If used as an expression, always evaluates to `null`.

You can tell the difference between a step or a block using:

    if (typeof stepOrBlock[0] === 'string') {
      // it's a step
    }
    else {
      // it's a block
    }

## Universal Step Types

These are always available.

### Logical Not

Step Name: `'!'`  
Evaluates to: `true` or `false`

Parameters:
+ expression to be logically negated

### No-Op

Step Name: `''` _(empty)_  
Evaluates to: `null`

A no-op step does nothing.

### Label

Step Name: `'<@>'`

Parameters:
+ label: can be a string, a number, or a scoped value reference.

Defines an identifier for this position in the script, so that execution can [[jump|Terp#Jump]] to this position from elsewhere.

### Jump

Step Name: `'->@'`

    ['->@','someLabel']

Jump to a [[label|Terp#Label]].

### If/Then/Else

Step Name: `'?'`  
Evaluates To: _if any condition is true, and the corresponding clause is a step,
the result of evaluating that step. Otherwise,_ `null`

Parameters:
+ _primary "if" clause:_
 + non-block expression
 + "then" step or block
+ _(optional, repeated) "else-if" clause(s):_
 + non-block expression
 + "then" step or block
+ _(optional) final "else" clause:_
 + "else" step or block

An example of the simplest form:

    ['?', ['some-expression'], [
      /* steps to run if (some-expression) evaluates to true */
    ]]

### Repeat

Step Name: `'?*'`  
Evaluates To: `null`

Parameters:
+ expression
+ step or block to repeat
+ _(optional)_: `'after'` or `'before'` to indicate whether the expression should be tested after or before each iteration of the repeat-body. The default is `'before'`.

Example:

    ['?*', ['some-expression'], [
      /* steps to be executed while (some-expression) evaluates to true */
    ]]

### Scope

Step Name: `'< >'`  
Evaluates to: `null`

Parameters:
+ _one or more of_:
  + name string

A scope defines one or more named values that exist until either the end of the block, or a `</>` end scope step within the same block. These values can be referred to by using their name as a step name.

An inner scope can hide the names in an outer block.

For example:

    [
      ['< >', 'A'],
      ['set', ['A'], 10],
      [
        ['< >', 'A', 'B', 'C'],
        ['set', ['A'], 3],
        ['set', ['B'], 4],
        ['set', ['C'], 5],
        ['output', ['A']] // output: 3
      ],
      ['output', ['A']] // output: 10
    ]

### Import to Scope

Step Name: `'<^>'`

Parameters:
+ string: scoped value name
+ _(optional)_ external import identifier, if it is different from the scoped value name

Import to Scope steps must only appear immediately after a Scope step, and the scoped value name must be present in that previous step.

The external import identifier is almost always a string, with one exception: if it is of the form `['outerName']`, then the value is imported from the outer scope (it must exist there, or it is a syntax error), not from a completely external source. This is useful in the event that you want to make a local copy of an outer scope variable, i.e. one with both the same name and the same value as the outer scope variable, but that you can also replace without also clobbering the one in the outer scope.

    ['< >', 'a'],
    ['set', 'a', 10],
    ['< >', 'a'],
    ['<^>', 'a', ['a']],
    ['output', ['a']], // output: 10
    ['set', ['a'], 5000],
    ['output', ['a']], // output: 5000
    ['</>'],
    ['output', ['a']], // output: 10

### End Scope

Step Name: `'</>'`  
Evaluates to: `null`

Parameters: _(none)_

All scopes are usually removed at the end of the block that the `< >` step was defined in. You can use this step instead to force the end of one or more scopes.

For example (as equivalent to the example in "Scope"):

    [
      ['< >', 'A'],
      ['set', ['A'], 10],
      ['< >', 'A', 'B', 'C'],
      ['set', ['A'], 3],
      ['set', ['B'], 4],
      ['set', ['C'], 5],
      ['output', ['A']] // output: 3
      ['</>'],
      ['output', ['A']] // output: 10
      ['</>'],
    }

### Member/Element

Step Name: `'.[]'`

Parameters:
+ The object to access. Often a Scoped Value
+ The name or index.

`['.[]', ['a'], 'field']` represents something like `a.field` in the original syntax.

"Something like," in part because the exact original syntax may be different, but also because it is appropriate for `.[]` to be used for multiple kinds of member/element access, as long as it is unambiguous in practice. For example, in C syntax, `a->field` is used instead of `a.field` when `a` is a pointer type, so you might think there should be a specialized step for `->` too. But since `a.field` is always invalid for a pointer type, there is no ambiguity in using `.[]` to cover both cases.

Similarly, a C "array-like" access (`arr[0]` or `arr[elementIndex]`) can always be automatically differentiated from a "field-like" access (`a.field`, `a->field`) by examining what the indexer is: it will always be a string for "field-like" access, and never a string for "array-like" (i.e. `a["string"]` isn't valid C<sup>[1]</sup>).

It varies from language to language. For example in Lua, `a.field` and `a["field"]` are exactly equivalent, but in C# they mean completely different things.

<sub><sup>[1]</sup> The closest you might see is something like `a['c']`, but in that case what the compiler sees is actually `a[99]` -- in C, a single-quoted "char" literal like `'c'` is essentially just another way to describe an integer, like `30` or `0xFF`.</sub>

### Function Call

Step Name: `'c()'`  
Evaluates to: _(the return value, or_ `null` _if is a "void" function)_

Parameters:
+ the function to call
+ parameter(s)

Some languages may require specialized variants. For example in Lua, `a.b()` is different from `a:b()` (the method call syntax), so these could (for example) translate to:

    ['c()', ['.[]', ['a'], 'b']]

...and:

    [':c()', ['.[]', ['a'], 'b']]`

...respectively (where `':c()'` would be a **non-standard** step type, specifically for Lua method calls).

Having said that, even in languages where there are multiple kinds of "callable", it is appropriate to use `c()` for any kind of call, so long as it can always be unambiguously deduced in practice.

### The Discardotron

Step Name: `'...!'`  
Evaluates to: _(Whatever the final parameter evaluates to)_

Similar to the "comma operator" in C, this step evaluates each parameter, discarding each value until the last one, and then this final value is the overall result of the step.

This is rarely useful, but one possible use-case is self-contained imports:

    ['...!', ['< >','imported.thing'], ['<^>','imported.thing'], ['imported.thing']]

Here the "scope" steps are being used as expressions instead of block steps as they usually are, but this is technically valid. In any actual situation where you might want to use this, it seems like it would make more sense to bubble the import up to a containing block, but still, maybe this is a helpful starting point.

### Stack Push

Step Name: `'push'`  
Evaluates to: `null`

Parameters:
+ value(s) to push

Pushes a single value onto the stack.

### Stack Pop

Step Name: `'pop'`  
Evaluate to: (the popped value)

Parameters: (none)

Pops a single value from the stack.

## Universal Macros

Macros are steps that can be automatically expanded to other steps.

### Scoped Stack Pop Macro

Macro Step Name: `'<pop>'`  
Evaluates to: `null`

Parameters:
+ The names of the popped values in the new scope.

Similar to `'< >'` except the values are pulled from the stack, with the rightmost value taken from the top.

For example, this:

    [
      ['<pop>', 'a','b','c'],
    ]

...gets expanded to:

    [
      ['< >', 'a','b','c'],
      ['set', 'c', ['pop']],
      ['set', 'b', ['pop']],
      ['set', 'a', ['pop']],
    ]

Scoped stack operations are useful if you want to do pretty much anything more complex than popping the top value.

For example, to duplicate the top value:

    ['<pop>','top'],
    ['push', ['top'], ['top']],
    ['</>'],

To re-insert the top value five places down:

    ['<pop>','-5','-4','-3','-2','-1'],
    ['push',['-1'],['-5'],['-4'],['-3'],['-2']],
    ['</>'],

Or simply to get the order of operands right in a non-commutative operation:

    ['<pop>', 'left', 'right'],
    ['push', ['/', ['left'], ['right']]],
    ['</>'],

As step parameters are always evaluated left-to-right, if the stack-pop is the right operand with the left operand below, `['/', ['pop'], ['pop']]` would end up as `(right / left)`.

In fact, this is such a useful use-case, there is a second macro just for this.

### Left/Right Pop Macro

Macro Step Name: `...LR`  

Parameter:
+ step to run in context where `['left']` and `['right']` are defined

This macro is a specialization of the Scoped Pop Stack that pops the rightmost two values from the stack, calls them "left" and "right", and executes the given operation in this context.

This:

    ['...LR', ['/', ['left'], ['right']]]

...is expanded to:

    ['...!', ['<pop>','left','right'], ['/', ['left'], ['right']]]

## SquareScript Flavors

SquareScript flavors are like contracts which specify rules about the form of the script. Whether or not a script object conforms to a particular flavor can be determined from static analysis.

The two main flavors are:
+ **Jumpless**: The code never uses a `['->','label']` [[jump step|Terp#jump]].
+ **Flat**: Only one, top-level block can appear in the code.

The two flavors can be automatically translated between each other. For example, a jumpless squipt:

    [
      // if (some-expression), then run these steps
      ['?', ['some-expression'], [
        ['step-1'],
        ['step-2'],
        ['step-3']
      ]],
      ['step-4']
    ]

...could be translated to a flat squipt that looks something like this:

    [
      // if NOT (some-expression), then jump to __label1
      ['?', ['!',['some-expression']], ['->','__label1']],
      ['step-1'],
      ['step-2'],
      ['step-3'],
      ['@','__label1'],
      ['step-4']
    ]

...or vice-versa. `__label1` here means an automatically-generated label that is guaranteed not to conflict with any other existing label in the script, so it may not be exactly that.

## SquareScript Functions

### `Terp.squipt(source [, isOnlyReference])`
Returns a SquareScript in normalized form for `source`, which may be:
+ an Array
+ a JSON-encoded string where the top-level value is an Array
+ an object with a `.toJSON()` method that returns an Array

The return value is always **frozen**, meaning it cannot be modified. If `source` is an Array and there is no other reference to it, you can pass `true` for the optional second parameter to indicate that it's OK to freeze and return this same object instead of making a copy of it.

For example, if you call:

    var script = Terp.squipt([ ['step-1'], ['step-2'] ]);

...it would be appropriate to pass `true` for the second parameter here, because the array only exists here, as a function parameter, and no other reference to it lives on in the calling code after the function call.

On the other hand, in this case:

    var source = [ ['step-1'], ['step-2'] ];
    var script = Terp.squipt(source);
    // "source" continues to exist

...there is still a reference to the source array held in the `source` variable, so it would not be appropriate to pass `true` for the second parameter of `Terp.squipt()`.

### `Terp.squipt.stringify(source)`
Similar to `Terp.squipt()` except it returns a JSON-encoded string version of `source`.

This is generally similar to `JSON.stringify(source)` except that `source` must be a valid SquareScript, and the result has specialized whitespace rules intended to make it a bit more human-readable, for debugging purposes.

For example, `Terp.squipt.stringify()` will output this:

    ['?', ['some-expression'], [
      ['step-1'],
      ['step-2'],
      ['step-3']
    ]]

...where `JSON.stringify()` will either output this:

    ['?',['some-expression'],[['step-1'],['step-2'],['step-3']]]

...or (depending on the 3rd parameter to `JSON.stringify()`), something like this:

    [
      '?',
      [
        'some-expression',
      ],
      [
        [
          'step-1'
        ],
        [
          'step-2'
        ],
        [
          'step-3'
        ]
      ]
    ]

### `Terp.squipt.flat(source)`
Similar to `Terp.squipt()` except the resulting document is *flattened*, meaning that there is only one block that contains a linear series of steps, with all conditional blocks and loop blocks translated to label-jumps, and any `< >` scope that would normally expire at the end of its enclosing block instead given an explicit `</>` end-of-scope marker.

The top-level of the result is guaranteed to be a block, even if it only contains one step, and all scopes will be given end-of-scope markers, even ones at the top level.

### `Terp.squipt.jumpless(source)`
Similar to `Terp.squipt()` except the resulting document is guaranteed to contain no jump labels, which will be converted to conditional blocks and loop blocks. End-of-scope markers may also be removed in cases where they now seem redundant.

# SquareScript Transcriber

A Transcriber is a helper object for building up complex SquareScript documents programmatically.

If you extend this to create a specialized Transcriber type, be sure to set the `.constructor` value on the prototype. This is used by existing methods to spawn additional, context-specific transcriber objects for handling parts of the document.

## Transcriber Functions

### `transcriber.step(stepName [, ...])`
Add a step with the given name and parameters.

Returns the transcriber object.

### `transcriber.literal(value)`
Get a Transcribed Value Object for the given `value`, which must be a string, number, boolean or `null`.

### `transcriber.scoped(name [, forceNew])`
Get a Transcribed Value Object for a value that only exists in the current scope, with the given name.

If a value with this name already exists in the current scope, the existing value object will be returned unless the optional `forceNew` argument is specified and `true`, in which case a new scope will be created.

### `transcriber.scopedImport(externalLocation [, localAlias])`
Get a Scoped Value representing an import from an external location, which is always represented by a string.

The optional `localAlias` string can be used to give a "short name" that local code will use to refer to this import, otherwise 

## Transcribed Value Methods

### `value.op(symbol [, rightHandSide])`
Get a new value object that represents an operation on this value object. `symbol` is a string containing the operator. If this is a binary operation like `a + b`, then the `rightHandSide` parameter should be specified (to define `b`, in this case). `rightHandSide` should only be omitted if this is a unary operation, like `-a`.

### `value.member(name)`
Get a new value object that represents a member access (`.[]` expression step) on this value.

`transcriber.scopedValue('a').member('field')` is the equivalent of something like `a.field` or `a["field"]`, depending on the original syntax.

### `value.call( [...] )`
Get a new value object that represents calling this value as a function, with the given parameters, which may be literal values like `true` or `10`, or other value objects.

### `value.callMember(memberName [, ...])`
Same as `.member(memberName).call(...)`.