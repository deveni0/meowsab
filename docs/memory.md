# Memory at scale

Measured on this codebase, with sockets opened using exactly the options `src/sub/system.ts` passes to `makeWASocket`.

[Back to the README](../README.md)

| sockets | RSS delta | per socket |
|---|---|---|
| 20 | +18MB | 0.9MB |
| 50 | +60MB | 1.21MB |
| 100 | +139MB | 1.39MB |
| 230 | +321MB | 1.40MB |

So 230 sub-bots is about 320MB of the process, and the cost is not linear at small numbers: an idle process has enough slack to absorb the first allocations, which is why 20 sockets look cheaper than they are.

## Where the per-socket memory goes

Almost all of it is Baileys' per-connection object graph in the JS heap, roughly 1.15MB per socket.

The framework's own per-socket objects are about 0.011MB: a pino logger, an `https.Agent`, one 200 entry retry cache, an EventEmitter and a bot record. The two caches worth sharing are already shared across sockets: the group cache and the device cache.

Two Baileys caches fill with traffic and are worth knowing about:

- The recent message cache keeps 256 messages per socket by default, about 0.32MB per socket when full. It can be lowered with `socket: { recentMessageCache: { maxMessages: 32 } }` at the cost of resending older messages on a retry request.
- The LID to phone mapping cache has no size limit and a 3 day TTL, about 0.9MB per 1000 contacts per socket.

## RSS is not live memory

A big RSS is not a leak. In a churn test that created 50 sockets, ended them and repeated six times, the heap fell back to its empty baseline every time while RSS stayed at its high water mark. With 230 sockets, ending all of them dropped the heap from 287.9MB to 31.7MB and RSS from 455.6MB to 453.9MB. Repeated forced garbage collection did not move RSS at all. Node keeps committed pages; it does not hand them back to the OS.

What that means in practice: a 2GB RSS with a few hundred MB of live heap is normal for a long-running process with many sockets, and the fix for it is a restart, not a setting.

## The flags, measured

None of them help at this scale:

- `--max-semi-space-size=2`, `=4` and `--optimize-for-size` lower the empty-process floor by 15 to 20MB, and the per-socket cost rises to compensate, leaving the total at 230 sockets between 453MB and 475MB in every configuration.
- `--optimize-for-size` also doubles the CPU cost of opening the sockets.
- `MALLOC_ARENA_MAX=1` saves about 16MB at 230 sockets.
- `--max-old-space-size` is a ceiling, not a saving.

## Finding out what a large RSS is made of

Log `process.memoryUsage()` on a timer and compare `heapUsed` with `rss`. A small `heapUsed` against a large `rss` is retention, not data.
