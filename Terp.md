A *Terp* (short for "interpreter") is an object that manages the execution of code that cannot be run directly.

# TerpScript

TerpScript is a domain-specific language based on JavaScript arrays. It is JSON-compatible.

There are two fundamental elements of TerpScript:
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

Step Name: `!`  
Evaluates to: `true` or `false`

Parameters:
+ expression to be logically negated

### No-Op

Step Name: _(empty)_  
Evaluates to: `null`

A no-op step does nothing.

### Label

Step Name: `@:`

    ['@:','someLabel']

This is a _label step_, meaning that somewhere else in the script will want to [[jump|Terp#Jump]] to this position.

### Jump

Step Name: `>@`

    ['>@','someLabel']

Jump to a [[label|Terp#Label]].

### If/Then/Else

Step Name: `?` 
Evaluates To: _if any condition is true, and the corresponding clause is a step,
the result of evaluating that step. Otherwise,_ `null`

Parameters:
+ non-block expression
+ "then" step or block
+ _zero or more "else-if" clauses:_
 + non-block expression
 + "then" step or block
+ _(optional)_ final "else" step or block

An example of the simplest form:

    ['?', ['some-expression'], [
      /* steps to run if (some-expression) evaluates to true */
    ]]

### Repeat

Step Name: `?*`  
Evaluates To: `null`

Parameters:
+ expression
+ step or block to repeat
+ _(optional)_: `'after'` or `'before'` to indicate whether the expression should be tested after or before each iteration of the repeat-body. The default is `'before'`.

Example:

    ['?*', ['some-expression'], [
      /* steps to be executed while (some-expression) evaluates to true */
    ]]

## TerpScript Flavors

TerpScript flavors are like contracts which specify rules about the form of the script. Whether or not a script object conforms to a particular flavor can be determined from static analysis.

The two main flavors are:
+ **Jumpless**: The code never uses a `['->','label']` [[jump step|Terp#jump]].
+ **Flat**: The code's steps never contain a block with nested steps inside.

The two flavors can be automatically translated between each other. For example, a jumpless script:

    [
      // if (some-expression), then run these steps
      ['?', ['some-expression'], [
        ['step-1'],
        ['step-2'],
        ['step-3']
      ]],
      ['step-4']
    ]

...could be translated to a flat script that looks something like this:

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
