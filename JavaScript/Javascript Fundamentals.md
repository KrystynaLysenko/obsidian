**Javascript timeline**
![[javascript_timeline.svg]]

- semicolon in the end of the js is sentence is required in rare cases, but good practice is ti use it after each statement
- single line comments start with `//`
- multi line comments start with `/*` and end with `*/`
- You can also use this syntax to comment something out in the middle of a line of code:

```
console.log(/*IGNORED!*/ 5);  // Still just prints 5 
```
## Data Types
1. ==Number==: Any number, including *decimals*
2. ==BigInt==: Any number. greater than **253-1** or less than **-(253-1)**, with `n` appended to a number
3. ==String==: Any grouping of characters on your keyboard, surrounded by *single* or *double* quotes, tho **single** quotes are preferred.
4. ==Boolean==: This data type only has two values - `true` or `false` (no quotes).
5. ==Null==: Represents absence of a value, represented by a keyword `null`.
6. ==Undefined==: denoted by `undefined` keyword, also represents absence of a value, but has different use than `null`. Means that given value does not exist.
7. ==Symbol==: Symbols are identifiers, useful in more *complex*coding.
8. ==Object==: Collections of related data.

First *seven* are considered **primitive** data types.
We can concatenate strings with `+`. Also we can add numbers to strings, without converting the number.

Every data type has access to specific **properties** passed down to each instance.