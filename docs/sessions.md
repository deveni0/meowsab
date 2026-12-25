# Session adapters

The adapter is chosen by `session_storage.type`. All three store the same thing: `creds` plus the Signal key store, serialised with Baileys' `BufferJSON` so Buffers survive.

[Back to the README](../README.md)

| type | where it stores | use it when |
|---|---|---|
| `json` | one file per key in the folder | Android/Termux, or when you want to read and copy the session by hand |
| `sqlite` | one database per session | the default on a server; fast, one file, survives a kill mid-write |
| `redis` | one keyspace per session, `<prefix><type>:<id>` | several processes or hosts sharing sessions |

```ts
new Client({ session_storage: { type: "sqlite", path: "./auth" } });
new Client({ session_storage: { type: "json", path: "./auth" } });
new Client({ session_storage: { type: "redis", path: "bot1" } });
```

The client config schema carries `type` and `path` only. For redis, `path` becomes the keyspace prefix (`bot1` gives `bot1:session:<id>`), and the adapter connects to `redis://localhost:6379`. The adapter itself also accepts `url`, `client` and `prefix`; to use those, call `useRedisAuthState` from `meowsab` directly rather than going through `session_storage`.

## sqlite

Sets `journal_mode = WAL`, `synchronous = NORMAL`, `cache_size = -256` (256KB per connection) and `busy_timeout = 5000` when it opens a database.

The cache cap matters at scale: the default is 2MB per connection, and 230 connections would be 460MB of headroom for a file that stays a few hundred KB. The busy timeout is what stops a second process on the same file from losing writes.

## json

Writes each key to `<type>__<id>.json` (slashes become underscores, colons become dashes) through a temp file and a rename, so a kill mid-write leaves the old value or the new one, never a truncated file. A file that will not parse throws instead of reading as a missing key.

## redis

Needs an explicit `prefix`. Sessions in one Redis database share one keyspace, so without a prefix one bot's creds overwrite another's. Through the client config, `session_storage.path` is used as the prefix and the adapter connects to `redis://localhost:6379`.

The adapter walks the keyspace with `SCAN MATCH <prefix>* COUNT 500` rather than `KEYS`, deletes in batches of 500, and only closes a connection it opened itself, so a client you pass in stays usable for every bot sharing it.

The adapter functions are not exported from the package entry. `useRedisAuthState` takes `{ url, client, prefix }`, which is how you would point at another host or hand in a shared `ioredis` connection, but today that means importing `src/session` from the source tree rather than from `meowsab`. Through the client config you get `type`, `path` and nothing else.

## Dependencies

`better-sqlite3` is only needed below Node 22.5, where `node:sqlite` does not exist. `ioredis` is only needed for the redis adapter. Both are peer dependencies and both are loaded lazily, so a missing one is only an error when that adapter is actually used.
