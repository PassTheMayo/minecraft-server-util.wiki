# Status
Retrieve basic information from a Minecraft server such as MOTD, player count, max players, and the favicon. This is the same method that Minecraft uses internally to get information about servers in the Multiplayer menu of the game. This is a reliable method of getting server info and will work with all servers as long as the correct method is used.

## Ping Methods
There are several protocol changes over the years of Minecraft that require different implementations in order to get the status of the server. All of the methods below are exported from the package as a property (or module if using ESM).

Minecraft Version | `ping()` | `pingFE01FA()` | `pingFE01()` | `pingFE()`
----------------- | -------- | -------------- | ------------ | ----------
1.7.2 - Latest    | **Yes**  | **Yes**        | **Yes**      | Maybe
1.6.1 - 1.6.4     | No       | **Yes**        | **Yes**      | **Yes**
1.4.2 - 1.5.2     | No       | No             | **Yes**      | **Yes**
Beta 1.8 - 1.3.2  | No       | No             | No           | **Yes**

## Example
```js
const util = require('minecraft-server-util');

util.ping('play.hypixel.net')
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.error(error);
    });
```

## API

### `util.ping(host: string, options?: PingOptions): Promise<StatusResponse>`
This is the most recent method of pinging a Minecraft server. It will work with any Java edition server of version 1.7.2 or higher. The first argument is the host of the server as a string which is required. The second argument is the [PingOptions](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#pingoptions) object which is optional. It will return a promise, which resolves to a [StatusResponse](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#statusresponse) object.

### `util.pingFE01FA(host: string, options?: PingOptions): Promise<StatusResponse>`
This is an older version of the status protocol that was used for pinging a Minecraft Java edition server between the versions 1.6.1 and 1.6.4. All newer servers should still work with using this format, but if possible please use the most recent ping format available for the server version you intend to ping. The first argument is the host of the server as a string which is required. The second argument is the [PingOptions](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#pingoptions) object which is optional. It returns a promise which resolves to a [StatusResponse](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#statusresponse) object.

### `util.pingFE01(host: string, options?: PingOptions): Promise<StatusResponse>`
This is an older version of the status protocol that was used for pinging a Minecraft Java edition server between the versions 1.4.2 and 1.5.2. All newer servers should still work with using this format, but if possible please use the most recent ping format available for the server version you intend to ping. The first argument is the host of the server as a string which is required. The second argument is the [PingOptions](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#pingoptions) object which is optional. It returns a promise which resolves to a [StatusResponse](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#statusresponse) object.

### `util.pingFE(host: string, options?: PingOptions): Promise<StatusResponse>`
This is an older version of the status protocol that was used for pinging a Minecraft Java edition server between the versions beta 1.8 and 1.3.2. Some newer version servers were backwards compatible with this format, but not all of them. The first argument is the host of the server as a string which is required. The second argument is the [PingOptions](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#pingoptions) object which is optional. It returns a promise which resolves to a [StatusResponse](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#statusresponse) object.