# Execution And Error Handling

## What Should Happen When A Tool Fails?

Tools fail all the time in production. An API returns a 500, a service is down, a query times out, a file does not exist. Every tool that talks to another system will fail sometimes, so failure is part of normal operation, not an edge case.

When the implementation of `get_order_status` throws, the agent loop has two options. It can let the error propagate, which crashes the loop and leaves the user with "Something went wrong." Or it can catch the error and send a `tool_result` back to the model with `is_error: true`, as covered in the section on tool calling. The second option lets the model recover: try again, try something else, or explain the problem to the user.

**A tool failure is returned to the model as a result, never allowed to crash the loop.**

## What Should The Error Message Say?

Passing the raw error through rarely helps. A bare `500 Internal Server Error`, a full HTML error page that runs to thousands of tokens, or a stack trace exposing file paths and hostnames tells the model nothing about what to do next, and a stack trace sent to the model can end up repeated to the user.

The application writes the error message, and it carries three things:

1. **What failed**, in plain words, keeping the API's own message when it is useful, such as "Order 4512 not found".
2. **Whether retrying could help**: a temporary outage, or a request that will never succeed.
3. **What to do instead**: retry shortly, ask the user to check the order number, or tell the user the service is down.

```
Order service is temporarily unavailable (HTTP 503). This usually resolves within a minute. Retry once; if it fails again, tell the user to try later.
```

Anthropic's guidance on writing tools makes the same point: error responses should give the model specific, actionable guidance rather than opaque error codes or tracebacks.

## What If A Tool Never Responds?

A service that hangs produces no error and no result. The model cannot act, because it is waiting for a `tool_result`, and the loop cannot continue, because it is waiting on the tool. Without a limit, the user waits forever.

Every tool that calls something outside the application's process gets a time limit, and reaching it is treated like any other failure:

```ts
// tools/getOrderStatus.ts
const res = await fetch(url, { signal: AbortSignal.timeout(10_000) }); // give up after 10 seconds
```

```
Order service did not respond within 10 seconds. It may be overloaded. Retry once; if it times out again, tell the user to try later.
```

The limit is set per tool. A status lookup that normally takes a fraction of a second can time out after a few seconds, while a report that normally takes a minute needs a longer limit.

**A timeout does not mean the action did not happen.** The application stopped waiting, but the server may have finished the work anyway. For a read tool that does not matter. For a write tool, it matters a great deal.

## Which Failures Should Be Retried, And By Whom?

Some failures are temporary, and the same request succeeds a moment later:

- **429 Too Many Requests** means the service's rate limit was reached. Retrying immediately fails again, but retrying after a short wait usually works, and services often send a `Retry-After` header saying how long to wait.
- **500, 502, 503, and 504 errors, and timeouts**, are usually brief outages or overload.

Other failures are permanent, because the request itself is the problem, and sending it again gives the same answer:

- **400 Bad Request**: the arguments are invalid.
- **403 Forbidden**: the caller lacks permission.
- **404 Not Found**: the thing being requested does not exist.

Retries happen at two layers:

1. **The tool's code retries temporary failures automatically**, a couple of times, waiting longer between attempts, such as 1 second, then 2, then 4. This is called exponential backoff. The model should not handle these, because it has no way to wait, and every retry through the model is another full call with the whole context resent.
2. **When the code's retries run out, or the failure is permanent, the model decides**, using the error message. It might try a different approach, ask the user for a correct value, or explain that the service is down.

Short failures are absorbed by code before the model ever sees them, and the model makes the judgment calls with the information it needs.

Automatic retries are only safe for read tools. A write needs more care.

## What If A Write Runs Twice?

A `charge_card` call times out, the code retries, and the second attempt succeeds. But the first attempt went through on the payment provider's side, and the response never arrived. The customer is charged twice.

