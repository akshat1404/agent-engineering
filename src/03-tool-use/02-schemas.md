# Schemas

## What Is An Input Schema?

Choosing the right tool is the model's first job on a tool call. Filling in the arguments is the second. The input schema is the part of a tool definition that lists the arguments the tool accepts, and the model fills them in from it.

The schema is written in JSON Schema, an open standard for describing the shape of JSON data:

```ts
input_schema: {
  type: "object",
  properties: {
    orderId: { type: "string", description: "The order number, e.g. '4512'" },
    reason: { type: "string", enum: ["damaged", "late", "changed_mind"] },
  },
  required: ["orderId"],
}
```

- **`properties`** lists each argument, with its `type` and a `description` the model reads.
- **`enum`** restricts an argument to a fixed set of values.
- **`required`** lists the arguments that must always be present.

## Is There A Standard Tool Format?

Every tool has the same three ingredients everywhere: a name, a description, and an input schema. On Anthropic's API, the name is limited to letters, numbers, underscores, and hyphens, up to 64 characters.

The input schema is the one standard part. Every major provider uses JSON Schema for tool arguments, though each supports most of it rather than every feature.

The wrapping around those ingredients differs by provider. The same tool on two APIs:

```ts
// Anthropic Messages API
{ name: "cancel_order", description: "Cancel an order...", input_schema: { type: "object", properties: { /* ... */ } } }
// OpenAI Chat Completions API
{ type: "function", function: { name: "cancel_order", description: "Cancel an order...", parameters: { type: "object", properties: { /* ... */ } } } }
```

No file or location is required. A tool definition is data placed in the request's `tools` array, so it can live in any file, be built at runtime, or be generated. A common approach is to write the schema once with a validation library such as Zod, a TypeScript library for describing and checking the shape of data, and convert it to JSON Schema, so one definition both describes the tool to the model and validates the arguments in the application. A real cross-provider format for tools does exist in MCP, covered in the last section of this part.

## Does The Model Always Follow The Schema?

By default, no. The model reads the schema and writes arguments that should fit it, but it writes them as text, the same way it writes everything else, and nothing forces that text to match.

Take the request "Cancel my last order, it arrived broken." Four things can go wrong with the schema above:

1. **A made-up value.** The model has no order number yet, but `orderId` is required, so it may produce a plausible-looking one. If that ID belongs to another order, the wrong order is cancelled.
2. **A value outside the enum.** The user said "broken", and the model sends `"reason": "broken"` instead of `"damaged"`.
3. **The wrong type.** `"orderId": 4512` as a number instead of a string.
4. **A missing required field.** No `orderId` at all.

The last three are shape problems: the arguments do not match the schema. The first is different. `{"orderId": "4519"}` matches the schema exactly and is still wrong. **No schema can catch a well-formed but wrong value**, so that one is a design problem.

## How Should Arguments Be Designed?

**The model is never asked for a value it cannot know.** If the agent needs the user's last order, it gets a tool such as `get_recent_orders`, so the ID comes from a tool result instead of a guess.

**The model is never asked for a value it should not decide.** A `cancel_order` tool that takes `{ userId, orderId }` lets the model decide whose order is cancelled. A user can type someone else's ID, an instruction hidden in a document or tool result can supply one, or the model can mix up two IDs from earlier in the conversation, and each of these is a schema-valid call that cancels another person's order. The problem is authority more than sensitivity: identity and permissions belong to the application, which already knows who is logged in from the authenticated session.

```ts
// tools/cancelOrder.ts
// The model sends only { orderId, reason }. userId comes from the session, never from the model.
export async function cancelOrder(args: { orderId: string; reason: string }, ctx: { userId: string }) {
  const order = await db.orders.find(args.orderId);
  if (!order || order.userId !== ctx.userId) {
    return { is_error: true, content: "No order with that ID belongs to this user." };
  }
  // ...cancel it
}
```

The ownership check matters too. Even `orderId`, which the model is allowed to choose, is checked against the logged-in user before anything happens.

## What Happens When The Arguments Are Invalid?

Say the model sends `{"orderId": "4512", "reason": "broken"}` and the call reaches the application unchanged. There are three options:

1. **Run it anyway.** Bad data goes into the system. At best the order service rejects it with an unclear error, and at worst `"broken"` is stored and breaks everything that expects three values.
2. **Silently fix it**, changing `"broken"` to `"damaged"`. That works for an obvious synonym, but the application is then guessing what the model meant, which does not scale and hides the problem.
3. **Reject it and tell the model.** The application does not run the tool and returns a `tool_result` with `is_error: true`, such as `Invalid reason "broken". Allowed values: damaged, late, changed_mind.`

**Invalid arguments are rejected before anything runs, with an error message the model can act on.** Given what was wrong and what is allowed, the model can call again with `"damaged"`.

A confirmation step for write tools, where a person sees the details before an action runs, is also good practice and is covered as human-in-the-loop in Part 4. It does not replace rejecting invalid calls, because some agents run with no person present.

## Can The Provider Enforce The Schema?

On Anthropic's API, adding `strict: true` to a tool definition guarantees that the model's arguments match the input schema:

```ts
{
  name: "cancel_order",
  description: "Cancel an order...",
  strict: true,
  input_schema: { /* ... */ },
}
```

Anthropic calls the technique grammar-constrained sampling. The model writes arguments one token at a time, picking each token from a set of probabilities, as covered in Part 1. In strict mode, tokens that would break the schema are removed from the options before each pick. After `"reason": "`, the only tokens available are ones that can spell `damaged`, `late`, or `changed_mind`, so `"broken"` cannot be written. The tool's name is always valid too.

Strict mode has two costs:

1. **Only a subset of JSON Schema is supported**, so some schema features cannot be used in strict tools.
2. **The schema is compiled before use.** Anthropic compiles the input schema into a grammar and caches it for up to 24 hours since its last use, so the first request with a new schema is slower than later ones.

Of the four failures above, strict mode removes three: values outside the enum, wrong types, and missing required fields. The made-up order ID remains.

## Why Validate If The Schema Is Enforced?

A schema describes the shape of a value, not whether it is the right value. It can say `orderId` is a string, but not which string is acceptable. The application still checks, before running anything:

1. **Existence and ownership.** The order exists and belongs to the logged-in user.
2. **Business rules.** An order that has already shipped cannot be cancelled.
3. **Rules a schema cannot express well.** A refund is not larger than the order total, a delivery date is in the future, or two fields are consistent with each other.

Validation also covers what strict mode does not reach: tools defined without it, providers without an equivalent, and schema features outside the supported subset.

**Strict mode guarantees the shape. The application guarantees the meaning.** Every check that fails returns an error the model can act on, as with invalid arguments above.

## What Comes Next?

With the right tool chosen and valid arguments in hand, the tool runs. The next section covers what can go wrong while it runs: timeouts, failures, retries, and write tools that must never run twice.

## Sources

- Anthropic, [Strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)
- Anthropic, [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [JSON Schema](https://json-schema.org/)