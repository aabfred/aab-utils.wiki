Improvements in **global**:
* TextDecoder, TextEncoder *( from util )*
* [atob](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/atob), [btoa](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/btoa)

Example:

    require("node");
    const encoded = btoa("Hello, world");
    const decoded = atob(encoded);