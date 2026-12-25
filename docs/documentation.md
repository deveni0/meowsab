# Documentation

There is no separate documentation site for meowsab. Everything is in this folder and in the [README](../README.md), kept in step with the code on `main`.

| page | what is in it |
|---|---|
| [configuration.md](configuration.md) | every config key with its default, socket presets, the socket version precedence, client events |
| [plugins.md](plugins.md) | the plugin metadata, the `m` and `ctx` objects, two complete plugins |
| [sub-bots.md](sub-bots.md) | the sub-bot manager, the full sequence from empty to connected, standalone mode |
| [api.md](api.md) | all thirty routes with worked examples, `client.server({ port, web })` |
| [sessions.md](sessions.md) | json, sqlite and redis, when to use each, the pragmas |
| [connection-codes.md](connection-codes.md) | every close code, the reconnect ramp, the DNS fallback |
| [memory.md](memory.md) | the measured cost per socket, and why a large RSS is not a leak |
| [troubleshooting.md](troubleshooting.md) | the errors that actually come up |

If you are looking for something specific:

| you want | read |
|---|---|
| to get a bot running for the first time | [Simple-Bot](https://github.com/deveni0/Simple-Bot), then the [README](../README.md#usage) |
| to see a full bot | [Reze-Ai](https://github.com/deveni0/Reze-Ai) |
| to know what a config key does | [configuration.md](configuration.md) |
| to write a plugin | [plugins.md](plugins.md) |
| to run many accounts from one process | [sub-bots.md](sub-bots.md) |
| to call the bot from another service | [api.md](api.md) |
| to understand a close code in the log | [connection-codes.md](connection-codes.md) |
| to fix an error you are looking at | [troubleshooting.md](troubleshooting.md) |

A running server documents its own API as well: `GET /hive/api/all` answers with every route it holds, what each one takes and what it returns, generated from the route table rather than written by hand.

If something here is wrong or missing, these pages are the place to change it.
