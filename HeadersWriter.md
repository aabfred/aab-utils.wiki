*File **headerswriter.js** implements **HeadersWriter** class in **global**.*

***Note:*** *As **HeadersWriter** inherits from **HeadersParser**, import [headerparser.js](HeadersParser) before importing **headerswriter.js**.*

***

Quick example:

    const writer = new HeadersWriter({
        "content-type": { parse: [ "keyattrs", ";", "mime" ], cas: "lower" },
        "content-length": { key: "length", parse: "number" },
        "content-encoding": { key: "encodings", parse: [ "list", "," ] },
        "content-language": { key: "languages", parse: [ "list", "," ] },
    });
    ...
    writer.write( headers, {
        mime: "text/plain",
        charset: "iso-8859-15",
        length: 3458,
        encodings: "gzip"
    });

## Common use
### HeadersWriter extends HeadersParser
Read the docs for [HeadersParser](HeadersParser).

Implementation uses **parse** option to bind writer and parser when no **write** option defined. 
### new HeadersWriter( conf )
Entries in conf parameter are treated with **HeadersWriter.prototype.set( name, options )**.

### HeadersParser.prototype.set( name, options={} )
Options specifications differing from **HeadersParser**:
* multi = key on multiple declarations ( as Set-Cookie header )
* write = method to write value

On **HeadersParser**, **multi** may be **true**. On **HeadersWriter**, **multi** has to be a string ( "name" for Set-Cookie header ). This allows you to overwrite header from multi key:

    const writer = new HeadersWriter({
        "set-cookie": { parse: getCookies, write: setCookies, multi: "name", key: cookies }
    });
    ...
    writer.write( headers, { cookies: { name: "SESSID", value: sessid1, Secure: true }});
    writer.write( headers, { cookies: { name: "SESSID", value: sessid2 }});

On the second call, only *value* will be overwritten, keeping *Secure* parameter.


Syntax for **write** is the same as **parse** parameter.

When **write** is a function:
* this is the writer
* arguments are [ value, old ]

### HeadersParser.prototype.write()
This method may be called in two ways:

    writer.write( headers, key, value, replace=false )

or

    writer.write( headers, values, replace=false )

The first one transforms call to:

    writer.write( headers, { [ key ]: value }, replace )


This function returns **headers**.

**Headers** parameter is the object or [Headers](https://developer.mozilla.org/en-US/docs/Web/API/Headers) to alter.

**Values** are written in the syntax of a parsing value *( see **parse()** on [HeadersParser](HeadersParser) )

When **replace** is true, old will be ignored.
On multi, only one declaration may be ignored.


To remove a header, value should be **undefined**, **null**, **NaN**, **Infinity** or **-Infinity**.

ie: `writer.write( headers, { encodings: null })` will remove *content-encoding* from headers.

## Methods for parse parameter
They are identical as HeadersParser ones, prefixed with "_".
Prefix should be ignored when **write** parameter is not a function.

Arguments are identical except that **text** is replaced with **value** and **old**.

In example, **list( set, text )** parsing method will be implemented as **_list( set, value, old )** writing method.

## Further methods & properties
### HeadersWriter.prototype.old( value, old )
Returns a new value completed with old when defined.

### HeadersWriter.prototype.render( value )
Returns a new value that can be quoted or encoded if needed.

### HeadersWriter.prototype.flatten( sep, parts, sort=false )
Merge parts using separator, rendering each element.

Merge may be recursive if sep is an array. When recursive, only deeper level is rendered, and only higher level may be sorted.