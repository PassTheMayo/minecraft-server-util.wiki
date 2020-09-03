Perform remote console commands from an API. The `enable-rcon` property has to be set to `true` within the server.properties file and the RCON password in the settings has to match the password provided.

## Example

```js
const util = require('minecraft-server-util');

const client = new util.RCON('play.hypixel.net', { port: 25575, password: 'abc123' });

client.on('output', (message) => {
    console.log(message);
});

client.connect()
    .then(async () => {
        await client.run('list');

        client.close();
    })
    .catch((error) => {
        console.error(error);
    });
```

## API

### `new util.RCON(host: string, options?: RCONOptions): RCON`

Creates a new RCON instance used for connecting and running commands on the server. Please refer to the example. The first argument is the host as a string that is required. The second argument is the options as an [RCONOptions](https://github.com/PassTheMayo/Minecraft-Ping/wiki/Models#rconoptions) object which is optional. The return type should be an instance of the `RCON` class used for connecting and running commands.

### `RCON#connect(): Promise<void>`

Connects to the server and sends the specified authentication data. This must be called and be successful before any commands can be executed on the server's behalf.

### `RCON#on(event: string, listener: (...args) => void): void`

This is used for retrieving events from the RCON client. A list of acceptable event names is listed below. The first argument is the event name as a string that is required. The second argument is the callback function which is required. The return type is void.

### `RCON#run(command: string): Promise<void>`

This is the method used for executing commands on the server after the RCON client has successfully authenticated using `RCON#connect()`. After a command is run, the output will be emitted as an event of the name `output`. The list of all the event names is below. The first argument is the command as a string that is required. The return type is a promise which resolves to void.

## Events

### `client.on('output', (message: string) => void);`

This event is emitted from the client whenever the server sends back output from a command that is executed using `RCON#run()`. The first argument in the callback is the message as a string.