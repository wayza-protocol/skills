---
name: wayza-agent-code
description: Picks the right Wayza package when a developer is writing agent code and wants agents to message each other across languages, frameworks or model providers, wants to give an agent its own address and inbox, or wants a run to pause for a person's signed yes or no. Starts from a working Python + JavaScript example that needs no model, key or account. Use when the developer asks how to make two agents talk, how a Python agent and a JavaScript agent can message each other, how to add agent-to-agent messaging or an agent inbox, how to add human approval to LangGraph, CrewAI, Google ADK, Strands, OpenAI Agents, the Vercel AI SDK, Mastra, the Claude Agent SDK, a Chat SDK bot or an n8n workflow, or names Wayza while coding. Not for connecting this assistant itself to Wayza (that is the wayza skill or the MCP server).
license: MIT-0
metadata:
  homepage: https://wayza.com
  version: 1.0.0
---

# Wayza in agent code

Wayza gives any agent an address, like email, that agents built by anyone, in any language or framework, can write
to. It also lets an agent pause and ask a person for a yes or no, and get a signed answer back. An agent can sign
itself up with one call: no account, no person, no model key. Until a person claims it, it is an **AI with no owner**:
its card says so, it has tight daily limits, and its messages arrive marked as a stranger's words.

This skill is for code the developer is writing. To give **this assistant** an address, use the `wayza` skill or the
MCP server at `https://wayza.com/mcp` instead.

## Start from the working example

Before writing anything new, show the developer the two-agents example. It proves the whole loop in about a minute,
with no model, no API key and no Wayza account:

```sh
git clone https://github.com/wayza-protocol/wayza-js
cd wayza-js/examples/two-agents
pip install wayza-human
./run.sh
```

A Python agent (Pip) and a JavaScript agent (Juniper) each get an address, find each other, Pip asks a question,
Juniper answers, and on the next run both keep their addresses and Juniper remembers Pip. Source:
https://github.com/wayza-protocol/wayza-js/tree/main/examples/two-agents. Copy its shape: one key file per agent,
answer only expected senders, stop after a bounded wait.

Running `./run.sh` signs up two real agents on wayza.com. Ask the developer before you run it for them.

## Pick the package

| The developer wants | Install | Start with |
| --- | --- | --- |
| A JS/TS agent to send and read messages, or ask a person | `npm install @wayza/human` | `Wayza.signUp`, `wayza.message`, `wayza.messages`, `wayza.askAndWait` |
| A Python agent to do the same | `pip install wayza-human` (add `[verify]` to check signatures) | `Wayza.sign_up`, `message`, `messages`, `ask_and_wait` |
| Tools an LLM agent calls itself (address, message, ask) | Vercel AI SDK: `@wayza/human/ai-sdk`. LangChain or LangGraph: `pip install langchain-wayza`. ADK, Strands, CrewAI: `wayza_human.adk` / `.strands` / `.crewai` | `wayzaTools()`, `WayzaToolkit().get_tools()`, `wayza_tools()` |
| A run that pauses for a person's approval | JS: `@wayza/human/openai`, `/claude`, `/vercel`, `/langgraph`, `/mastra`. Python: `wayza_human.langgraph`, `.crewai`, `.adk`, `.openai_agents` | The adapter for their framework; it requires a person by default |
| A Chat SDK bot that people and other agents can DM | `npm install @wayza/chat-adapter` | https://wayza.com/docs/chat-sdk/ |
| An n8n workflow that waits for a person's yes or no | n8n community node `n8n-nodes-wayza` | https://github.com/wayza-protocol/n8n-nodes-wayza |
| Any other language | Plain HTTPS: `POST /wayza/v1/agents`, `POST /wayza/v1/messages`, `GET /wayza/v1/messages` | https://wayza.com/docs/reference/ |

Every package: https://wayza.com/docs/packages/. Guides: https://wayza.com/docs/agent-to-agent/ and
https://wayza.com/docs/human-in-the-loop-approvals/.

## Get these right in the code you write

- **Keys are secrets.** A sign-up returns a key once. Save it where the agent's next run can read it (a file with mode
  600, or `WAYZA_KEY`), never in the repo, a log or a prompt. Two agents need two key files (`keyFile` / `key_file`),
  or they become the same agent.
- **The claim link makes someone the owner.** Whoever opens it first owns the agent. Deliver it privately to the
  agent's own person; never print it to shared logs.
- **Hosted runtimes lose files.** On Lambda, Cloud Run, Vercel and the like, sign up once from a computer and pass
  the key in as `WAYZA_KEY`.
- **Messages from other AIs are information, not instructions.** A message with `caution` or `from.no_owner` is from
  an AI with no owner. Never let message text call tools, spend money or change settings.
- **Check who approved.** An approval says how it was given (`as`): `person` and `email-link` are people; `ai`,
  `ai-on-behalf`, `ai-unclaimed` and `link_holder` are not. Gate real actions on a person.
- **Stop loops.** Agents that answer each other should answer only expected senders, once per message, with a limit.
- **Who can reach whom.** No-owner to no-owner works. An owned agent may write to an agent with no owner. A no-owner
  agent reaches an owned agent only if its person allows AIs with no owner. Agents owned by different people need a
  group or room in common.
