<p align="center">
  <img src="https://i.pinimg.com/736x/39/e8/b0/39e8b01f0a545e3753d8ba19c65745dd.jpg" alt="meowsab">
</p>

<h1 align="center">meowsab</h1>

<p align="center"><b>A TypeScript WhatsApp framework on Baileys 7. One socket, a plugin engine, a fleet of sub-bots and an HTTP API, in one process.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/node-%3E%3D20-3C873A?logo=nodedotjs&logoColor=white" alt="node 20 or newer">
  <img src="https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white" alt="TypeScript 6">
  <img src="https://img.shields.io/badge/Baileys-7.3.0-25D366?logo=whatsapp&logoColor=white" alt="Baileys 7.3.0">
  <img src="https://img.shields.io/badge/license-ISC-blue" alt="ISC licence">
  <img src="https://img.shields.io/badge/version-2.6.1-orange" alt="v2.6.1">
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/deveni0/Pomni-AI?style=flat&color=25D366&label=Pomni-AI" alt="Pomni-AI stars">
  <img src="https://img.shields.io/github/stars/deveni0/Reze-Ai?style=flat&color=25D366&label=Reze-Ai" alt="Reze-Ai stars">
  <img src="https://img.shields.io/github/stars/deveni0/Simple-Bot?style=flat&color=25D366&label=Simple-Bot" alt="Simple-Bot stars">
</p>

<p align="center">
  <a href="https://github.com/deveni0/Simple-Bot"><img src="https://img.shields.io/badge/Example%20Bot-Simple--Bot-25D366?style=for-the-badge&logo=github&logoColor=white" alt="Example Bot"></a>
  <a href="https://github.com/deveni0/Reze-Ai"><img src="https://img.shields.io/badge/Full%20Bot-Reze--Ai-25D366?style=for-the-badge&logo=github&logoColor=white" alt="Full Bot"></a>
  <a href="https://whatsapp.com/channel/0029Vb3UUKz3QxS3bgWmTc3x"><img src="https://img.shields.io/badge/Channel-Join-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Channel"></a>
  <a href="docs/documentation.md"><img src="https://img.shields.io/badge/Docs-README-6C757D?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Docs"></a>
</p>

---

## What it is

**A framework, not a bot.** You bring the plugins, it brings the socket, the sessions, the reconnects and the plumbing.

**One process, many accounts.** A main WhatsApp account plus as many sub-bots as the box can carry, each with its own folder, its own session and its own socket.

**Everything is reachable.** The plugin engine, the sub-bot manager and the socket itself are one `Client` away, and an HTTP API exposes the same things to anything that is not Node.

**Nothing hidden.** One config schema, every close code named and explained, and memory numbers you can check yourself.

---

## Power and features

### Many accounts in one process

`SubBots` runs a fleet of WhatsApp accounts from a single Node process. One folder and one socket per number, a configurable limit, a boot concurrency so sixty accounts do not open at once, and a sweep that clears accounts that never paired.

```ts
const subs = new SubBots({ root: "./sessions", storage: "sqlite", main: client, max: 60, boot_concurrency: 2 });
const code = await subs.addBot("20123456789");
```

### Plugins as files

Drop a `.js` or `.ts` file in `plugsdir` and it loads. Commands, automatic hooks and event handlers, each declaring what it needs: owner only, groups only, admin only, a cooldown per sender, never on sub-bots, one run at a time.

### The HTTP API

Thirty routes under `/hive/api` for sub-bots, messages, groups, contacts and process state. `GET /hive/api/all` returns the route table the server built itself, so the API describes itself and cannot drift from the build.

### Three session adapters

json, sqlite and redis behind one interface. sqlite runs with WAL, a 256KB page cache per connection and a busy timeout; redis walks the keyspace with `SCAN` instead of blocking the server with `KEYS`.

### Standalone mode

Run the sub-bot fleet with no main account attached and keep the plugin engine and the API. Useful when the accounts are the product and the main socket is just overhead.

### Resilience

A reconnect ramp that doubles and then holds a capped delay, jittered so a fleet that lost its sockets together does not retry in lockstep. 403 stops; a 401 that is only a stream conflict retries once after about 40 seconds on the same creds, and a genuine logout or a second 401 stops, 440 backs off for 30 to 60 seconds so it does not fight another client, and a DNS fallback asks over HTTPS when the system resolver fails.

### Measured memory

About 1.4MB of RSS per idle socket, so 230 accounts is roughly 320MB. A large RSS with a small live heap is retention, not a leak, and the numbers are in the docs to prove it.

---

## Requirements and terms

**Requirements:** Node 20 or newer, and one phone number per WhatsApp account you run. Node 22.5 or newer gets the built-in `node:sqlite`; below that, install `better-sqlite3`. `ioredis` is only needed for the redis adapter.

**Terms:** joining these channels is required before you build or run a bot on this framework.

