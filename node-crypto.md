Improves [crypto.getRandomValues()](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues) in **global**.

    require("node/crypto");
    const array = new Uint32Array(10);
    crypto.getRandomValues(array);