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

### Label

Step Name: `@`

    ['@','someLabel']

This is a _label step_, meaning that somewhere else in the script will want to [[jump|Terp#Jump]] to this position.

### Jump

Step Name: `->`

    ['->','someLabel']

Jump to a [[label|Terp#Label]].

### If/Then/Else

Step Name: `?`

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