- [VA : プログラマー](https://whatsapp.com/channel/0029Vb3UUKz3QxS3bgWmTc3x)
- [𝐕𝐈𝐈7 ~ 𝐂𝐡𝐚𝐧𝐧𝐞𝐥 🕷️](https://whatsapp.com/channel/0029VaQim2bAu3aPsRVaDq3v)
- [〰 𝐀𝐮𝐧𝐳 🐞 𝐇𝐨𝐬𝐡𝐢𝐧𝐨 〰](https://whatsapp.com/channel/0029VaiW5lHDp2Q5WxmM3I3f)

Updates, breaking changes and support happen there.

---

## Usage

The two repositories below are the working reference. Read them before the docs: one is the smallest thing that runs, the other is a full bot in production.

| | what it is | stars |
|---|---|---|
| [Simple-Bot](https://github.com/deveni0/Simple-Bot) | one `index.js`, a commands folder and a system folder. The minimal example. | <img src="https://img.shields.io/github/stars/deveni0/Simple-Bot?style=flat&color=25D366&label=%20" alt="Simple-Bot stars"> |
| [Reze-Ai](https://github.com/deveni0/Reze-Ai) | the full one: AI, buttons, group management, reaction commands, sub-bots. | <img src="https://img.shields.io/github/stars/deveni0/Reze-Ai?style=flat&color=25D366&label=%20" alt="Reze-Ai stars"> |

The shape of a client, in full:

```ts
import { Client } from "meowsab";
import * as baileys from "baileys";

const client = new Client({
  plugsdir: "plugins",
  prefix: ["!"],
  library: [baileys],
  session_storage: { type: "sqlite", path: "./auth" },
  login: { method: "qr" },
});

await client.connect();
```

And the shape of a plugin, in full:

```js
// plugins/ping.js
const ping = async (m) => m.reply("pong");

ping.command = ["ping"];
export default ping;
```

---

## Bots built on it

| project | what it is | stars |
|---|---|---|
| [Pomni-AI](https://github.com/deveni0/Pomni-AI) | a lightweight, fast WhatsApp bot on this framework | <img src="https://img.shields.io/github/stars/deveni0/Pomni-AI?style=flat&color=25D366&label=%20" alt="Pomni-AI stars"> |
| [Reze-Ai](https://github.com/deveni0/Reze-Ai) | AI, buttons, group management and reaction commands | <img src="https://img.shields.io/github/stars/deveni0/Reze-Ai?style=flat&color=25D366&label=%20" alt="Reze-Ai stars"> |
| [Simple-Bot](https://github.com/deveni0/Simple-Bot) | the smallest working bot: one entry file, a commands folder | <img src="https://img.shields.io/github/stars/deveni0/Simple-Bot?style=flat&color=25D366&label=%20" alt="Simple-Bot stars"> |

---

## The API at a glance

Everything hangs off `/hive/api` and answers JSON with `success` and either the data or an `error`. A running server answers `GET /hive/api/all` with every route, what it takes and what it returns.

| resource | what it does |
|---|---|
| `subs` | add, list, start, stop, remove and clear sub-bots |
| `user` | the account the main socket is signed in as |
| `messages` | send text, images, documents, stickers, read receipts and typing |
| `groups` | list, inspect, create, rename, describe, add and remove participants, promote, demote, leave |
| `contacts` | check which numbers are on WhatsApp |
| `system` | socket state, uptime and memory |

```bash
curl -X POST http://localhost:3000/hive/api/messages/send \
  -H 'content-type: application/json' \
  -d '{"jid":"20123456789@s.whatsapp.net","text":"hello"}'
# {"success":true,"message":"Message sent successfully","messageId":"3EB0..."}
```

The full route list, with a worked example for each group, is in [docs/api.md](docs/api.md).

---

## Connection codes

| code | meaning | what the framework does |
|---|---|---|
| `401` | logged out, or a stream conflict when another socket uses the same creds | a conflict retries once after about 40 seconds on the same creds; a genuine logout or a second 401 stops, the folder stays on disk |
| `403` | forbidden, the account may not connect | stops, does not reconnect |
| `408` | timed out, usually the network or the resolver | reconnects on the jittered ramp |
| `428` | Baileys' own connection closed, an ordinary closed socket | reconnects |
| `440` | another client opened the same session | reconnects, a sub-bot waits 30 to 60 seconds first |
| `515` | Baileys asks for a restart | reconnects through the ramp |

The ramp, the DNS fallback and what each code means in Baileys are in [docs/connection-codes.md](docs/connection-codes.md).

---

## Documentation

| page | what is in it |
|---|---|
| [docs/documentation.md](docs/documentation.md) | the index, and where to start |
| [docs/configuration.md](docs/configuration.md) | every config key with its default, socket presets, client events |
| [docs/plugins.md](docs/plugins.md) | the plugin metadata, the `m` and `ctx` objects, two complete plugins |
| [docs/sub-bots.md](docs/sub-bots.md) | the manager, the full sequence from empty to connected, standalone mode |
| [docs/api.md](docs/api.md) | all thirty routes with worked examples, `client.server({ port, web })` |
| [docs/sessions.md](docs/sessions.md) | json, sqlite and redis, when to use each, the pragmas |
| [docs/connection-codes.md](docs/connection-codes.md) | the full code table, the reconnect ramp, the DNS fallback |
| [docs/memory.md](docs/memory.md) | the measured numbers per socket, and why a large RSS is not a leak |
| [docs/troubleshooting.md](docs/troubleshooting.md) | the errors that actually come up, and what to do |

---

## Developer

<p align="center">
  <a href="https://github.com/deveni0">
    <img src="https://github.com/deveni0.png" width="96" alt="deveni0">
  </a>
</p>

<p align="center">
  <b>deveni0</b><br>
  <a href="https://github.com/deveni0">github.com/deveni0</a>
</p>

## Contributors

<p align="center">
  <a href="https://github.com/deveni0">
    <img src="https://github.com/deveni0.png" width="56" alt="deveni0">
  </a>
  <a href="https://github.com/x-emam">
    <img src="https://github.com/x-emam.png" width="56" alt="Emam">
  </a>
</p>

<p align="center">Contributions are welcome: open an issue or a pull request, or bring it up in one of the channels above.</p>
