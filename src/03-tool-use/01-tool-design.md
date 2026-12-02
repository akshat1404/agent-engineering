# Tool Design

## What Does The Model Know About A Tool?

When the model decides which tool to call, it has exactly three things for each tool: the name, the description, and the input schema. It never sees the code. **Whether a tool is used correctly depends entirely on how well those three pieces of text explain it.**

That makes tool design different from API design. A REST API is written for a developer who reads the documentation once and then writes code against it. A tool definition is read by the model on every call, costs input tokens every time, and is the only information the model has when it chooses.

## How Big Should One Tool Be?

Take a calendar agent and the request "Set up a 30-minute meeting with Priya next week." Two tool sets could support it:

- **Set A:** `list_users`, `list_events`, `create_event`
- **Set B:** `schedule_event(attendees, duration, earliest_date)`, which finds a free slot and books it

Set A mirrors a typical backend, one tool per endpoint. With it, the agent calls `list_users` to find Priya, calls `list_events` for both calendars, scans the events for a gap, and calls `create_event`. That is at least three calls, each resending the whole context, with a week of raw events for two people sitting in the context so the model can look for a free slot. Finding a free slot is plain logic that code does exactly, and a model scanning a list of events can miss an overlap.

With Set B, the agent makes one call, and the application's code does the deterministic part.

**Tools are designed around the task the agent is trying to do, not around the application's API endpoints.** A backend having `/users`, `/events`, and `/events/create` does not mean the agent should see three tools. Anthropic's guidance on writing tools uses this exact example, and two more of the same kind:

- Instead of `list_users`, `list_events`, and `create_event`, a `schedule_event` tool that finds availability and schedules an event.
- Instead of `read_logs`, a `search_logs` tool that returns only the relevant log lines.
- Instead of `get_customer_by_id`, `list_transactions`, and `list_notes`, a single `get_customer_context` tool.

The reasoning given is that more tools do not always lead to better outcomes: an agent's context is limited, while computer memory is cheap, and too many overlapping tools distract an agent from efficient strategies.

## How Should Tools Be Named?

An agent connected to Jira, Asana, GitHub, Slack, and Google Drive can easily end up with several tools that all do some form of search. Five tools named `search` give the model no way to choose between them, and the API would reject them anyway, because tool names in one request must be unique.

**Namespacing puts the service, or the area, into the tool's name:** `jira_search`, `github_search`, `slack_search`. Anthropic recommends grouping related tools under common prefixes to mark the boundaries between large numbers of tools, and reports that even the choice between prefix-based names (`jira_search`) and suffix-based names (`search_jira`) had measurable effects in their tool-use evaluations. The practical rule is to pick one style, test it, and use it consistently. MCP clients and agent frameworks often add a service prefix automatically for the same reason.

## What Goes In A Description?

Namespacing fixes duplicate names, but it does not settle every choice. "Find the bug report about the login timeout" could plausibly be a Jira issue or a GitHub issue, and only the descriptions can tell the model which.

Compare two descriptions for the same tool:

```
Searches Jira.
```

```
Search Jira issues (bugs, tasks, stories) by text, status, or assignee. Use this for bug reports and work tracking. For source code or pull requests, use github_search instead. Returns up to 20 issues with key, title, status, and assignee.
```

The second one helps the model with everything it has to do. A good description answers four questions:

1. **What does the tool do?** "Search Jira issues (bugs, tasks, stories)."
2. **When should it be used, and when should a different tool be used instead?** "Use this for bug reports and work tracking. For source code or pull requests, use github_search instead."
3. **What does it accept?** "By text, status, or assignee." The exact arguments belong in the input schema, covered in the next section, but the description gives the overview.
4. **What does it return?** "Up to 20 issues with key, title, status, and assignee," including the limit.

The "when not to use it" line matters wherever tools overlap. Choosing a tool is a comparison across every description, and wrong choices happen where two descriptions match the same request. Saying where one tool ends and which tool covers the rest draws that boundary. It is also knowledge only the application's builders have: whether a team tracks bugs in Jira or in GitHub is a fact about that organization, and the model cannot infer it. A tool that overlaps with nothing, such as a lone `get_weather`, does not need the line.

Descriptions are written for a reader who has never seen the system, because that is the model's position on every call. The effect is large: Anthropic reports that Claude Sonnet 3.5 reached state-of-the-art performance on SWE-bench Verified, a benchmark of real GitHub issues that a coding agent has to fix, after precise refinements to its tool descriptions.

