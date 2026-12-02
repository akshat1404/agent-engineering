# Part 3: Tool Use

## What Is A Tool?

A model never calls anything itself. "The model calls a tool" is shorthand for what actually happens: the model writes a request, and the application decides whether to act on it.

> **A tool is a capability the application exposes to the model, described in text. It either reads something or writes something. The model requests it by name with arguments, and the application decides whether to carry it out.**

Each part of that definition matters:

- **Described in text.** As covered in the section on tool calling, a tool has two halves. The definition, made of a name, a description, and an input schema (the definition of the arguments it accepts), goes to the model. The implementation, the actual code, stays in the application. The model chooses a tool from the definition alone and never sees the code.
- **Reads or writes.** A read tool fetches information and changes nothing, such as `get_order_status` or `search_docs`. A write tool changes something, such as `cancel_order` or `send_email`. A read tool can safely run twice. A write tool cannot, which matters for retries and error handling later in this part.
- **By name with arguments.** The model does two jobs on every tool call. It picks the capability that matches the task, and it fills in the arguments, such as `{"orderId": "4512"}`. Either job can go wrong on its own.
- **The application decides.** Because the model only requests, the application can check the arguments, refuse, ask a human first, or run something different. The responsibility for what a tool does sits with the application, not the model.

Some providers also offer server tools, such as Anthropic's web search tool, which run on the provider's side instead of in the application. The model still only requests them. The difference is who carries out the request.

## Where Can A Tool Call Go Wrong?

A tool call passes through four stages, and each can fail in its own way:

1. **Choosing.** The model picks the wrong tool, or no tool when one was needed. This is a problem with how the tool is designed, named, and described.
2. **Filling in arguments.** The model picks the right tool but sends bad arguments, such as a missing field, a wrong type, or an ID it made up. This is a problem with the input schema and with validating arguments before running anything.
3. **Running.** The tool itself fails or misbehaves: an API times out, a service returns an error, or a write runs twice. This is a problem with execution and error handling.
4. **Reusing.** The tool works in one agent but has to be rewritten for every other agent or app that needs it. This is an integration problem.

**The model is only as capable as the tools it is given, and a tool can fail at the description, the input, the execution, or the integration.**

## What Does This Part Cover?

Each section takes one of the four stages:

1. **Tool design** covers choosing: what one tool should do, how many tools to give an agent, and how to name and describe them so the model picks correctly.
2. **Schemas** cover arguments: defining inputs precisely, enforcing them, and validating what the model sends.
3. **Execution and error handling** covers running: timeouts, retries, write tools that must not run twice, and error messages the model can act on.
4. **MCP** covers reusing: the Model Context Protocol, the open standard for exposing tools once to any agent or app that supports it.

Two related topics belong to later parts. Asking a human before a risky write is a human-in-the-loop pattern, covered in Part 4. Instructions hidden inside tool results, known as prompt injection, are covered with guardrails and safety in Part 5.