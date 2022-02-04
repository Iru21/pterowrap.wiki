# PteroWrap

Wiki listing all the functions and managers **[ WIP ]**

## Basic Usage

```javascript
const { ApplicationInstance } = require("pterowrap")

const url = "https://pterodactyl.app/api/"
const key = "meowmeowmeow"

const client = new ApplicationInstance(url, key)
;(async () => {
    const server = await client.servers.get(5)
    console.log(server.name)
})()ole.log(server.name)
})();
```