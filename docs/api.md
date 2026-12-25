# API

`await client.server({ port })` starts a Hono server. Every route hangs off `/hive/api` and answers JSON with `success: true` or `success: false` plus an `error` string.

[Back to the README](../README.md)

`GET /hive/api/all` returns the route table the server built itself: method, path, summary, what each route takes, and what it returns. It is generated from the registered routes, so it cannot drift from the build you are running.

```bash
curl http://localhost:3000/hive/api/all | jq '.count'
# 30
```

There are 30 routes in five groups. The response bodies below show the shape the server documents for each route; the values come from WhatsApp.

## Sub-bots

Onboard an account and watch it. This is the group you use from a panel or a script that manages accounts.

```bash
curl -X POST http://localhost:3000/hive/api/subs/add-bot \
  -H 'content-type: application/json' \
  -d '{"number":"20123456789"}'
```

```json
{ "success": true, "code": "ABCD-1234" }
```

```bash
curl http://localhost:3000/hive/api/subs/list
```

```json
{
  "success": true,
  "count": 1,
  "max": 60,
  "full": false,
  "stats": { "total": 1, "connected": 0, "stopped": 0, "messages": 0, "max": 60, "full": false },
  "bots": [{ "id": "20123456789", "name": "phone", "phone": "20123456789", "lid": null, "connected": false, "messages": 0 }]
}
```

`add-bot` answers `409` with the counters when the limit is reached. `status` takes `?key=` (phone, id or lid) and answers `404` for an unknown bot.

| method | path | takes | returns |
|---|---|---|---|
| POST | `/hive/api/subs/add-bot` | body `number` | `code` |
| GET | `/hive/api/subs/list` | nothing | `count`, `max`, `full`, `stats`, `bots[]` |
| GET | `/hive/api/subs/status` | query `key` | `bot` |
| POST | `/hive/api/subs/start` | body `key` (optional, all when absent) | `started` |
| POST | `/hive/api/subs/stop` | body `key` (optional, all when absent) | `stopped` |
| DELETE | `/hive/api/subs/remove` | query or body `key`, or body `all: true` | `removed` |
| POST | `/hive/api/subs/clear` | body `key` (optional), `hours` (default 24) | `bots`, `removed` |

## Account

Which account the main socket is signed in as. Useful as a cheap health check before you send anything.

```bash
curl http://localhost:3000/hive/api/user
```

```json
{ "success": true, "name": "meowsab", "id": "20123456789:12@s.whatsapp.net" }
```

| method | path | returns |
|---|---|---|
| GET | `/hive/api/user` | `name`, `id` |

## Messages

Send from another service. This is the group most integrations use. These routes send from the main socket; there is no route that sends as a sub-bot.

```bash
curl -X POST http://localhost:3000/hive/api/messages/send \
  -H 'content-type: application/json' \
  -d '{"jid":"20123456789@s.whatsapp.net","text":"hello"}'
```

```json
{ "success": true, "message": "Message sent successfully", "messageId": "3EB0C7A1B2C3D4E5F6" }
```

A send that could not go out because the socket was closed answers `503` with `sent: false` and the Baileys code in `code`; any other failure answers `500` with the real error message.

```bash
# an image from a url, with a caption
curl -X POST http://localhost:3000/hive/api/messages/send-image \
  -H 'content-type: application/json' \
  -d '{"jid":"20123456789@s.whatsapp.net","url":"https://example.com/a.jpg","caption":"look"}'
```

| method | path | takes | returns |
|---|---|---|---|
| POST | `/hive/api/messages/send` | `jid`, `text`, optional `contextInfo` | `messageId` |
| POST | `/hive/api/messages/send-image` | `jid`, `url`, optional `caption` | `messageId` |
| POST | `/hive/api/messages/send-document` | `jid`, `url`, optional `fileName`, `mimetype` | `messageId` |
| POST | `/hive/api/messages/send-sticker` | `jid`, `url` or `buffer` (base64), optional `pack`, `author`, `full` | `messageId` |
| POST | `/hive/api/messages/send-sticker-audio` | `jid`, `file`, `audio`, optional `pack`, `author`, `full` | `messageId` |
| POST | `/hive/api/messages/read` | `jid`, `messageId`, optional `participant` | `message` |
| POST | `/hive/api/messages/typing` | `jid`, optional `duration` (ms, capped at 10000, default 3000) | `message` |

