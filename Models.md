# Models
All of the models are documented here, including options and response models.

## `BaseOptions`

```ts
interface BaseOptions {
    port?: number,
    timeout?: number
}
```

## `StatusOptions`

```ts
interface StatusOptions extends BaseOptions {
    enableSRV?: boolean,
    protocolVersion?: number
}
```

## `BedrockStatusOptions`

```ts
interface BedrockStatusOptions extends BaseOptions {
    clientGUID?: number
}
```

## `QueryOptions`

```ts
interface QueryOptions extends BaseOptions {
    enableSRV?: boolean,
    sessionID?: number
}
```

## `RCONOptions`

```ts
interface RCONOptions extends BaseOptions {
    enableSRV?: boolean,
    password?: string
}
```

## `ScanLANOptions`

```ts
interface ScanLANOptions {
    scanTime?: number
}
```

## `SendVoteOptions`

```ts
interface SendVoteOptions {
    host: string,
    port?: number,
    serviceName: string,
    username: string,
    timestamp?: number,
    uuid?: string,
    timeout?: number,
    token: string
}
```

## `StatusResponse`

```ts
interface StatusResponse {
	host: string,
	port: number,
	srvRecord: {
		host: string,
		port: number
	} | null,
	version: string | null,
	protocolVersion: number | null,
	onlinePlayers: number | null,
	maxPlayers: number | null,
	samplePlayers: SamplePlayer[] | null,
	motd: MOTD | null,
	favicon: Favicon | null,
	modInfo: ModInfo | null,
	rawResponse?: RawStatusResponse | null,
	roundTripLatency: number
}
```

## `BedrockStatusResponse`

```ts
interface BedrockStatusResponse {
	host: string,
	port: number,
	edition: string | null,
	serverGUID: bigint,
	motd: MOTD | null,
	version: string | null,
	protocolVersion: number | null,
	maxPlayers: number | null,
	onlinePlayers: number | null,
	serverID: string | null,
	gameMode: string | null,
	gameModeID: number | null,
	portIPv4: number | null,
	portIPv6: number | null,
	roundTripLatency: number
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
    description: Description,
    roundTripLatency: number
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
    description: Description,
    roundTripLatency: number
}
```

## `ScanLANResponse`

```ts
interface ScanLANResponse {
    servers: ScanLANServer[];
}
```

## `ScanLANServer`

```ts
interface ScanLANServer {
    host: string,
    port: number,
    motd: MOTD
}
```

## `MOTD`

```ts
interface MOTD {
    raw: string,
    clean: string,
    html: string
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