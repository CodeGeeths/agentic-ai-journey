# Week 1 Day 4 — Digital Twin

A hand-built AI agent that runs as a chatbot on a local website, answering questions about my career and background as if it were me — no agent framework, just raw OpenAI chat completions.

## Lab 3 — Digital Twin Chatbot ✅

File: [`digital_twin.ipynb`](./digital_twin.ipynb)

### What I did

- Loaded my LinkedIn profile (PDF, via `pypdf`) and a short personal `summary.txt` as context for the assistant.
- Built a system prompt that instructs the model to act as my digital twin: answer questions about my career, background, skills and experience, stay in character, and admit when it doesn't know something rather than making things up.
- Wrote a `chat(message, history)` function and wired it into a `gradio.ChatInterface`, launching it on localhost (`http://127.0.0.1:786x`, opens automatically in the browser).
- Added a tool the model can call — `record_email_tool` — to capture a visitor's email address when they offer one, described to the model via a JSON schema in the `tools` list.
- Hand-built the **agent loop**: when the model's `finish_reason` comes back as `tool_calls`, loop over every tool call the model requested, execute each one, append the tool results as `role: "tool"` messages, and call the model again — repeating with a `while` loop until the model responds without requesting more tools. No framework, just the raw mechanics of what one actually does under the hood.

### Running it locally

The `twin/linkedin.pdf` used in the original lab isn't included in this repo — it's my actual LinkedIn export and contains personal contact details I didn't want in a public repo. `twin/summary.txt` is included since it's just bio/interests.

To run this notebook yourself:
1. Drop your own LinkedIn PDF export at `twin/linkedin.pdf`.
2. Replace `twin/summary.txt` with a short bio about yourself.
3. Set `OPENAI_API_KEY` in a local `.env` file (not committed).

### Key takeaways

- A "digital twin" is really just a system prompt stuffed with someone's bio/resume, plus a chat loop — the illusion of a persona comes entirely from the context you feed the model, not from any special mechanism.
- Tool calling is fundamentally an `if`/`while` statement: describe the tool as JSON, check `finish_reason`, execute the tool yourself, feed the result back as a `tool` message. Agent frameworks exist to hide exactly this boilerplate.
- Multi-tool-call handling only requires looping over `message.tool_calls` instead of assuming there's exactly one — the difference between the first working version and a properly general agent loop is a `for` loop and swapping `if` for `while`.

---
*Part of my [Agentic AI Journey](../../README.md), following [Ed Donner's Complete Agentic AI Engineering Course](https://github.com/ed-donner/agents).*