## Groups

Read and administer groups. Use this when the bot manages membership or wants to hand out an invite link.

```bash
curl 'http://localhost:3000/hive/api/groups/invite-code?jid=123456789-987654321@g.us'
```

```json
{ "success": true, "jid": "123456789-987654321@g.us", "inviteCode": "AbCdEf123", "inviteUrl": "https://chat.whatsapp.com/AbCdEf123" }
```

```bash
# rename a group
curl -X POST http://localhost:3000/hive/api/groups/subject \
  -H 'content-type: application/json' \
  -d '{"jid":"123456789-987654321@g.us","subject":"new name"}'
# {"success":true,"message":"..."}
```

| method | path | takes | returns |
|---|---|---|---|
| GET | `/hive/api/groups/list` | nothing | `count`, `groups[]` with `id`, `subject`, `size`, `announce` |
| GET | `/hive/api/groups/info` | query `jid` | `group` metadata |
| GET | `/hive/api/groups/invite-code` | query `jid` | `inviteCode`, `inviteUrl` |
| POST | `/hive/api/groups/create` | `subject`, `participants[]` | `group` |
| POST | `/hive/api/groups/participants-add` | `jid`, `participants[]` | `result` |
| POST | `/hive/api/groups/participants-remove` | `jid`, `participants[]` | `result` |
| POST | `/hive/api/groups/participants-promote` | `jid`, `participants[]` | `result` |
| POST | `/hive/api/groups/participants-demote` | `jid`, `participants[]` | `result` |
| POST | `/hive/api/groups/subject` | `jid`, `subject` | `message` |
| POST | `/hive/api/groups/description` | `jid`, `description` | `message` |
| POST | `/hive/api/groups/settings` | `jid`, optional `announce`, `restrict` | `message` |
| POST | `/hive/api/groups/leave` | `jid` | `message` |

## Contacts and system

Check numbers before you message them, and read the process state. Use `contacts/check` to avoid sending into the void.

```bash
curl 'http://localhost:3000/hive/api/contacts/check?numbers=20123456789,20111111111'
```

```json
{ "success": true, "results": [{ "exists": true, "jid": "20123456789@s.whatsapp.net" }, { "exists": false, "jid": "20111111111@s.whatsapp.net" }] }
```

```bash
curl http://localhost:3000/hive/api/system/status
```

```json
{ "success": true, "user": { "id": "20123456789:12@s.whatsapp.net" }, "wsState": 1, "uptime": 3600.5, "memory": { "rss": 402653184, "heapUsed": 62914560 } }
```

| method | path | takes | returns |
|---|---|---|---|
| GET | `/hive/api/contacts/check` | query `numbers`, comma separated | `results` |
| GET | `/hive/api/system/status` | nothing | `user`, `wsState`, `uptime`, `memory` |

Sub-bot routes answer `503` when `client.subs` is not set, with a message saying so. JIDs are validated against `^[\d\-]+@(s\.whatsapp\.net|g\.us|lid)$`; group routes require `@g.us`.

## client.server({ port, web })

```ts
await client.server({ port: 3000, web: "./public/index.html", loggers: true, ip: "0.0.0.0" });
```

| option | default | meaning |
|---|---|---|
| `port` | `3000` | port to listen on |
| `web` | none | a file served at `/` |
| `loggers` | `false` | log every request |
| `ip` | none | only used in the startup line |

`web` takes a path to a file. That file is served at `/`, and its folder is served beside it, so the css and js the page asks for arrive too. The page route is registered after the API, so the API wins every path it owns. If the file does not exist the server says so in the log, keeps running, and answers `GET /` with `500 {"success":false,"error":"web file not found: <path>"}`. The bot and the API are unaffected.