## What Should A Tool Return?

The user asks "Find the bug report about the login timeout, and tell me who's working on it." The search finds the issue, and the application could return it in two ways:

```json
{"id": "a3f9c2e1-7b4d-4e8a-9f21-0c5d8e7b6a43", "assignee_uuid": "5e2b9d10-…", "status_id": 3}
```

```json
{"key": "AUTH-142", "title": "Login times out after 30s on slow networks", "status": "In Progress", "assignee": "Priya Sharma"}
```

With the first result, the model cannot answer "who's working on it?". It has to make another call to turn the assignee ID into a name, or guess. Long random identifiers also invite copying mistakes when the model passes them to the next tool. Anthropic advises against returning low-level identifiers such as UUIDs, image URLs, and MIME types, and reports that replacing arbitrary alphanumeric IDs with meaningful language improved precision in their retrieval tasks.

When a later tool does need an identifier, such as `update_issue`, the result includes a readable one like `AUTH-142` if the system has one, or includes the ID alongside the readable fields, never instead of them. Anthropic also suggests a `response_format` parameter with values such as `"concise"` and `"detailed"`, so the agent can ask for the short, readable version or the full version with IDs for follow-up calls.

**A tool returns what the model needs to understand the result and take its next step, in words it can read.**

## How Much Should A Tool Return?

The user asks "Show me the login-related bugs," and the search matches 4,000 issues. Returning all of them would flood the context. Returning a silent subset would mislead the model into thinking that subset was everything.

A tool that can return a lot returns three things:

```
Found 4,000 issues matching "login". Showing the 20 most recently updated.
Narrow the search with status, assignee, or a date range.
1. AUTH-142  Login times out after 30s on slow networks  (In Progress, Priya Sharma)
2. AUTH-139  ...
```

1. **A capped page of results.** A small page, such as 20, keeps the result readable. A hundred full issues can run into thousands of tokens that are resent on every later call.
2. **The total count.** "4,000 matches" tells the model the search was too broad.
3. **How to narrow or get more.** The hint points the model at its next move: ask the user which area or status they mean, or call again with filters.

The tool cannot ask the user anything itself. It returns enough for the model to decide whether to ask, narrow the search, or answer with what it has. A hard limit on result size is a safety net on top of this: Claude Code limits tool responses to 25,000 tokens by default.

## What Happens With Too Many Tools?

Every tool definition is sent on every call, so tools have a cost before any of them is used. Anthropic gives a five-server example: GitHub with 35 tools (about 26,000 tokens), Slack with 11 (about 21,000), Sentry and Grafana with 5 each (about 3,000 each), and Splunk with 2 (about 2,000). That is 58 tools taking about 55,000 tokens before the conversation starts, and Anthropic reports seeing tool definitions take 134,000 tokens internally before optimization.

Too many tools cause two problems:

1. **Context bloat.** Tens of thousands of tokens of definitions crowd the window on every call, the window pressure and context rot from Part 2.
2. **Worse selection.** Anthropic's documentation states that Claude's ability to pick the right tool degrades once more than 30 to 50 tools are available.

There are three ways to reduce the number of tools the model sees:

1. **Consolidate.** Task-shaped tools, as in the calendar example, replace several endpoint-shaped ones.
2. **Load tools on demand.** Anthropic's tool search tool lets tools be marked for deferred loading. The model starts with a search tool and a few always-loaded tools, searches when it needs a capability, and only the matching definitions are added to the context. In Anthropic's evaluations with a large tool library, accuracy rose from 49% to 74% for Claude Opus 4 and from 79.5% to 88.1% for Claude Opus 4.5 with tool search enabled. Anthropic suggests it once definitions exceed about 10,000 tokens or more than 10 tools are available, and notes it helps less with small tool libraries.
3. **Split the work across agents.** Separate agents, each with a small set of tools for its own job, are covered with multi-agent patterns in Part 4.

## What Comes Next?

A well-designed tool gets chosen correctly. The next section covers the second job the model does on every tool call: filling in the arguments, and how input schemas and validation keep bad arguments from reaching the code.

## Sources

- Anthropic, [Writing effective tools for agents — with agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- Anthropic, [Introducing advanced tool use on the Claude Developer Platform](https://www.anthropic.com/engineering/advanced-tool-use)
- Anthropic, [Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)