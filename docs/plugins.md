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
  priority: 1,                       // lower runs first among autos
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

| field | type | meaning |
|---|---|---|
| `command` | string, RegExp, or array | command names it answers to |
| `event` | string or array | events it listens to instead of a command |
| `auto` | boolean | runs on every message before command matching |
| `priority` | number | order among autos and event handlers |
| `owner` | boolean | only owners may run it |
| `prefixe` | boolean | `false` means it runs without a prefix |
| `group` | boolean | groups only |
| `private` | boolean | direct chats only |
| `admin` | boolean | sender must be a group admin |
| `botAdmin` | boolean | the bot must be a group admin |
| `cooldown` | number (seconds) | per sender, owners exempt |
| `hidden` | boolean | kept out of listings |
| `disabled` | boolean | loaded but never run |
| `noSub` | boolean | never runs on a sub-bot |
| `exclusive` | boolean | one run at a time per bot |
| `before` | function | `(m, ctx)`, returning `false` stops the message |
| `after` | function | `(m, ctx)`, runs after the handler |

The loader also skips anything containing WhatsApp's own newsletter and unfollow tokens (`9767147403369991`, `xwa2_newsletter_leave_v2`, `UNFOLLOW`), whether in a command name or anywhere in the file, and warns about it at load.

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
