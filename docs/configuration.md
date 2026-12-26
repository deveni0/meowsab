# Configuration

`new Client(config)` parses the config with a zod schema, so a key that is not in the schema is dropped silently, and a key with the wrong type throws at construction.

[Back to the README](../README.md)

| key | default | meaning |
|---|---|---|
| `plugsdir` | none | folder the plugin manager watches and loads |
| `prefix` | `[]` | string or array of strings. Empty means commands run with no prefix |
| `library` | none | `[baileys]`, the Baileys module. The socket, the message parser and the session adapters read it from `library[0]` |
| `session_storage.type` | `"json"` | `"json"`, `"sqlite"` or `"redis"` |
| `session_storage.path` | `"./session"` | folder (json, sqlite) or keyspace base (redis) |
| `socket` | `1` | a preset number, or an object merged over preset 1 |
| `settings.no_message_baileys` | `true` | skip messages sent by another Baileys bot (ids starting `BAE5` or `3EB0`) |
| `settings.from_me` | `false` | skip messages you sent yourself |
| `settings.private_mode` | `false` | only handle messages you sent |
| `settings.message_owner_only` | `false` | only owners' messages |
| `settings.message_group_only` | `false` | only group messages, owners exempt |
| `login.method` | `"qr"` | `"qr"` or `"pair"` |
| `login.number` | none | phone number for `pair` |
| `login.code` | none | fixed pairing code for `pair` |
| `login.interactive` | `false` | ask for the method, and the number for a pairing code, in a menu instead of reading them here |
| `reconnect.retry_delay` | `3000` | base delay in ms between reconnects |
| `reconnect.retry_attempts` | `5` | fast reconnects before the capped steady delay |
| `standalone` | `false` | run without a main socket, sub-bots only |
| `sub_only` | none | deprecated alias for `standalone` |
| `group_cache.enabled` | `true` | cache group metadata |
| `group_cache.maximum_size` | `500` | entries |
| `group_cache.ttl_seconds` | `300000` | passed to `lru-cache` as milliseconds, so 5 minutes |
| `dns.fallback` | `true` | system resolver first, DNS over HTTPS when it fails |
| `dns.providers` | `["https://1.1.1.1/dns-query", "https://8.8.8.8/resolve"]` | DoH endpoints, each asked by IP |
| `dns.timeout` | `2000` | ms per attempt |
| `owners` | `[]` | `[{ jid, lid, username, name, status }]`, matched against the sender |
| `enable_logs` | `true` | print each handled message |
| `plugin_import_timeout` | `5000` | ms one plugin file may take to import before it is skipped |
| `logging.logger_baileys` | `pino({ level: "silent" })` | the logger handed to Baileys |
| `logging.logger_meowsab` | `"cat"` | banner style |
| `info` | none | any record, passed to plugins as `ctx.info` |

## Interactive login

With `login: { interactive: true }` the connection method does not have to be in the config. Before the socket is built, the framework shows a small mark and a menu:

1. QR code, or pairing code
2. for a pairing code, the phone number with its country code, checked with `libphonenumber-js` before it is accepted

The answer is written into `login.method` and `login.number` for that run, so the rest of the flow is unchanged: the QR is printed, or the pairing code is requested, exactly as it is today.

It only asks when the session is not registered yet. A session that already works is never interrupted by a menu.

It never blocks a process that cannot answer:

- no terminal (`process.stdin` or `process.stdout` is not a TTY, which is every container started without `-it`): it says so and uses `login.method` from the config
- `enquirer` not installed: it says `interactive login needs enquirer, run: npm i enquirer` and uses the config
- cancelled with Ctrl-C: it says so and uses the config

`enquirer` is an optional peer dependency, like `better-sqlite3` and `ioredis`, so a project that does not want the menu does not have to install it. The menu is also exported as `interactive_login(client)`, which returns `{ method, number? }` or `null`.

## Socket version precedence

`Misc.waVersion` uses the first of: `config.socket.version` (only when it is three positive integers), then the library's `fetchLatestBaileysVersion()` result, cached once per process, then the pinned `[2, 3000, 1056616254]`. In practice the library's answer wins on the first call and is reused after that.

## Socket presets

`config.socket` as a number picks one of three presets; as an object it is spread over preset 1, so you only list what you change.

Preset 1 sets `connectTimeoutMs: 45000`, `defaultQueryTimeoutMs: 30000`, `keepAliveIntervalMs: 25000`, `retryRequestDelayMs: 1000`, `maxMsgRetryCount: 3`, `markOnlineOnConnect: false`, `syncFullHistory: false`, `shouldSyncHistoryMessage: () => false`, `generateHighQualityLinkPreview: false`, `fireInitQueries: false`, `emitOwnEvents: false`, `enableAutoSessionRecreation: true`, and `getMessage: async () => undefined`.

Presets 2 and 3 are the same with shorter timeouts and `maxMsgRetryCount: 5`.

```ts
// keep preset 1, change one thing
new Client({ socket: { keepAliveIntervalMs: 15000 }, /* ... */ });

// or take preset 2 whole
new Client({ socket: 2, /* ... */ });
```

## Client events

`client.on(name, handler)` registers a handler and `client.push` fires them. Handler errors are caught and logged, so one handler's failure does not stop the others.

The events actually emitted are `ready(sock)`, `close(error)` and `message(m)`. There is no `error` event on the client, and pairing and QR events belong to `SubBots`.

```ts
client.on("ready", (sock) => console.log("connected as", sock.user?.id));
client.on("close", (error) => console.log("closed:", error?.message));
client.on("message", (m) => console.log(m.chat, m.text));
```
