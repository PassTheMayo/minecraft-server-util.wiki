Scan on LAN is a feature added to Minecraft to be able to join local singleplayer games on the same network. This module has support for scanning for games on the same network, then `status()` can be used to get more information on the game.

## Example
```js
const util = require('minecraft-server-util');

util.scanLAN()
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.error(error);
    });
```

## API

### `util.scanLAN(options?: ScanLANOptions): Promise<ScanLANResponse>`
This method scans for all singleplayer games exposed on the network during the specified time. This method will take a while to execute because other singleplayer games will need to broadcast at least once to be discovered, which is done on intervals.

Return Type: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[ScanLANResponse](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#scanlanresponse)>

#### Arguments

Name    | Type                                                                                            | Notes
------- | ----------------------------------------------------------------------------------------------- | -----
options | [ScanLANOptions](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#scanlanoptions) | The options to use when scanning