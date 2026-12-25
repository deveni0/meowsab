# Troubleshooting

The errors that actually come up, and what to do about each.

[Back to the README](../README.md)

**`EAI_AGAIN` in the log, then a reconnect loop.** The resolver is failing. The DNS fallback covers the socket; if you still see it, check that `dns.fallback` is on and that the box can reach the provider IPs. A 408 close is often the same failure one layer up.

**`ERR_MODULE_NOT_FOUND` for `meowsab`.** The import resolved to a file that is not there. Run `npm run build` in the framework repo first, since `dist/` is not tracked, and check that your project resolves the package entry the build writes.

**The build fails with `Could not resolve "./src/session/index.ts" (originally "#session")`.** `src/session` is missing from your working tree, usually because the branch you are on predates it, or because a `.gitignore` pattern is hiding it. Check with `git ls-files src/session`.

**`dist` is missing after a pull.** `dist/` is not tracked. Run `npm run build`.

**`better-sqlite3` will not load, or `MissingDependencyError`.** You are below Node 22.5 and do not have `better-sqlite3` installed. Run `npm i better-sqlite3`, or use `session_storage.type: "json"`.

**`MissingDependencyError: ioredis`.** The redis adapter is in use without `ioredis` installed. Run `npm i ioredis`.

**`Cannot find package 'async-mutex'` after an install.** It is a declared dependency; if it is missing, your install did not complete or you are on a stale lockfile.

**The API answers `500 {"success":false,"error":"no conn"}`.** The main socket is not open: still connecting, logged out with 401 or 403, or you are in standalone mode where there is no main socket.

**The API answers `503` with a message about sub-bots.** `client.subs` is not set. Create the `SubBots` instance and assign it before starting the server.

**A plugin never runs.** Check the metadata: a command plugin needs `command`, an automatic one needs `auto`, and the file has to be in `plugsdir` with a `.js`, `.ts`, `.mjs` or `.cjs` extension. `prefixe: false` is for commands that run without a prefix, and `noSub` keeps a plugin off sub-bots. See [plugins](plugins.md) for the whole metadata list.

**A sub-bot never pairs.** Check that `addBot` returned a code and that the number is in international format without a leading zero. Bots that never pair are erased by the sweep after 10 minutes.
