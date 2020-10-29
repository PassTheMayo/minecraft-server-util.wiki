Retrieve basic information from a Minecraft server such as MOTD, player count, max players, and the favicon. This is the same method that Minecraft uses internally to get information about servers in the Multiplayer menu of the game. This is a reliable method of getting server info and will work with all servers as long as the correct method is used.

## Status Methods
There are several protocol changes over the years of Minecraft that require different implementations to get the status of the server. All of the methods below are exported from the package as a property.

Minecraft Version | `status()` | `statusFE01FA()` | `statusFE01()` | `statusFE()`
----------------- | -------- | -------------- | ------------ | ----------
1.7.2 - Latest    | **Yes**  | **Yes**        | **Yes**      | Maybe
1.6.1 - 1.6.4     | No       | **Yes**        | **Yes**      | **Yes**
1.4.2 - 1.5.2     | No       | No             | **Yes**      | **Yes**
Beta 1.8 - 1.3.2  | No       | No             | No           | **Yes**

## Example
```js
const util = require('minecraft-server-util');

util.status('play.hypixel.net')
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.error(error);
    });
```

## Response

The following table is a list of properties that exist on the response object. This is 

## API

### `util.status(host: string, options?: StatusOptions): Promise<StatusResponse>`
This is the most recent method of retrieving the status of a Minecraft server. It will work with any Java edition server of version 1.7.2 or higher.

Return Type: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[StatusResponse](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#statusresponse)>

#### Arguments

Name    | Type                                                                                            | Notes
------- | ----------------------------------------------------------------------------------------------- | -----
host    | string                                                                                          | The host of the server
options | [StatusOptions](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#statusoptions) | The options to use when retrieving the status

### `util.statusFE01FA(host: string, options?: StatusOptions): Promise<StatusResponse>`
This is an older version of the status protocol that was used for retrieving the status of a Minecraft Java edition server between the versions 1.6.1 and 1.6.4. All newer servers should still work with using this format, but if possible please use the most recent status format available for the server version you intend to retrieve the status of.

Return Type: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[StatusResponse](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#statusresponse)>

#### Arguments

Name    | Type                                                                                            | Notes
------- | ----------------------------------------------------------------------------------------------- | -----
host    | string                                                                                          | The host of the server
options | [StatusOptions](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#statusoptions) | The options to use when retrieving the status

### `util.statusFE01(host: string, options?: StatusOptions): Promise<StatusResponse>`
This is an older version of the status protocol that was used for retrieving the status of a Minecraft Java edition server between the versions 1.4.2 and 1.5.2. All newer servers should still work with using this format, but if possible please use the most recent status format available for the server version you intend to retrieve the status of.

Return Type: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[StatusResponse](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#statusresponse)>

#### Arguments

Name    | Type                                                                                            | Notes
------- | ----------------------------------------------------------------------------------------------- | -----
host    | string                                                                                          | The host of the server
options | [StatusOptions](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#statusoptions) | The options to use when retrieving the status

### `util.statusFE(host: string, options?: StatusOptions): Promise<StatusResponse>`
This is an older version of the status protocol that was used for retrieving the status of a Minecraft Java edition server between the versions beta 1.8 and 1.3.2. Some newer version servers are still backward compatible with this format, but not all of them.

Return Type: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[StatusResponse](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#statusresponse)>

#### Arguments

Name    | Type                                                                                            | Notes
------- | ----------------------------------------------------------------------------------------------- | -----
host    | string                                                                                          | The host of the server
options | [StatusOptions](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#statusoptions) | The options to use when retrieving the status