# Connection codes

Baileys reports a close as `lastDisconnect.error.output.statusCode`. The framework labels each one, logs it at warn or error level, and decides whether to reconnect.

[Back to the README](../README.md)

| code | Baileys meaning | what the framework does | what you should do |
|---|---|---|---|
| `401` | `loggedOut`, the credentials are no longer valid; baileys also reports a duplicate socket on the same credentials as a stream conflict 401 | logs `Authentication failed`. A stream conflict backs the bot folder up to `creds.bak` and reconnects once after about 40 seconds on the same credentials; a genuine logout or a second 401 does not reconnect, and a sub-bot is marked dead with its folder kept on disk | pair the account again, or delete the session folder |
| `403` | `forbidden`, the account is not allowed to connect | logs `Authentication failed`, does not reconnect | same as 401: the session is not usable any more |
| `408` | `timedOut`, usually the network or the resolver is gone | logs `Request timeout` at warn level and reconnects on the normal ramp, with jitter | nothing, unless it repeats, then look at the network and the DNS section below |
| `428` | Baileys' own `connectionClosed`, an ordinary closed socket that can be reopened. Not HTTP precondition required | logs `Connection closed` at warn level and reconnects | nothing |
| `440` | `connectionReplaced`, another client opened a session with the same credentials | logs `Connection replaced` at warn level and reconnects; a sub-bot waits 30 to 60 seconds first, so it does not fight the other client | find the other process using that session |
| `515` | `restartRequired`, Baileys asks for a restart | the main socket has no special case, so it logs `Unknown error` at error level and reconnects through the normal ramp; a sub-bot retries within 2 seconds | nothing, it recovers on its own |

## The reconnect ramp

`reconnect.retry_attempts` fast attempts with a delay that doubles from `reconnect.retry_delay`, then a capped steady delay of 30 seconds (60 for 429) that it keeps using.

The wait is jittered by up to 50% so a fleet that lost its sockets together does not retry in lockstep. When the fast ramp ends, one line says it is now on the capped delay. Reconnects are skipped if the socket was replaced or stopped in the meantime.

## DNS fallback

`EAI_AGAIN` is a resolver failure, not a WhatsApp one: the socket cannot be opened because the hostname does not resolve, and every reconnect hits the same wall. The fallback exists so a broken or rate limited resolver does not take the bot down with it.

With `dns.fallback` on (the default) the socket's lookup tries the system resolver first with `dns.timeout` (2000ms), and on any failure asks DNS over HTTPS of the providers in `dns.providers`. The defaults are `https://1.1.1.1/dns-query` and `https://8.8.8.8/resolve`, both addressed by IP so the DoH request itself needs no DNS.

Answers are cached: the provider's TTL clamped to 15 to 300 seconds, 60 seconds for a system answer, and 5 seconds for a failure so a burst of reconnects stays one query.

Turn it off with `dns: { fallback: false }`. The socket then uses Node's default lookup, and `EAI_AGAIN` is yours to handle.

What it does not fix: it only covers the socket's own TLS connection. Media downloads, `axios` calls and anything else in your plugins still use the system resolver. It also does not help when the failure is not DNS, for example a firewall dropping the connection after the name resolves.

One detail worth knowing if you write your own socket config: Baileys does not read a `lookup` from the `makeWASocket` config. Its websocket client builds the ws options itself and lifts `lookup`, `family` and `localAddress` out of `agent.options`, so the agent is the only place a custom lookup reaches the connection. That is what `create_agent` builds.