Making write calls sequential does not prevent this, because the calls here already were sequential. The first attempt timed out, so there was no response to wait for. **After a timeout, the application cannot know whether a write happened**, and waiting longer does not help, because the answer may never arrive.

The fix is an idempotency key. An operation is idempotent when running it twice has the same effect as running it once. The application creates a unique key for one specific action, sends the same key with every attempt of that action, and the receiving service remembers the keys it has processed. When it sees a key again, it returns the original result instead of acting again:

```ts
// tools/chargeCard.ts
await payments.charges.create(
  { amount, currency, customer },
  { idempotencyKey: `charge-${orderId}` }, // same key on every retry of this charge
);
```

Payment APIs such as Stripe support this through an `Idempotency-Key` header.

The key comes from the business action, such as `charge-${orderId}`, not from a random value created per call. A key derived from the action also protects against the model deciding to call the tool a second time, because the second call carries the same key. A random key per call makes every call look new.

### Does This Only Apply To Payments?

No. Payments are the best-known case, but the idea applies to any write that must not happen twice: sending an email or a message, creating a ticket, booking a meeting, placing an order. Other APIs offer their own versions, such as the client tokens AWS accepts on calls that create resources.

Some writes are naturally idempotent. "Set order 4512's status to cancelled" or "delete this file" leaves the same end state however many times it runs. Others are not: "send this email", "create a ticket", and "add 500 to the balance" act again on every run.

An idempotency key is not a database feature. It is a value, usually a string, that the caller creates and sends, and the receiver decides what to do with it. When the service supports keys, it stores them on its side. When it does not, the application adds the protection itself, usually with a database table whose key column has a unique constraint, a rule that a column cannot hold the same value twice:

```sql
CREATE TABLE idempotency_keys (key TEXT PRIMARY KEY, created_at TIMESTAMPTZ DEFAULT now());
INSERT INTO idempotency_keys (key) VALUES ('email-881-resolution') ON CONFLICT DO NOTHING;
```

If the insert adds a row, the key is new and the action runs. If it adds nothing, the action already happened and is skipped. Where neither option is available, the fallback is to check before retrying: look up whether the charge, email, or ticket already exists.

**Every write tool is either naturally idempotent, uses the service's idempotency key, or deduplicates in the application's own code, and a write is never retried unless the repeat can be recognized or the first attempt is known to have failed.**

## What If Some Parallel Calls Fail?

The user asks "Where's my order 4512, and can I still return it?" The model needs three independent pieces of information, so it requests three tools in one response:

```
tool_use  id: toolu_A   get_order("4512")
tool_use  id: toolu_B   get_shipping_status("4512")
tool_use  id: toolu_C   get_refund_policy()
```

The application runs all three at once. `get_order` and `get_refund_policy` succeed, and `get_shipping_status` times out even after the code's automatic retries.

The application sends all three results back in the next message, with the failed one marked as an error:

```
tool_result  toolu_A                  { order details }
tool_result  toolu_B  is_error: true  "Shipping service did not respond within 10 seconds, even after retries. Tell the user shipping status is unavailable right now."
tool_result  toolu_C                  { refund policy }
```

This is required as well as useful. As covered in the section on tool calling, every `tool_use` needs a matching `tool_result` in the next message, so leaving out the failed one makes the request invalid. Sending the two successes along with the explained failure lets the model answer what it can, here the order details and whether the order can be returned, and say plainly that shipping status is unavailable right now. The model can also decide to try the failed tool once more on its own.

**One failed call does not fail the whole step.** Every call gets its result, and the failure carries enough explanation for the model to work around it.

## What Comes Next?

A tool that is well designed, receives valid arguments, and handles its failures is a good tool for one agent. The last section covers making a tool available to every agent that needs it, through the Model Context Protocol.

## Sources

- Anthropic, [Writing effective tools for agents — with agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- Anthropic, [Implement tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use)
- Stripe, [Idempotent requests](https://docs.stripe.com/api/idempotent_requests)