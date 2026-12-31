# Sub-bots

`SubBots` keeps one WhatsApp account per phone number in one folder each. Every account has its own socket and its own session store.

[Back to the README](../README.md)

```ts
import { SubBots } from "meowsab";

const subs = new SubBots({
  root: "./sessions",   // default "./sessions"
  storage: "auto",      // "auto" | "json" | "sqlite", default "auto"
  code: "ABCD1234",     // default pairing code for new bots, optional
  max: 60,              // default 60
  boot_concurrency: 2,  // default 2
  main: client,         // the Client, used for plugins and config
  settings: {},         // default {}, passed to the bot context
});
```

`storage: "auto"` picks json on Android/Termux and sqlite everywhere else. Each bot lives in `<root>/<phone>` and its session files sit in that folder.

## From empty to a connected bot

This is the whole sequence. There is no state on disk yet, so `start()` opens nothing; the first account comes from `addBot`.

```ts
import { Client, SubBots } from "meowsab";
import * as baileys from "baileys";

const client = new Client({
  standalone: true,
  plugsdir: "plugins",
  prefix: ["!"],
  library: [baileys],
  session_storage: { type: "sqlite", path: "./auth" },
});
await client.connect();                                  // plugins loaded, no main socket

const subs = new SubBots({ root: "./sessions", storage: "sqlite", main: client });
client.subs = subs;

subs.on("pairing", (code, phone) => console.log(phone, "pairing code:", code));
subs.on("ready", (sock) => console.log("connected:", sock.user?.id));
subs.on("close", (sock, code) => console.log("closed with", code));

await subs.start();                                      // sweep timer on, stored bots launched

const code = await subs.addBot("20123456789");           // folder + socket + pairing
console.log("type this on the phone:", code);            // null if it paired on its own

// after the ready event fires:
const bot = subs.get("20123456789");                     // { id, name, phone, lid, connected, messages, socket }
const sock = await subs.socket("20123456789");           // the live Baileys socket
await sock.sendMessage("20123456789@s.whatsapp.net", { text: "hello from a sub-bot" });
```

The same sequence over HTTP, once `client.subs` is set and the server is running:

```bash
# 1. create it and get the pairing code
curl -X POST http://localhost:3000/hive/api/subs/add-bot \
  -H 'content-type: application/json' \
  -d '{"number":"20123456789"}'
# {"success":true,"code":"ABCD-1234"}

# 2. wait for the phone to confirm, then check
curl 'http://localhost:3000/hive/api/subs/status?key=20123456789'
# {"success":true,"bot":{"id":"20123456789","phone":"20123456789","connected":true,...}}

# 3. stop it without losing its session, or remove it and its folder
curl -X POST http://localhost:3000/hive/api/subs/stop \
  -H 'content-type: application/json' \
  -d '{"key":"20123456789"}'
# {"success":true,"stopped":true}

curl -X DELETE 'http://localhost:3000/hive/api/subs/remove?key=20123456789'
# {"success":true,"removed":true}
```

Sending as a sub-bot is not an API route: `messages/*` sends from the main socket. To send as a sub-bot, use `await subs.socket(key)` in process.

## Methods

| method | what it does |
|---|---|
| `await addBot(phone)` | creates the folder, opens the socket, returns the pairing code, `null` when the bot paired on its own, or `{ full, count, max }` when the limit is reached |
| `list()` | every live bot as `{ id, name, phone, lid, connected, messages, socket }` |
| `get(key)` | one bot by phone, id or lid, or `null` |
| `await socket(key)` | the live Baileys socket of one bot, or `null` |
| `await start()` | starts the sweep timer and launches every stored bot with `boot_concurrency` |
| `await startBot(key)` | launches one bot, `false` when the key is unknown |
| `stopBot(key)` | stops one bot without deleting its folder, `false` when the key is unknown |
| `await stop()` | stops the sweep timer and halts every bot |
| `await remove(key)` | stops a bot and deletes its folder |
| `await removeAll()` | stops and deletes every bot |
| `await clear(key?, hours = 24)` | purges temp keys older than `hours` from one bot or all, returns `{ bots, removed }` |
| `count`, `max`, `full` | getters |
| `on(event, fn)`, `off(event, fn)` | `message`, `ready`, `close`, `pairing`, `qr`, `removed` |

`boot_concurrency` limits how many sockets open at once during `start()`, which matters on a small box: 60 sockets opening together is 60 handshakes and 60 sqlite files at the same moment.

A sweep runs every 5 minutes. It erases only bots that never paired (older than 10 minutes, not registered, not connected), then purges stale temp keys at most once an hour. A paired bot keeps its folder even when it is stopped or dead. When a bot gets a 401, a stream conflict is retried once after about 40 seconds on the same credentials from a `creds.bak` copy; a genuine logout or a second 401 marks it dead and halts it without deleting its folder.

## Standalone mode

`standalone: true` runs the plugin engine and the sub-bot manager without opening a main WhatsApp socket.

```ts
import { Client, SubBots } from "meowsab";
import * as baileys from "baileys";

const client = new Client({
  standalone: true,
  plugsdir: "plugins",
  prefix: ["!"],
  library: [baileys],
  session_storage: { type: "sqlite", path: "./auth" },
});

const subs = new SubBots({ root: "./sessions", storage: "auto", main: client, max: 60, boot_concurrency: 2 });
client.subs = subs;                      // the API reads the manager from here

subs.on("ready", (sock) => console.log("sub ready:", sock.user?.id));
subs.on("pairing", (code, phone) => console.log(phone, "->", code));

await client.connect();                  // loads plugins, opens no socket
await subs.start();                      // opens every stored sub-bot
await client.server({ port: 3000 });
```

What works in standalone: the plugin engine (loaded once, then shared by every sub-bot), `SubBots` in full, `client.plug()`, `client.server()`, `/hive/api/all`, and every `/hive/api/subs/*` route.

What does not work: `client.socket()` resolves to `undefined`, so the routes that need the main connection (`user`, `messages`, `groups`, `contacts`, `system`) answer `500 {"success":false,"error":"no conn"}`; `client.on("ready")` never fires because no main socket opens; and anything that assumes `client.sock` exists has to be guarded. Use the sub-bot events instead of the client events.

`example/sub.js` in the repo is a working standalone setup: it creates the manager, forwards the pairing and ready events, and handles `ping` on any sub-bot.
