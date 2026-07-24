# Agent Orchestration with the OpenAI Agents SDK

Exploring the two ways multiple agents can be orchestrated together using OpenAI's `agents` SDK: coordinating them yourself in code, versus letting an LLM coordinate them via tools and handoffs.

## Lab — Joke Generator Orchestration ✅

File: [`openai.ipynb`](./openai.ipynb)

### What I did

**Orchestration via code**
- Spun up three `Agent`s with identical instructions ("tell a joke about computers") but different models (`gpt-5.4-nano`, `gpt-5.4-mini`, `gpt-5.4`).
- Ran all three concurrently with `asyncio.gather(Runner.run(...))` instead of awaiting them one at a time.
- Fed the three outputs into a fourth "evaluator" agent that rates each joke and picks a winner — the orchestration logic (who runs, in what order, what happens to the output) lives entirely in my own Python code.

**Orchestration via LLM (tools)**
- Converted the same three joke-generating agents into callable tools with `agent.as_tool(tool_name=..., tool_description=...)`.
- Wrote a custom `@function_tool` (`push_tool`) that posts a message to the [Pushover](https://pushover.net/) API, so the winning joke can be pushed to my phone.
- Built a single `JokeEvaluator` agent, gave it all four tools, and asked it to "choose the best joke and send it via tool" — this time the LLM itself decides which tools to call and when, rather than me sequencing it in code.

**Orchestration via handoffs**
- Wrapped the `JokeEvaluator` agent in a `handoffs` list and gave it to a new top-level `JokeHandler` agent.
- `JokeHandler` receives the request, and instead of doing the evaluation itself, hands the conversation off to `JokeEvaluator` to finish the job (evaluate + push) — full control of the conversation transfers to the second agent rather than being called as a subroutine.

### Setup

Requires `OPENAI_API_KEY` in a local `.env` file (not committed), plus `PUSHOVER_USER` and `PUSHOVER_TOKEN` if you want the push-notification tool to actually deliver — otherwise it'll just fail the HTTP call harmlessly.

### Key takeaways

- **Code orchestration vs. LLM orchestration is a spectrum, not a binary choice.** `asyncio.gather` gives full, predictable control over fan-out/fan-in; wrapping agents `as_tool()` trades that control for flexibility, letting the LLM decide the plan.
- **An agent-as-tool is just a function call that happens to be another agent underneath** — from the caller's perspective, `agent.as_tool()` looks identical to `@function_tool`.
- **Handoffs differ from tool calls in who stays in charge.** A tool call returns control to the caller; a handoff transfers the whole conversation to the other agent, which is why the same `JokeEvaluator` agent can be used as either a tool or a handoff target depending on how much control I want to give up.

---
*Part of my [Agentic AI Journey](../../../README.md), following [Ed Donner's Complete Agentic AI Engineering Course](https://github.com/ed-donner/agents).*
