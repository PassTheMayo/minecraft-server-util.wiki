This favicon class is a helper for converting the icon of a Minecraft server into various formats. It has support for getting the raw favicon data, converting it to a buffer, and writing the icon to a PNG file. You can read more about the methods below.

## API

### `Favicon#toString(): string`
Returns the raw data of the favicon as a string. This is useful for embedding the image within a webpage since most browsers support data URIs.

Return Type: string

### `Favicon#toBuffer(): Buffer`
Converts the data within the favicon into a Buffer.

Return Type: [Buffer](https://nodejs.org/api/buffer.html)

### `Favicon#writeToFile(path: string): Promise<void>`
Writes the favicon to a PNG file. Make sure to use an absolute path to avoid writing to the wrong location. This method returns a Promise which resolves when the file finishes writing.

Return Type: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)&lt;void&gt;