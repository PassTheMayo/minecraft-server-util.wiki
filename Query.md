Retrieve more advanced information from a server compared to pinging. This will only work on servers with `enable-query` enabled in the server.properties file.

## Example

```js
const util = require('minecraft-server-util');

util.query('play.hypixel.net', { port: 25565 }) // port is optional
    .then((response) => {
        console.log(response);
    })
    .catch((error) => {
        throw error;
    });
```

## API

### `util.query(host: string, options?: QueryOptions): Promise<BasicQueryResponse>`

Performs a basic query on a Minecraft Java edition server. The server must have `enable-query` turned on for this to work.

Return Type: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[BasicQueryResponse](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#basicqueryresponse)>

#### Arguments

Name    | Type                                                                                          | Notes
------- | --------------------------------------------------------------------------------------------- | -----
host    | string                                                                                        | The host of the server to query
options | [QueryOptions](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#queryoptions) | The options to use when querying

---

### `util.queryFull(host: string, options?: QueryOptions): Promise<FullQueryResponse>`

Performs a full query on a Minecraft Java edition server. The server must have `enable-query` turned on for this to work.

Return Type: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[FullQueryResponse](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#fullqueryresponse)>

#### Arguments

Name    | Type                                                                                          | Notes
------- | --------------------------------------------------------------------------------------------- | -----
host    | string                                                                                        | The host of the server to query
options | [QueryOptions](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#queryoptions) | The options to use when querying