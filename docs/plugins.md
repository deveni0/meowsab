# Plugins

A plugin is a file in `plugsdir` with a `.js`, `.ts`, `.mjs` or `.cjs` extension. Its default export is either a function or an object with `run`. Metadata lives on the exported value.

[Back to the README](../README.md)

## A command plugin, complete

Answers `!hi` and `!hello`, ignores sub-bots, waits 10 seconds between uses per person, and stays out of command listings.

```js
// plugins/hi.js
const hi = async (m, { conn, text, usedPrefix, command }) => {
  const who = m.pushName || "there";
  const extra = text ? ` you said "${text}"` : "";
  await m.reply(`hi ${who}, that was ${usedPrefix}${command}${extra}`);
};

hi.command = ["hi", "hello"];   // string, RegExp, or an array of either
hi.noSub = true;                // never runs on a sub-bot
hi.cooldown = 10;               // seconds, per sender, owners exempt
hi.hidden = true;               // kept out of listings

export default hi;
```

## An automatic plugin, complete

Runs on every message before command matching. This one deletes links in groups.

```js
// plugins/nolinks.js
export default {
  auto: true,
  priority: 1,                       // higher runs first among autos
  run: async (m) => {
    if (!m.isGroup || !m.text || m.isOwner) return;
    if (/https?:\/\//.test(m.text)) {
      await m.delete();              // the helper on the message object
      return false;                  // returning false or "stop" ends the chain
    }
  },
};
```

## Metadata

Every field is optional. Declare them on the exported function, or on the exported object next to `run`. A field that is set is enforced; nothing here is decoration.

### What it answers to

| field | type | default | meaning |
|---|---|---|---|
| `command` | string, RegExp, or array | none | names it answers to, lowercased for matching |
| `event` | string or array | none | events it listens to instead of commands |
| `auto` | boolean | `false` | runs on every message before command matching |

A plugin is one of the three. `auto` wins over `event`, and `event` wins over `command`, so a plugin with both `auto` and `command` never answers the command.

### Ordering and listings

| field | type | default | meaning |
|---|---|---|---|
| `priority` | number | `0` | higher runs first among `before` hooks, autos and event handlers, and wins a command claimed by two files |
| `hidden` | boolean | `false` | kept out of `commands()` and search |

Equal priorities keep the order the files were loaded in, which is alphabetical.

### Who may run it

| field | type | default | meaning |
|---|---|---|---|
| `owner` | boolean | `false` | only owners |
| `admin` | boolean | `false` | the sender must be a group admin |
| `botAdmin` | boolean | `false` | the bot must be a group admin |

### Which chats it answers in

| field | type | default | meaning |
|---|---|---|---|
| `allowed` | string or array | none | only these chats |
| `denied` | string or array | none | never these chats |

An entry matches a chat by its jid (`111@s.whatsapp.net`), by the bare phone number (`111`), or by a jid suffix (`@g.us` for every group). `allowed` is checked first, then `denied`.

### Where it may run

| field | type | default | meaning |
|---|---|---|---|
| `group` | boolean | unset | `true` only in groups, `false` only in direct chats, unset anywhere |
| `private` | boolean | unset | `true` only in direct chats, `false` only in groups |

They are two ways of saying the same thing, and a plugin that says both `group: true` and `private: true` is refused at load with the reason, as is `admin` with `private: true`.

### How it runs

| field | type | default | meaning |
|---|---|---|---|
| `prefixe` | boolean | `true` | `false` means it runs without a prefix |
| `cooldown` | number (seconds) | none | per sender, owners exempt, starts only after every check passes |
| `timeout` | number (seconds) | none | the handler is given this long, then the attempt counts as failed |
| `retry` | number | `0` | how many more times to run the handler after it throws |
| `disabled` | boolean | `false` | loaded but never run, owners exempt |
| `noSub` | boolean | `false` | never runs on a sub-bot |
| `exclusive` | boolean | `false` | one run at a time per bot, released after the handler or 10 minutes |

A handler is tried `1 + retry` times, and each attempt is capped by `timeout` when it is set. When every attempt fails, the error is logged with the file name and the client gets an `error` event; the next message is handled as usual.

### Hooks

| field | type | meaning |
|---|---|---|
| `before` | `(m, ctx)` | runs before command matching, returning `false` stops the message |
| `after` | `(m, ctx)` | runs after the handler, even when the handler throws |

One message, in order:

1. `before` hooks, highest `priority` first
2. `auto` plugins, highest `priority` first, `false` or `"stop"` ends the chain
3. command matching, then the restriction checks
4. the handler, retried up to `retry` times and capped by `timeout`
5. `after`, even when the handler threw

The text is parsed once, before the hooks, and the same `ctx` is handed to every step. A `before` hook sees the candidate command, so `ctx.command` is the first word and `ctx.args` what follows it. The handler and `after` see the command that actually matched, so a regex plugin sees its pattern in `ctx.command`.

A hook is never mistaken for the handler: an object export picks its handler by name (`handler`, `run`, `execute`, `main`) whatever the order of the keys.

## One broken file does not stop the others

Loading is per file. A plugin that throws while it is evaluated, fails validation, exports no handler, or does not finish importing within `plugin_import_timeout` (5 seconds by default) is skipped. The file keeps the version that worked before it changed, if there was one, and every other plugin loads and runs.

Skipped files are printed once, after the load, with the reason:

```
⚠ 2 plugins skipped, the rest loaded:
  • ./plugins/broken.js: Unexpected token '}'
  • ./plugins/half.js: invalid metadata: command: Invalid input
```

`client.plug().failures()` returns the same list as `[{ file, reason }]`, and `stats().failed` counts it. `client.plug().add(name, code)` returns the reason when the code it is given does not load, instead of writing a file that cannot work.

A command that throws while it runs is logged with its file name, and the message after it is handled as usual.

`npm test` runs this against the fixtures in `test/fixtures/plugins`, which are broken in every one of those ways on purpose.

## The message object

A handler gets `(m, ctx)`.

`m` carries:

- plain fields: `id`, `key`, `message`, `chat`, `sender`, `lid`, `jid`, `username`, `name`, `pushName`, `text`, `timeMsg`
- getters: `isGroup`, `isOwner`, `fromMe`, `isBaileys`, `isViewOnce`, `isStatusMention`, `mtype`, `mediaType`, `mediaMessage`, `mentionedJid`
- helpers: `reply`, `react`, `add`, `kick`, `promote`, `demote`, `delete`, `copy`, `forward`, `out`, `stringify`, `user2lid`, `lid2user`

## The context object

`ctx` carries:

| field | what it is |
|---|---|
| `conn` | the live Baileys socket |
| `cli` | the `Client` |
| `isSubBot` | true when the message came through a sub-bot |
| `isAdmin`, `isBotAdmin` | group flags, when the chat is a group |
| `args` | the words after the command |
| `text` | everything after the command, as one string |
| `command` | the command that matched |
| `usedPrefix` | the prefix that was used, empty when there was none |
| `session` | the session object of the account handling the message |
| `config` | the parsed client config |
| `info` | `config.info` |
| `api` | the helpers exported by the framework |
