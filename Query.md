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

Performs a basic query on a Minecraft Java edition server. The server must have `enable-query` turned on for this to work. The first argument is the host as a string which is required. The second argument is the options object as [QueryOptions](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#fullqueryresponse) which is optional. The return type is a promise which resolves to a [BasicQueryResponse](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#basicqueryresponse).

### `util.queryFull(host: string, options?: QueryOptions): Promise<FullQueryResponse>`

Performs a full query on a Minecraft Java edition server. The server must have `enable-query` turned on for this to work. The first argument is the host as a string which is required. The second argument is the options object as [QueryOptions](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#fullqueryresponse) which is optional. The return type is a promise which resolves to a [FullQueryResponse](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#fullqueryresponse).