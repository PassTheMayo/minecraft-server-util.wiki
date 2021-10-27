The Description is a class that holds the MOTD for a Minecraft server whenever you retrieve the status of it. It contains utility methods for easily converting between different formats.

The description can be accessed by using the `response.description` property on the response whenever you retrieve the status or query a server.

## API

### `new util.Description(descriptionText: string): Description`

Creates a new Description class from the provided MOTD text.

Return Type: Instance of [Description](https://github.com/PassTheMayo/minecraft-server-util/wiki/Description)

#### Arguments

Name            | Type   | Notes
--------------- | ------ | -----
descriptionText | string | The MOTD text encoded with `§` characters

### `Description#toString(): string`

Returns the description text as a string, encoded with `§` characters to represent [formatting codes](https://minecraft.gamepedia.com/Formatting_codes).

Return Type: string

#### Arguments

Name | Type | Notes
---- | ---- | -----
\-   | -    | -

### `Description#toRaw(): string`

Returns the description text as a string, with all of the [formatting codes](https://minecraft.gamepedia.com/Formatting_codes) removed.

Return Type: string

#### Arguments

Name | Type | Notes
---- | ---- | -----
\-   | -    | -

### `Description#toANSI(): string`

Replaces all of the formatting characters with ANSI escape codes. This is helpful for printing formatted descriptions within an ANSI compliant terminal.

Return Type: string

#### Arguments

Name | Type | Notes
---- | ---- | -----
\-   | -    | -

### `Description#toHTML(): string`

Returns the description as an HTML string with the proper styling to embed within a website. Obfuscated (magic) formatting is the only edge case. Obfuscated formatting is a `<span>` element with the class `minecraft-formatting-obfuscated`. To make this work, implement your own JavaScript method that updates the content of this tag or its children's content with random ASCII characters.

Return Type: string

#### Arguments

Name | Type | Notes
---- | ---- | -----
\-   | -    | -