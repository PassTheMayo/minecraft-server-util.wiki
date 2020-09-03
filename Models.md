# Models
All of the models are documented here, including options and response models.

## `PingOptions`

```ts
interface PingOptions {
    port?: number,
    protocolVersion?: number,
    pingTimeout?: number,
    enableSRV?: boolean
}
```

## `QueryOptions`

```ts
interface QueryOptions {
    port?: number,
    queryTimeout?: number,
    enableSRV?: boolean,
    sessionID?: number
}
```

## `RCONOptions`

```ts
interface RCONOptions {
    port?: number,
    password?: string,
    connectTimeout?: number,
    enableSRV?: boolean
}
```

## `StatusResponse`

```ts
interface StatusResponse {
	host: string;
	port: number;
	srvRecord: {
		host: string,
		port: number
	} | null,
	version: string | null;
	protocolVersion: number | null;
	onlinePlayers: number | null;
	maxPlayers: number | null;
	samplePlayers: SamplePlayer[] | null;
	description: Description | null;
	favicon: string | null;
	modInfo: ModInfo | null;
}
```

## `RawStatusResponse`

```ts
interface RawStatusResponse {
	version?: {
		name?: string,
		protocol?: number
	},
	players?: {
		max?: number,
		online?: number,
		sample?: {
			name: string,
			id: string
		}[]
	},
	description?: Chat | string,
	favicon?: string,
	modinfo?: ModInfo
}
```

## `BasicQueryResponse`

```ts
interface BasicQueryResponse {
    host: string,
    port: number,
    srvRecord: SRVRecord | null,
    gameType: string,
    levelName: string,
    onlinePlayers: number,
    maxPlayers: number,
    description: Description
}
```

## `FullQueryResponse`

```ts
interface FullQueryResponse {
    host: string,
    port: number,
    srvRecord: SRVRecord | null,
    gameType: string | null,
    version: string | null,
    software: string | null,
    plugins: string[],
    levelName: string | null,
    onlinePlayers: number | null,
    maxPlayers: number | null,
    players: string[],
    description: Description
}
```

## `SamplePlayer`

```ts
interface SamplePlayer {
	name: string,
	id: string
}
```

## `ModInfo`

```ts
interface ModInfo {
	type: string,
	modList: {
		modid: string,
		version: string
	}[]
}
```

## `Chat`

```ts
interface Chat {
	text?: string,
	bold?: 'true' | 'false',
	italic?: 'true' | 'false',
	underlined?: 'true' | 'false',
	strikethrough?: 'true' | 'false',
	obfuscated?: 'true' | 'false',
	color?: ColorCode | FormatCode,
	extra?: Chat[]
}
```

## `ColorCode: String`

```ts
type ColorCode =
	| 'black'
	| 'dark_blue'
	| 'dark_green'
	| 'dark_aqua'
	| 'dark_red'
	| 'dark_purple'
	| 'gold'
	| 'gray'
	| 'dark_gray'
	| 'blue'
	| 'green'
	| 'aqua'
	| 'red'
	| 'light_purple'
	| 'yellow'
	| 'white';
```

## `FormatCode: String`

```ts
type FormatCode =
	| 'obfuscated'
	| 'bold'
	| 'strikethrough'
	| 'underline'
	| 'italic'
	| 'reset';
```