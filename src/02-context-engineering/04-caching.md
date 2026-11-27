# Caching

## What Problem Does Caching Solve?

An agent sends far more input than it writes. Every call resends the tool definitions, the system prompt, and the whole conversation so far, and the model replies with a few hundred tokens. In a single turn with several tool calls, the same opening tokens are sent again on every call:

```
Call 1: [ Tools ][ System ][ User question ]
Call 2: [ Tools ][ System ][ User question ][ tool call ][ tool result ]
Call 3: [ Tools ][ System ][ User question ][ tool call ][ tool result ][ tool call ][ tool result ]
```

Without caching, the provider reads that repeated start from scratch on every call, and the application pays full price for it every time. **Prompt caching lets the provider reuse the work it already did on the start of a prompt it has seen before,** which makes repeated input much cheaper and makes replies start sooner.

## What Does The Provider Actually Cache?

Before a model writes a single output token, it reads the whole prompt. For every input token, at every layer of the model, it computes two vectors:

- **A key** describes what the token offers to tokens that look back at it.
- **A value** is the information the token passes on when a later token does look back at it.

Every later token, including each output token as it is written, uses these keys and values to look back at earlier tokens. This looking back is called **attention**, and computing the keys and values for the whole input is called **prefill**. Prefill is a large part of what input tokens cost and of the wait before the first token streams.

A token's keys and values depend on the token itself, its position, and the exact content of every token before it, but never on the tokens after it. "Bank" in "I sat by the river bank" and in "I deposited cash at the bank" gets different keys and values, because the words before it differ.

That property makes reuse possible at two scales:

1. **Within one call.** To predict token 102, the model needs the keys and values of tokens 1 to 101. Tokens 1 to 100 have not changed since the previous step, so the model keeps them and computes keys and values only for token 101. The stored set is called the **KV cache**.
2. **Across calls.** Normally the provider discards the KV cache when a request ends. **Prompt caching keeps the keys and values for the start of the prompt for a few minutes,** so the next request that begins with the same tokens can pick them up instead of computing them again.

In key-value terms, the key is the exact token sequence of the prefix, and the value is the keys and values computed for those tokens at every layer. The prefix is the start of the prompt that stays identical from one call to the next. Two things prompt caching is not:

- **It is not response caching.** The model still generates a fresh answer every time. Only the reading of the repeated prefix is skipped.
- **It is not memory.** The model learns and remembers nothing. The same computation is done once instead of many times.

## How Does The Provider Find A Match?

A request is sent as structured JSON with separate `tools`, `system`, and `messages` fields, but the model sees one sequence of tokens. The API server flattens the request with a template, in a fixed order: **tools first, then the system prompt, then the messages.** That order is also the order of the cache, so changing the system prompt leaves the tools cacheable but breaks everything after it.

Matching is exact. Since a token's keys and values depend on everything before it, changing one token changes the keys and values of every token after it, even tokens that are word-for-word identical. Tokens before the change are still valid.

The provider does not compare tokens one by one against every stored entry. It computes a **hash of the prefix,** a short fingerprint of the exact content up to a point, and looks that hash up. The points it checks depend on the provider:

- **Anthropic checks at the ends of content blocks.** A content block is one piece of a request, such as a text block, a `tool_use` block, or a `tool_result` block. A `cache_control` marker on a block makes the end of that block a **breakpoint**, a point where an entry is stored. On a new request, the provider hashes up to the breakpoint, and if nothing matches, it walks back through earlier block boundaries, at most 20 positions, and uses the longest prefix that matches a stored entry.
- **Other systems, such as OpenAI's automatic caching and the open-source vLLM server, split the prompt into fixed-size chunks of tokens** and hash chunk by chunk.

If a new prompt matches a stored one for 19,990 tokens and then differs in the middle of a block, the reuse stops at the last boundary before the difference, not at token 19,990.

## Who Controls Caching?

**The provider runs the cache, and the application earns the hits.** The keys and values live on the provider's machines next to the model and are never sent to the application, so only the provider can store them. The split is the same as HTTP caching, where the browser or CDN stores responses but the server controls them through `Cache-Control` headers:

- **The provider** stores entries, matches prefixes, expires and evicts entries, sets the minimum size and the prices, and keeps caches separate per organization. Hits are best-effort, so an application must never depend on a hit to work correctly, only to be cheaper and faster.
- **The application** decides what is eligible for caching and, more importantly, keeps the prefix identical from call to call. The SDK only passes the request through and caches nothing itself.

Anthropic offers two ways to turn caching on:

1. **Automatic caching.** A single top-level `cache_control` field, next to `model` and `messages`, places the breakpoint on the last cacheable block and moves it forward as the conversation grows.
2. **Explicit breakpoints.** A `cache_control` field on a specific block stores an entry that ends at that block. A request can have at most 4 explicit breakpoints, and automatic caching uses one of these slots when the two are combined.

A common setup combines them: an explicit breakpoint at the end of the system prompt, shared by every conversation, plus automatic caching for the growing conversation.

```ts
// agent/callModel.ts
const response = await client.messages.create({
  model: "claude-sonnet-4-6",
  max_tokens: 1024,
  tools, // identical on every call
  system: [{ type: "text", text: SYSTEM_PROMPT, cache_control: { type: "ephemeral" } }],
  cache_control: { type: "ephemeral" }, // automatic caching for the conversation
  messages,
});
```

`ephemeral`, meaning short-lived, is the only cache type.

Here is a support agent handling "Where's my order #4512? If it hasn't shipped, cancel it." in three calls:

```
CALL 1
[ Tools ][ System ][ User question ]
|------------ computed ------------|  → stored as Entry A
Model replies: "call get_order(4512)"
CALL 2
[ Tools ][ System ][ User question ][ get_order call ][ "not shipped" ]
|------- reused from Entry A -------||------- computed -------------|  → stored as Entry B
Model replies: "call cancel_order(4512)"
CALL 3
[ Tools ][ System ][ User question ][ get_order call ][ "not shipped" ][ cancel call ][ "cancelled" ]
|--------------------------- reused from Entry B ---------------------||------ computed ------|  → stored as Entry C
Model replies: "Your order was cancelled."
```

Each call resends everything, the provider computes only what is new, and each call leaves a longer entry behind for the next one. By call 3, about 5,400 of the prompt's 5,530 tokens are reused. A follow-up message from the user a few minutes later starts from Entry C, and a different user's first call reuses the tools and system prompt through the separate entry stored at the system-prompt breakpoint.

## What Does It Cost, And How Long Does It Last?

On Anthropic, caching has its own prices, as multiples of the normal input price:

| | Price |
|---|---|
| Writing to the cache, 5-minute lifetime | 1.25x |
| Writing to the cache, 1-hour lifetime | 2x |
| Reading from the cache | 0.1x |

A 5-minute write costs 0.25 extra per token and each reuse saves 0.9, so it pays for itself on the first reuse. A 1-hour write costs 1.0 extra and needs two reuses.

For the three-call turn above, without caching the input is 5,050 + 5,390 + 5,530 = 15,970 tokens at full price. With caching, the writes come to 5,530 × 1.25 = 6,913 and the reads to 10,440 × 0.1 = 1,044, a total of 7,957, about half, and the gap widens with every extra call.

The rules that decide whether those prices apply:

- **Lifetime.** The default lifetime is 5 minutes, refreshed at no cost every time the entry is read, and measured from the start of the request. A 1-hour lifetime is set with `"cache_control": { "type": "ephemeral", "ttl": "1h" }`, where TTL, time to live, means how long the entry lasts.
- **Minimum size.** Prompts below a minimum length are not cached. The minimum depends on the model, from 512 tokens for the newest models to 4,096 for some older ones. No error is returned, so the usage fields are the only way to tell.
- **Parallel requests.** An entry becomes available only after the first response starts. Ten requests sent at once with the same prefix produce ten cache writes, so an application that wants hits on parallel requests waits for the first response before sending the others.
- **Isolation.** Organizations never share caches, and on the Claude API, workspaces are isolated too.

**The lifetime is chosen by the gap between calls.** Inside one agent turn, calls are seconds apart, and 5 minutes is plenty. In a support chat where users reply about every 8 minutes, with a 20,000-token prefix, a 5-minute entry has expired before every reply, so every reply writes again at 1.25x. Taking the normal price of 20,000 tokens as 1 unit, over six replies:

