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

## What Can A Tool Actually Be?

The implementation can be anything the application is able to run. The most common kinds are:

- **A function in the application's own code.** A TypeScript function that calculates a shipping cost or formats a date. Nothing leaves the process.
- **An API call.** A request to an internal service or a third-party API, such as a payments provider, a weather service, or the company's order service. Most production tools are this kind.
- **A database query.** A read or write against the application's database, usually wrapped in a function that controls exactly which query can run.
- **Code execution.** Running code the model wrote, such as a Python script that analyses a spreadsheet, inside a sandbox, an isolated environment where the code cannot touch anything outside it.
- **File and shell operations.** Reading files, editing files, or running terminal commands. Coding agents are built mostly from tools of this kind.
- **Another model call.** A tool that hands a task to a second model call or a separate agent and returns its answer, covered with multi-agent patterns in Part 4.
- **A step in the user interface.** In a browser-based agent, a tool can run on the client, such as reading what the user has selected on the page or showing a form and waiting for the user to fill it in.
- **A question to a human.** A tool such as `ask_user` whose implementation shows the question to a person and returns their answer.

From the model's side, all of these look identical: a name, a description, and an input schema going in, and a result coming back as text. A tool that calls an API is defined exactly like a tool that adds two numbers:

```ts
// tools/getWeather.ts
export const getWeatherTool = {
  name: "get_weather",
  description: "Get the current weather for a city. Returns temperature in Celsius and conditions.",
  input_schema: {
    type: "object",
    properties: { city: { type: "string", description: "City name, e.g. 'Mumbai'" } },
    required: ["city"],
  },
};
export async function getWeather({ city }: { city: string }) {
  const res = await fetch(`https://api.example-weather.com/current?city=${encodeURIComponent(city)}`);
  const data = await res.json();
  return `${data.tempC}°C, ${data.conditions}`;
}
```

The first export is the definition, sent to the model. The second is the implementation, which stays in the application and could be swapped for a database lookup or a cached value without the model ever knowing.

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