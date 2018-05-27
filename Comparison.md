*File **comparison.js** implements **Comparison** object in **global**.*

***

# Comparison.type( any )
Returns a string indicating the type of the operand.


Results closed to *typeof* operator:

| data | result |
|:-----|:-------|
| undefined, null, NaN | undefined |
| Boolean | boolean |
| Symbol | symbol |

Numbers:

| data | result |
|:-----|:-------|
| Number without `.` | integer |
| Number having `.` | float |
| Infinity, -Infinity | infinite |

Strings:

| data | result |
|:-----|:-------|
| String without `\n` | string |
| String having `\n` | text |

Objects:

| data | result |
|:-----|:-------|
| `[]` | array |
| `{}`, `Object.create(null)` | plain |
| `(function*(){})()` | generator |
| TypedArray, DataView, Buffer | binary |
| Date | date |
| Error | error |
| Map | map |
| Promise | promise |
| RegExp | regexp |
| Set | set |
| WeakSet | weakset |
| WeakMap | weakmap |
| unknown class instance | instance |

Browser specific:

| data | result |
|:-----|:-------|
| Blob, File | blob |
| Element | element |
| EventTarget | eventtarget |

Functions:

| data | result |
|:-----|:-------|
| `() => {}` | arrow |
| `function(){}` | function |
| `function*(){}` | generatorfunction |
| `class{}` | class |

# Comparison.convert( type, data )
Returns data converted to type or undefined on no conversion possible.

    const date = Comparison.convert( "date", { year: 2018, month: 12, day: 25, hours: 12 });

# Comparison.compare( a, b, defaultValue=0 )
Acts as [compareFunction in Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort).

Returns -1, 0, 1, or defaultValue when no comparison possible.

# Comparison.equal( a, b )
Returns a boolean, true if compare( defaultValue=1 ) is 0.

# Comparison.isAsync( any )
Returns a boolean, true when argument is a Promise or an async function or generator.

# Comparison.isEmpty( any )
Returns a boolean, true when argument can be converted to **undefined** type.