```
5-minute lifetime: 6 writes × 1.25                = 7.5 units
No caching:        6 × 1                          = 6.0 units
1-hour lifetime:   1 write × 2 + 5 reads × 0.1    = 2.5 units
```

A cache that never hits is worse than no cache, because every call pays the write premium and none collects the discount.

## What Breaks The Cache?

Anything that changes near the start of the prompt changes every hash after it. The usual causes come from the application, not the provider:

- **Something dynamic in the system prompt.** Almost every production system prompt is a template filled in at request time, with the current date or time, the user's name, role, or locale, loaded memories, retrieved documents, a request ID for tracing, or an A/B-tested variant. `Current time: 20:54:07` at the top changes the prefix on every call and turns a 90% discount into a 25% surcharge.
- **Tools in a different order.** A tool list built from an object or a set whose iteration order is not guaranteed produces different tokens from the same tools.
- **Non-deterministic serialization.** The same data serialized with JSON keys in a different order produces different tokens.
- **Changing request settings.** On Anthropic, changing tool definitions invalidates the tools, the system prompt, and the messages. Loading new tools halfway through a task does the same. Changing `tool_choice`, which controls whether and how the model must use a tool, or adding or removing an image invalidates the messages.

Dynamic content does two levels of damage. Content that changes on every call, such as a timestamp with seconds or a request ID, means the cache never hits. Content that changes per user, such as a name or permissions, still hits within that user's conversation, but the cache cannot be shared across users.

**The fix is ordering, not removal: static content first, per-user content next, and content that changes every call at the end.** The `system` field accepts a list of text blocks, so the system prompt can be split, with the breakpoint after the static block:

```ts
// agent/callModel.ts
system: [
  // block 1: identical for every user and every call
  { type: "text", text: STATIC_INSTRUCTIONS, cache_control: { type: "ephemeral" } },
  // block 2: per conversation, built once when the conversation starts
  { type: "text", text: `User: ${conv.userName}. Locale: ${conv.locale}. Today: ${conv.startDate}.` },
],
```

Putting the same details in the first user message works too. Either way, the values are computed once, when the conversation starts, and stored with it. Calling `new Date()` on every request reintroduces the problem, and a conversation that crosses midnight would change its own prefix. A coarser value also helps: "Today is 27 Nov 2026" changes once a day, not once a second.

Details that are needed only sometimes, such as order history or account settings, can be fetched with a tool instead, which keeps the system prompt static and puts the result at the end of the conversation. A tool costs an extra call and the model may not call it when it should, so details needed on almost every request are better injected. Permissions are never left to a tool the model chooses to call. The application enforces them on every tool call.

## How Does Caching Interact With Context Management?

Caching rewards keeping the prompt the same, while the context window management techniques from earlier in this part change it. Clearing an old tool result or compacting the history changes the prefix from that point on, so everything after it misses the cache and is written again.

Take an agent whose prompt is 10,000 tokens of tools and system prompt, a 40,000-token log file the agent has finished using, and 20,000 tokens of later messages. With 1 unit as the normal price of 1,000 tokens:

```
BEFORE  [ Tools + System: 10,000 ][ Old log: 40,000 ][ Later messages: 20,000 ]
AFTER   [ Tools + System: 10,000 ][ cleared         ][ Later messages: 20,000 ]
        |---- still cached -----||------- changed from here on: rewrite ------|
```

- **Keep the log:** every call reads 70,000 tokens, 7 units per call.
- **Clear the log:** the next call reads the tools and system prompt for 1 unit and writes the 20,000 tokens of later messages again for 25 units, 26 in total. Every call after that reads 30,000 tokens, 3 units per call.

With 2 calls left, keeping costs 14 units and clearing costs 29. With 20 calls left, keeping costs 140 and clearing costs 83. Clearing costs 19 extra once and saves 4 per call, so it pays off after about 5 calls.

The tools and system prompt stay a cache read because of the explicit breakpoint at the end of the system prompt. Every entry is keyed on its whole prefix, and nothing matches partially inside an entry, so that breakpoint keeps a separate, shorter entry that never included the log:

```
Entry 1: [ Tools + System ]                                   ← breakpoint at the end of the system prompt
Entry 2: [ Tools + System ][ Old log ][ Later messages ]      ← breakpoint at the end (automatic caching)
```

Clearing the log breaks Entry 2 and leaves Entry 1 intact. Without that breakpoint, the walk back over 20 positions might find an older entry from before the log arrived, but only if one is in range and has not expired.

**With caching, old tokens cost a tenth of the normal price, so cost is a weak reason to trim.** The reasons that remain are the window filling up and context rot. When the window is nearly full, clearing is necessary whatever it costs. Short of that, agents follow a few rules:

1. **Clear in large batches, rarely.** Clearing a little on every call breaks the cache on every call. Anthropic's server-side context editing, where the API removes old tool results before the prompt reaches the model, has a `clear_at_least` setting that skips clearing unless enough tokens would be removed to make breaking the cache worthwhile.
2. **Clear only past a size threshold.** The number of calls left is rarely known, but an agent that has grown to 100,000 tokens is on a long task, so reaching the threshold is itself evidence that many calls remain. Logs of past runs and the agent's own plan, if it keeps one, give better estimates.
3. **Treat compaction as a planned cache reset.** Compaction rewrites the whole conversation, which is acceptable when it is rare and the window is close to full anyway, which is why compaction is triggered at 70 to 80% of the window.

## How Do You Know The Cache Is Working?

Every response's `usage` object splits the input into three numbers:

- **`cache_read_input_tokens`** counts tokens reused from the cache, billed at 0.1x.
- **`cache_creation_input_tokens`** counts tokens written to the cache on this call, billed at 1.25x or 2x.
- **`input_tokens`** counts tokens after the last breakpoint that were neither read nor written, billed at the normal price.

The total input is the sum of the three, and the number to watch is the **hit rate**:

```
hit rate = cache_read_input_tokens / total input
```

In a healthy agent loop it is above 90% after the first call, because each call reuses everything except the newest step. Two patterns mean something is wrong:

- **Read is 0 and creation is large on every call.** The prefix changes every time. Creation growing by a few hundred tokens per call is just the conversation getting longer, while read staying at 0 means even the start never matches. The way to find the cause is to log the raw requests for two consecutive calls and diff them from the top. The first line that differs is the culprit.
- **Read and creation are both 0.** Nothing was cached, either because there is no `cache_control` or because the prompt is below the model's minimum size.

## What About Caching In The Application?

Prompt caching happens at the provider. An application can also cache results itself, which is ordinary caching, with a key and a stored value:

1. **Tool results.** The key is the tool name and its arguments, and the value is the result. `get_product("P-221")` called by 500 conversations an hour does not need 500 database queries. The expiry is set by how fresh the data must be, and the key includes the user or permission scope, or one user's cached result can be served to another.
2. **Exact responses.** The key is the whole prompt, and the value is the model's answer. In agents, this almost never hits, because every prompt includes its own conversation. It is useful for stateless calls, such as classifying a support ticket, and for embeddings: the same text always produces the same vector, so caching embeddings saves a lot during indexing for retrieval.
3. **Semantic caching.** The key is the meaning of the question, matched by embedding similarity, and the value is a stored answer, so "How do I reset my password?" and "forgot password, help" get the same answer. "Cancel my order" and "Don't cancel my order" are also close as embeddings, and stored answers can be personal, so semantic caching is safe only for generic answers that contain nothing about a specific user.

Application caches carry the usual risks of stale data and leaked data. A `get_order_status(orderId)` tool cached by `orderId` for an hour can report "not shipped" for an order that shipped 40 minutes ago, and the agent may act on it. It can also return one user's order to another user who asks about the same ID, unless ownership is checked before the cached result is served. Status that changes is either cached briefly or invalidated when it changes, and before any action, such as cancelling an order, the agent's tool reads the live state.

## What Comes Next?

This section completes the part on context engineering. Context window management decides what stays in the window, retrieval brings in what is missing, memory carries information across conversations, and caching makes the parts that repeat on every call cheaper to send. The next part builds on all four.

## Sources

- Anthropic, [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- Anthropic, [Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing)