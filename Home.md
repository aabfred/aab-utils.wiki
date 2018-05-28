# API
## Use
Install:
`npm install aab-utils`

Common use:
`require("headersparser");`

ES6 use:
`import "headersparser";`

HTML use:
`<script>window.global=window</script><script src="/ANY/headersparser"/>`
### global edit
As this module implements features directly to **global**, you should declare it in browser before loading libraries.

On window context:
`window.global = window;`

On worker context:
`self.global = self;`

## Hybrid
* [headersparser](HeadersParser)
* [headerswriter](HeadersWriter)
* [comparison](Comparison)

## NodeJS
* [node](node)
* [node/dom](node-dom)
* [node/crypto](node-crypto)