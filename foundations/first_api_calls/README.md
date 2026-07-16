# Week 1 — Foundations

First step into Agentic AI: getting the environment working and making my first calls to an LLM through the OpenAI Python SDK.

## Lab 1 — First OpenAI API Calls ✅

File: [`first_api_calls.ipynb`](./first_api_calls.ipynb)

### What I did

- Loaded API keys from a `.env` file with `python-dotenv` and verified the OpenAI key was picked up correctly.
- Created an `OpenAI()` client and sent my first chat completion request using the standard `messages` format (`{"role": "user", "content": ...}`).
- Called three different model tiers and compared them:
  - `gpt-5.4-nano` — quick, cheap response to a simple prompt ("tell me a fun fact").
  - `gpt-5.4-mini` — asked it to generate a hard IQ-test-style question.
  - `gpt-5.4` — asked it to grade a separate model's answer to that question.
- Used `IPython.display.Markdown` to render model output nicely inside the notebook.
- Chained model outputs together — passing the response of one call into the prompt of the next — instead of treating each call in isolation.

### Exercise: step agentic chain

The lab's exercise was to chain three separate LLM calls end-to-end:

1. **Pick a business area** worth exploring for an Agentic AI opportunity → the model picked **procurement / vendor management**.
2. **Identify a pain point** in that area → **tail-spend procurement**: the messy, high-volume, low-value long tail of purchasing that's hard to control (unapproved vendors, duplicate spend, manual quote chasing, slow approvals).
3. **Propose an agentic solution** for that pain point → an **Autonomous Tail-Spend Procurement Orchestrator**: an agent that ingests requests from email/forms/ERP, checks vendors and contracts, collects and compares quotes, routes approvals, and follows up automatically — the kind of task that needs planning, memory, and exception handling, not just a simple workflow.

### Key takeaways

- The building block of every agent is still just a chat completion call — the "agentic" part comes from **chaining calls together**, where one model's output becomes the next model's input.
- Different model tiers (nano / mini / full) are useful for different jobs in a pipeline: cheap models for simple steps, stronger models for judgment calls like grading an answer..


---
*Part of my [Agentic AI Journey](../../README.md), following [Ed Donner's Complete Agentic AI Engineering Course](https://github.com/ed-donner/agents).*
