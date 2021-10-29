These vote method below is for sending Votifier votes to a server. This is typically for testing whether Votifier rewards are working, or implementation within a Minecraft server listing site. The documentation is fairly simple, you just need to have the token of the server, which is configured within the plugin config of Votifier.

## API

### `util.sendVote(options: SendVoteOptions): Promise<void>`
This method will send a Votifier vote to the server using the options. You will need to obtain the Votifier token to authenticate when sending the vote. The player's UUID is strongly recommended but not required in the options object. This method will return a Promise that resolves when the vote was successfully sent, and rejected if the server rejects the vote request. No data is returned when the Promise is resolved.

Return Type: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)&lt;void&gt;

#### Arguments

Name    | Type                                                                                                | Notes
------- | --------------------------------------------------------------------------------------------------- | -----
options | [SendVoteOptions](https://github.com/PassTheMayo/minecraft-server-util/wiki/Models#sendvoteoptions) | The options to use when sending the vote