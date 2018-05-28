*File **comparison.js** implements **Comparison** object in **global**.*

***

# Common use
## Comparison.type( any )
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
| `( function*(){} )()` and `( async function*(){} )()` | generator |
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

Functions *( optionally async )*:

| data | result |
|:-----|:-------|
| `() => {}` | arrow |
| `function(){}` | function |
| `function*(){}` | generatorfunction |
| `class{}` | class |

## Comparison.convert( type, data )
Returns data converted to type or undefined when not converd.

    const date = Comparison.convert( "date", { year: 2018, month: 12, day: 25, hours: 12 });

## Comparison.compare( a, b, defaultValue=0 )
Acts as [compareFunction in Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort).

Returns -1, 0, 1, or defaultValue when no comparison possible.

## Comparison.equal( a, b )
Returns a boolean, true if **compare( defaultValue=1 )** is 0.

## Comparison.isAsync( any )
Returns a boolean, true when argument is:
* Promise
* AsyncGenerator: `( async function*(){} )()`
* AsyncGeneratorFunction: `async function*(){}`
* AsyncFunction: `async function(){}` or `async () => {}`

## Comparison.isEmpty( any )
Returns a boolean, true when argument can be converted to **undefined** type.

# Utils
## Comparison.string2binary( binstring )
Converts binary string to Uint16Array.

## Comparison.binary2string( TypedArray )
Converts TypedArray to string.

## Comparison.keys( object, options={} )
* No options: returns sorted property names & symbols
* `options={ nosymbols: true }`: returns sorted property names
* `options={ visible: true }`: returns sorted keys

## Comparison.plain( object, options={} )
Returns a flatten object assigning all prototypes properties.

Available options *( in addition with keys() options )*:
* **proto**: if defined, stops inspection on proto
* **noundefined**: when value is undefined, ignore property
* **nomethods**: on method, ignore property

Example:

    const a = { a: 1 },
          b = Object.create( a );
    b.b = 2;
    const c = Comparison.plain( b );

Then **c** will be: `{ a: 1, b: 2 }`

## Comparison.entries( object, options={} )
Returns a pairs array from **Comparison.plain()**.

## Comparison.properties( object, options={} )
Returns a Comparison.keys() array from **Comparison.plain()**.

# Further methods & properties
## Comparison.define( class, options={} )
Add new class to **Comparison**. Returns true if class is not already defined.

Value for **Comparison.type()** will be class name to lower case.


Available options:
* **priority**: index in **Comparison.PRIORITY**. *Default is before **instance** type*
* **precedence**: index in **Comparison.PRECEDENCE**. *Default is before **instance** type*
* **convert**: object of converters where key is source type of data to convert, and value is `data => result | undefined`
* **compare**: function comparing 2 instances of declared class, as `( a, b ) => -1 | 0 | 1 | undefined`
* **empty**: converter to **undefined** type, as `data => null | undefined`

## Comparison.NULL
Array of values for **undefined** type.

## Comparison.CLASSES
Array of classes for **Comparison.type()**.

## Comparison.PRIORITY
Array of types to define a value on **Comparison.compare()** when no comparison possible and types differs.

## Comparison.PRECECENCE
Array of types to define type precedence to reorder **Comparison.compare()** arguments.

For example, `compare( [1,2], new Set([2,1]) )` would not be equal with `compare( new Set([2,1]), [1,2] )` without precedence since second argument is converted to first type.

## Comparison.SYMBOLS
Object for symbols having an internal meaning.

## Comparison.CONVERT
Object tree of converters having 2 levels *( key1 destination type, key2 is source type )*.

## Comparison.COMPARE
Object of comparators *( key is type )*.

