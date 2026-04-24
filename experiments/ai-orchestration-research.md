# AI Agent Orchestration: Framework Landscape & Building Your Own Layer

> Research date: April 22, 2026.

---

## Table of Contents

1. [What Is Agent Orchestration?](#what-is-agent-orchestration)
2. [Framework 1: LangGraph](#1-langgraph)
3. [Framework 2: CrewAI](#2-crewai)
4. [Framework 3: Paperclip](#3-paperclip)
5. [Framework 4: Claude Agent SDK](#4-claude-agent-sdk)
6. [Framework 5: Microsoft AutoGen](#5-microsoft-autogen--microsoft-agent-framework)
7. [Honorable Mentions](#6-honorable-mentions)
8. [Cross-Framework Synthesis: Common Patterns](#cross-framework-synthesis-common-patterns)
9. [Building Your Own Orchestration Layer](#building-your-own-orchestration-layer-from-scratch)
10. [DIY Orchestrator: Pseudocode](#diy-orchestrator-minimal-python-pseudocode)
11. [When To Build vs. Adopt](#when-to-build-vs-adopt)
12. [Sources](#sources)

---

## What Is Agent Orchestration?

At its core, an **agent orchestrator** is the runtime that answers three questions on every iteration:

1. **What should happen next?** (planning / routing)
2. **Who/what does it?** (tool dispatch or agent delegation)
3. **What state carries forward?** (memory / context)

Every framework in this space is essentially a different answer to those three questions, dressed up in different metaphors: graphs, crews, conversations, pipelines.

The canonical **agent loop** looks like this:

```
LOOP:
  1. Call LLM with (system_prompt + state/history + tools_spec)
  2. Parse response → text | tool_call | stop
  3. If tool_call:  execute tool → append result → GOTO 1
  4. If stop:       return final answer
```

What differs across frameworks is how they structure state, how they enable multiple agents to collaborate, how they handle errors/retries, and how much of this loop they expose vs. hide.

---

## 1. LangGraph

**Repository / Docs:** [langchain.com/langgraph](https://www.langchain.com/langgraph) | [docs.langchain.com](https://docs.langchain.com/oss/python/langgraph/overview)

### How It Works

LangGraph models your agent workflow as a **directed graph** (technically a state machine that can include cycles). The primitives are:

- **Node**: a Python function that receives the current graph state and returns a state update.
- **Edge**: a directional link between two nodes — can be unconditional or **conditional** (a function evaluates the state and returns the name of the next node).
- **State**: a typed dictionary (using Python's `TypedDict` or a Pydantic model) that persists across all node executions. Every node reads from and writes to this shared state.
- **Checkpointer**: optional persistence layer (SQLite, Postgres, Redis) that snapshots state after every step, enabling resumability and human-in-the-loop pause points.

The execution engine compiles your graph into a runnable, then drives execution by evaluating conditional edges until the graph reaches `END`. Cycles are first-class citizens — this is what makes the agent loop possible (a node can route back to a "call LLM" node after a tool result).

### The Logic Behind It

LangGraph's core insight is that agent workflows are **stateful state machines**, not linear chains. By making the state explicit and typed, and by making control flow a graph of conditional edges, you get:

- **Durable execution**: checkpointing means a crashed process can resume from the last successful node.
- **Human-in-the-loop**: you can insert interrupt points between nodes where a human must approve before continuing.
- **Parallelism**: a node can fan out to multiple parallel branches that merge at a downstream node.
- **Multi-agent**: each sub-agent is a sub-graph; you compose them by connecting their START/END nodes.

### Pros and Cons

| Pros | Cons |
|------|------|
| Extremely fine-grained control over execution flow | Steep learning curve — requires graph-theory + state-machine intuition |
| First-class support for cycles (agent loops), parallelism, and branching | Verbose boilerplate for simple tasks |
| Production-grade: checkpointing, streaming, durable execution | Debugging multi-node graphs with shared mutable state is hard |
| Strong observability via LangSmith integration | Tightly coupled to the LangChain ecosystem |
| Active community, extensive documentation | 75%+ of multi-agent systems become hard to manage once they exceed ~5 agents |

### Hello World Code Example

```python
from langgraph.graph import StateGraph, MessagesState, START, END
from langchain_anthropic import ChatAnthropic

llm = ChatAnthropic(model="claude-opus-4-5")

def call_llm(state: MessagesState):
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

def should_continue(state: MessagesState):
    last = state["messages"][-1]
    # If the last message has tool_calls, route to "tools" node; else end
    return "tools" if last.tool_calls else END

graph = StateGraph(MessagesState)
graph.add_node("llm", call_llm)
graph.add_edge(START, "llm")
graph.add_conditional_edges("llm", should_continue)
graph.add_edge("tools", "llm")  # loop back after tool execution

runnable = graph.compile()
result = runnable.invoke({"messages": [{"role": "user", "content": "What's 2+2?"}]})
```

### Best Suited For

- Complex agentic workflows with conditional routing, parallel branches, and cycles.
- Systems that require human-in-the-loop approval gates.
- Long-running agents that must survive process restarts (checkpointing).
- Teams already invested in the LangChain ecosystem.

---

## 2. CrewAI

**Repository / Docs:** [crewai.com](https://crewai.com) | [docs.crewai.com](https://docs.crewai.com/en/introduction) | [GitHub](https://github.com/crewAIInc/crewAI)

### How It Works

CrewAI's mental model is a **company org chart**. The primitives are:

- **Agent**: an LLM instance with a `role`, `goal`, `backstory`, and a list of `tools`. The role/goal/backstory are injected into the system prompt to produce specialized behavior.
- **Task**: a unit of work with a `description`, an `expected_output`, and an assigned `agent`.
- **Crew**: a collection of agents and tasks, with a `process` (sequential or hierarchical).
- **Flow**: an event-driven workflow layer (added in 2024) that orchestrates multiple crews and non-LLM logic via state machines and decorators.

In **sequential process**, tasks execute one after another, each receiving the prior task's output as context. In **hierarchical process**, a manager agent (auto-created or specified) decomposes work and delegates to agents dynamically.

CrewAI manages memory automatically: short-term (within a task run), long-term (persisted across runs via a vector database), entity memory, and contextual memory are all built in.

### The Logic Behind It

CrewAI's insight is that the **role-playing abstraction** is powerful for prompt engineering. When an LLM is told "you are a Senior Financial Analyst with 20 years of experience in quantitative modeling" it produces substantively different (often better) output than a generic assistant. By codifying roles as first-class objects, CrewAI makes it easy to assemble specialized teams without writing bespoke system prompts each time.

The Flows layer (separate from Crews) addresses a different need: structured procedural control. Where a Crew is autonomous and hard to deterministically control, a Flow gives you explicit `@listen`, `@start`, `@router` decorators to wire up state transitions.

### Pros and Cons

| Pros | Cons |
|------|------|
| Low barrier to entry — role/task/crew model is intuitive | Less control over the internal execution loop than LangGraph |
| 100+ built-in tools out of the box | Hierarchical process relies on a manager LLM that can fail/hallucinate |
| Built-in memory tiers (short, long, entity, contextual) | Autonomous crews can go off-script in unpredictable ways |
| 100k+ certified developers; large community | Debugging task context passing is opaque |
| Flows add deterministic control when needed | Slower than raw API calls due to abstraction overhead |

### Hello World Code Example

```python
from crewai import Agent, Task, Crew, Process

researcher = Agent(
    role="Senior Research Analyst",
    goal="Uncover cutting-edge developments in AI",
    backstory="You work at a leading tech think-tank.",
    verbose=True,
)

writer = Agent(
    role="Tech Content Strategist",
    goal="Write compelling content on tech advancements",
    backstory="You simplify complex topics for general audiences.",
)

research_task = Task(
    description="Research the latest AI orchestration frameworks.",
    expected_output="A bullet-point summary of the top 5 frameworks.",
    agent=researcher,
)

write_task = Task(
    description="Write a 300-word blog post based on the research.",
    expected_output="A polished blog post.",
    agent=writer,
)

crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    process=Process.sequential,
)

result = crew.kickoff()
print(result)
```

### Best Suited For

- Rapid prototyping of multi-agent workflows where role specialization matters.
- Business automation tasks that map naturally to an org-chart structure (researcher → analyst → writer).
- Teams that want memory, tools, and multi-agent coordination without building it themselves.
- Less suitable when you need deterministic, auditable control over every step.

---

## 3. Paperclip

**Repository:** [github.com/paperclipai/paperclip](https://github.com/paperclipai/paperclip) | **Website:** [paperclip.ing](https://paperclip.ing)

> **Verification note:** PaperclipAI does exist. It is a real, actively maintained open-source project. However, it is **not a Python agent-building framework** in the same sense as LangGraph or CrewAI. It is better described as a **control plane / operating system for running agent companies**. The distinction matters for someone trying to build agents.

### How It Works

Paperclip is a **Node.js server + React UI** that provides the management layer for teams of AI agents operating as a virtual company. Its mental model is a corporate OS:

- **Company**: the top-level container. Has an org chart, a budget, board-level governance rules.
- **Agent (Employee)**: a node in the org chart. Paperclip doesn't run the agent — you bring your agent (Claude Code, AutoGen, a custom script). Paperclip assigns it a role, goals, and a budget, and the agent "phones home" on scheduled heartbeats.
- **Goals → Issues**: goals decompose into issues (sub-tasks). Agents check out issues, work them, and report back.
- **Heartbeat model**: by default, agents run on a cron-like heartbeat schedule. Agents also wake on event triggers (@-mentions, task assignments).
- **Budget enforcement**: each agent has a monthly token/dollar budget. When it's exhausted, the agent stops. This is atomic — no double-work, no runaway spend.
- **Approval gates**: certain actions require human sign-off before proceeding.

Paperclip's architecture is explicitly a **control plane**, not an execution plane. The actual LLM calls happen inside your agents. Paperclip tracks what they're doing, manages context continuity across heartbeats, and enforces governance.

### The Logic Behind It

Paperclip solves the **management problem** of multi-agent systems, not the building problem. If CrewAI helps you define what agents do, Paperclip helps you run 50 agents without chaos: who's working on what, what did they spend, who approved it, what changed, can you roll it back?

### Pros and Cons

| Pros | Cons |
|------|------|
| Solves the hardest production problem: governance, budget, and audit | Not a framework for building agents — you still need LangGraph/CrewAI/custom for that |
| Agent-agnostic: works with any agent that can call an HTTP endpoint | Node.js / TypeScript stack; Python developers need adapters |
| MIT license, fully self-hosted | Young project; API and concepts may still shift |
| Org chart + goals model maps naturally to real team structures | Adds operational complexity — another system to run and maintain |
| Atomic task checkout prevents duplicate work | Overkill for single-agent or small 2-3 agent systems |

### Hello World (Configuration Excerpt, YAML-style)

```yaml
# paperclip company.yaml — illustrative shape
company:
  name: "ResearchCo"
  monthly_budget_usd: 500

agents:
  - id: researcher
    role: "Senior Researcher"
    model: claude-opus-4-5
    tools: ["web_search", "read_file"]
    budget_usd: 100
    heartbeat_cron: "0 * * * *"   # every hour

  - id: writer
    role: "Content Writer"
    model: claude-haiku-4-5
    tools: ["write_file"]
    budget_usd: 50
    depends_on: researcher

goals:
  - title: "Publish weekly AI digest"
    assignee: researcher
    deadline: "2026-04-29"
```

### Best Suited For

- Running a **fleet of agents** that need budget controls, governance, and audit trails.
- "Zero-human company" experiments — agents operating semi-autonomously over long periods.
- Enterprises needing compliance: who authorized what, when, and how much did it cost.
- Not the right tool if you're still building individual agents — use it once you have agents and need to manage them at scale.

---

## 4. Claude Agent SDK

**Docs:** [code.claude.com/docs/en/agent-sdk/overview](https://code.claude.com/docs/en/agent-sdk/overview) | **Subagents:** [code.claude.com/docs/en/sub-agents](https://code.claude.com/docs/en/sub-agents)

> Formerly the Claude Code SDK, renamed to Claude Agent SDK in 2025 to reflect broader applicability.

### How It Works

The Claude Agent SDK exposes the same agent loop that powers Claude Code as a programmable library. Its mental model is a **tool-calling agent with a managed execution loop** plus a **subagent spawning mechanism**. Primitives:

- **`query()` function**: the primary entry point. You pass a `prompt` and `ClaudeAgentOptions`. It returns an async iterator of message events (system init, tool use, tool result, assistant text, result). The SDK manages the tool-calling loop internally.
- **Built-in tools**: Read, Write, Edit, Bash, Glob, Grep, WebSearch, WebFetch, AskUserQuestion, Monitor, and `Agent` (subagent spawner). You don't implement these — they're wired in.
- **Subagents**: when you include `Agent` in `allowed_tools`, Claude can spawn specialized child agents. Each subagent has its own context window, system prompt, and tool allowlist. The parent stitches results together. Messages from subagents carry a `parent_tool_use_id` for tracing.
- **Hooks**: lifecycle callbacks — `PreToolUse`, `PostToolUse`, `Stop`, `SessionStart`, `SessionEnd`, `UserPromptSubmit`. Hooks can block, modify, or log tool calls without touching the agent logic.
- **Sessions**: `session_id` from an `init` system message lets you resume a conversation across multiple `query()` calls with full context preserved.
- **MCP (Model Context Protocol)**: connect external servers (databases, browsers, APIs) via `mcp_servers` option. Each MCP server exposes tools that appear natively to the agent.
- **Skills**: Markdown files in `.claude/skills/*/SKILL.md` that define reusable capabilities injected into the system prompt.

### The Logic Behind It

Anthropic's design philosophy is **minimal abstraction over maximum capability**. Rather than inventing new metaphors (graphs, crews), the Agent SDK says: "Here's the raw power of Claude's tool-calling, wired up and ready. You control what it can touch." The hook system solves the audit/control problem without requiring the developer to fork the agent loop. MCP solves the tool integration problem via a standard protocol rather than per-tool SDKs.

The subagent model addresses **context isolation**: if a research subtask would flood the main context window with thousands of tokens of search results, spawn a subagent — it does the work in its own window and returns a summary.

### Pros and Cons

| Pros | Cons |
|------|------|
| Built-in tool execution — no tool-loop boilerplate | Claude-only; not model-agnostic |
| Hooks provide clean audit/control without forking internals | SDK wraps a locally-installed Claude Code binary — adds deployment complexity |
| Subagents handle context isolation elegantly | Relatively young SDK; some APIs still maturing |
| Sessions enable resumable, stateful multi-turn agents | Less community content than LangGraph/CrewAI |
| MCP gives access to a growing ecosystem of tool servers | Pricing model tied to Anthropic API costs |
| Skills + slash commands provide reusable, shareable capabilities | |

### Hello World Code Example

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, AgentDefinition

async def main():
    async for message in query(
        prompt="Use the web-researcher agent to find the latest on LangGraph, then summarize.",
        options=ClaudeAgentOptions(
            allowed_tools=["WebSearch", "WebFetch", "Agent"],
            agents={
                "web-researcher": AgentDefinition(
                    description="Searches the web and returns structured summaries.",
                    prompt="You are a research assistant. Search, read, and return concise factual summaries.",
                    tools=["WebSearch", "WebFetch"],
                )
            },
        ),
    ):
        if hasattr(message, "result"):
            print(message.result)

asyncio.run(main())
```

### Best Suited For

- Developers building on Claude who want a production-ready agent loop without reinventing it.
- Use cases requiring fine-grained control via hooks (audit logging, PII scrubbing, cost tracking).
- Parallelized workloads (spawn multiple subagents, each in its own context).
- CI/CD automation, code analysis pipelines, autonomous engineering tasks.

---

## 5. Microsoft AutoGen / Microsoft Agent Framework

**AutoGen Docs:** [microsoft.github.io/autogen](https://microsoft.github.io/autogen/stable/) | **Microsoft Agent Framework:** [devblogs.microsoft.com/foundry](https://devblogs.microsoft.com/foundry/introducing-microsoft-agent-framework-the-open-source-engine-for-agentic-ai-apps/)

> **Status note (2026):** AutoGen is in **maintenance mode**. Microsoft now recommends the **Microsoft Agent Framework (MAF)** for new projects — a merger of AutoGen and Semantic Kernel with enterprise-grade support.

### How It Works

AutoGen's mental model is a **conversation between agents**. Primitives:

- **Agent**: an entity (backed by an LLM, a tool, or even a human) that can send and receive messages.
- **GroupChat**: a multi-agent conversation with a manager that decides who speaks next.
- **ConversableAgent**: the main class — wraps an LLM call with a system prompt, tools, and a `human_input_mode` (NEVER / TERMINATE / ALWAYS).
- **Actor model (v0.4+)**: agents communicate via async message-passing through a runtime. Supports distributed deployment across machines.

AutoGen's key feature is **code execution**: agents can write Python, JavaScript, or shell code, and a `UserProxyAgent` executes it in a sandbox and returns the output. This makes it excellent for data analysis, research, and engineering tasks.

The **Microsoft Agent Framework** extends this with Semantic Kernel's plugin/skill system, enterprise auth (Azure AD), and a unified async API across .NET and Python.

### Pros and Cons

| Pros | Cons |
|------|------|
| Code execution is first-class and battle-tested | AutoGen v0.3 → v0.4 was a breaking API change; migration debt |
| Actor model supports true distributed, async multi-agent systems | AutoGen itself is now in maintenance mode |
| OpenTelemetry-native observability | More complex setup than LangGraph or CrewAI for simple use cases |
| Model-agnostic (works with any OpenAI-compatible API) | GroupChat manager can be unpredictable at scale |
| Cross-language (.NET + Python) via Microsoft Agent Framework | Documentation split between AutoGen and MAF is confusing |

### Hello World Code Example

```python
import asyncio
from autogen_agentchat.agents import AssistantAgent, UserProxyAgent
from autogen_agentchat.teams import RoundRobinGroupChat
from autogen_ext.models.openai import OpenAIChatCompletionClient

async def main():
    model_client = OpenAIChatCompletionClient(model="gpt-4o")

    assistant = AssistantAgent(
        name="assistant",
        model_client=model_client,
        system_message="You are a helpful assistant that writes and explains code.",
    )

    user_proxy = UserProxyAgent(name="user_proxy")

    team = RoundRobinGroupChat([assistant, user_proxy], max_turns=4)
    result = await team.run(task="Write a Python function to compute Fibonacci numbers.")
    print(result.messages[-1].content)

asyncio.run(main())
```

### Best Suited For

- Research and data science tasks where code execution in a loop is the primary need.
- Microsoft/Azure-invested teams wanting tight Azure AD, Azure AI Foundry, and Semantic Kernel integration.
- Distributed, enterprise-grade deployments needing the actor model.
- Avoid for new projects — start with Microsoft Agent Framework instead of raw AutoGen.

---

## 6. Honorable Mentions

### LlamaIndex Agents

LlamaIndex's primary strength is **data ingestion and RAG pipelines**, but it has a capable agent layer built around `AgentWorkflow`. Agents are defined as event-driven steps decorated with `@workflow.step`. Each step processes an incoming event type and emits a new event.

**Best for:** Agents that are primarily about querying structured data, documents, or knowledge bases.

### Haystack (deepset)

Haystack models workflows as **pipelines** — a static multigraph of components (nodes) connected by edges. Components are strongly typed; connections between them are validated at build time.

**Best for:** Enterprise NLP pipelines where you want type-safety, component reuse, and clear separation between retrieval and generation.

### Semantic Kernel (Microsoft)

Semantic Kernel is Microsoft's SDK for integrating LLMs into applications. Its model is **plugins (tool collections) + planners (automatic orchestration)**. Now converging with AutoGen under the Microsoft Agent Framework umbrella.

**Best for:** .NET-first teams; Azure AI Foundry deployments; enterprise scenarios requiring Microsoft identity and compliance integration.

---

## Cross-Framework Synthesis: Common Patterns

Across all five major frameworks, the same seven concerns appear in every production system:

### 1. State Management

Every framework has a state object that flows through the agent loop. In LangGraph it's an explicit typed dict. In CrewAI it's task context passed between sequential tasks. In the Agent SDK it's the conversation history. In AutoGen it's the message list.

**The hard problem**: context handoffs between agents. Pass too little → the receiving agent asks the user to repeat themselves. Pass too much → you waste tokens and the agent gets confused. The pattern that works: **structured handoff objects** — not raw conversation dumps but a typed summary (task, result, key facts, open questions).

### 2. Message Passing

Agents communicate via messages. The formats differ but the pattern is universal: **append-only message lists** that form the working memory for each agent turn.

### 3. Tool Use

Every framework wraps the LLM's native function-calling in some abstraction. The tool registration pattern is always: **(name, description, schema) → execution function**. The description is the prompt that tells the LLM when to use it. Write bad descriptions, get bad tool selection.

### 4. Agent Handoffs / Multi-Agent Coordination

Four main patterns:

| Pattern | Description | When to use |
|---------|-------------|-------------|
| **Sequential pipeline** | A → B → C, output of each feeds next | Linear workflows, predictable steps |
| **Supervisor / orchestrator-worker** | A central agent routes work to specialists | Most production multi-agent systems |
| **Hierarchical** | Supervisor → sub-supervisors → workers | Large, complex systems with many agents |
| **Swarm / peer-to-peer** | Agents hand off directly to each other based on capability | Experimental; hard to debug at scale |

The **supervisor pattern** is the most deployed in production.

### 5. Memory

Three tiers appear in every mature framework:

- **In-context (working memory)**: the message list in the current call.
- **External short-term**: a key-value store (Redis, DynamoDB) for the current session.
- **Long-term / semantic**: vector database for cross-session retrieval.

### 6. Error Handling

1. Wrap tool calls in try/except; return structured errors to the LLM as tool results.
2. Implement **exponential backoff + jitter** for LLM API calls.
3. Set a **max_iterations** guard to prevent infinite loops.
4. Define a **fallback response** for graceful degradation.

### 7. Human-in-the-Loop

The pattern: **treat human approval as a tool call**. The agent requests approval, the runtime pauses, a human responds, the result is injected back as a tool result, and the loop continues.

---

## Building Your Own Orchestration Layer From Scratch

### When to build your own

**Build your own if:**
- You need a non-standard execution model (e.g., streaming agents that react to real-time events).
- You have strict latency requirements and framework overhead is measurable.
- Your company prohibits open source dependencies with supply chain risk.
- You want total control over state, tracing, and cost attribution.
- Your orchestration logic is simple enough to fit in < 500 lines.

**Adopt LangGraph/CrewAI if:**
- You need human-in-the-loop, checkpointing, or durable execution in weeks, not months.
- You're building a product, not infrastructure.
- Your team isn't yet fluent in state machine / distributed systems design.

### Architectural Guide

#### Step 1: Define Your State Schema

```python
from dataclasses import dataclass, field
from typing import Any

@dataclass
class AgentState:
    messages: list[dict]
    tool_results: list[dict]
    context: dict[str, Any]
    iteration: int = 0
    status: str = "running"   # running | complete | error | waiting_for_human
```

#### Step 2: Define the Tool Registry

```python
from typing import Callable
from dataclasses import dataclass

@dataclass
class Tool:
    name: str
    description: str
    parameters_schema: dict
    execute: Callable

class ToolRegistry:
    def __init__(self):
        self._tools: dict[str, Tool] = {}

    def register(self, tool: Tool):
        self._tools[tool.name] = tool

    def get_specs(self) -> list[dict]:
        return [
            {"name": t.name, "description": t.description, "input_schema": t.parameters_schema}
            for t in self._tools.values()
        ]

    def execute(self, name: str, inputs: dict) -> Any:
        if name not in self._tools:
            raise ValueError(f"Unknown tool: {name}")
        return self._tools[name].execute(**inputs)
```

#### Step 3: Implement the Core Agent Loop

```python
import anthropic

def run_agent(
    prompt: str,
    state: AgentState,
    registry: ToolRegistry,
    system_prompt: str = "You are a helpful assistant.",
    max_iterations: int = 20,
) -> AgentState:
    client = anthropic.Anthropic()
    state.messages.append({"role": "user", "content": prompt})

    while state.status == "running" and state.iteration < max_iterations:
        state.iteration += 1

        response = call_llm_with_retry(
            client=client,
            messages=state.messages,
            tools=registry.get_specs(),
            system=system_prompt,
        )

        if response.stop_reason == "end_turn":
            text = next((b.text for b in response.content if hasattr(b, "text")), "")
            state.messages.append({"role": "assistant", "content": text})
            state.status = "complete"
            break

        elif response.stop_reason == "tool_use":
            state.messages.append({"role": "assistant", "content": response.content})

            tool_results = []
            for block in response.content:
                if block.type == "tool_use":
                    result = execute_tool_safely(registry, block.name, block.input)
                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": str(result),
                    })

            state.messages.append({"role": "user", "content": tool_results})
        else:
            state.status = "error"
            break

    return state
```

#### Step 4: Error Handling and Retries

```python
import random, time

def call_llm_with_retry(client, messages, tools, system, max_retries=3):
    for attempt in range(max_retries):
        try:
            return client.messages.create(
                model="claude-opus-4-5",
                max_tokens=4096,
                system=system,
                messages=messages,
                tools=tools,
            )
        except Exception:
            if attempt == max_retries - 1:
                raise
            time.sleep((2 ** attempt) + random.uniform(0, 1))

def execute_tool_safely(registry: ToolRegistry, name: str, inputs: dict) -> str:
    try:
        return str(registry.execute(name, inputs))
    except Exception as e:
        return f"ERROR: Tool '{name}' failed: {type(e).__name__}: {str(e)}"
```

#### Step 5: Multi-Agent Coordination (Supervisor Pattern)

Register each specialist agent as a tool the supervisor can call. The supervisor's LLM decides which specialist to invoke and with what subtask. Each specialist runs its own `run_agent` loop with its own tool set and system prompt, then returns a string summary back to the supervisor's context.

#### Step 6: Observability / Tracing

At minimum: emit structured JSON log lines per iteration (trace_id, timestamp, event_type, data). For production, wire this to OpenTelemetry spans and send to your tracing backend (Jaeger, Honeycomb, Datadog, LangSmith).

---

## DIY Orchestrator: Minimal Python Pseudocode

```python
"""
Minimal DIY Agent Orchestrator (~90 lines)
"""
import anthropic, time, random
from dataclasses import dataclass, field
from typing import Callable

@dataclass
class State:
    messages: list = field(default_factory=list)
    iteration: int = 0
    status: str = "running"

class ToolRegistry:
    def __init__(self): self._tools = {}

    def register(self, name: str, description: str, schema: dict, fn: Callable):
        self._tools[name] = {"description": description, "schema": schema, "fn": fn}

    def specs(self):
        return [{"name": n, "description": t["description"], "input_schema": t["schema"]}
                for n, t in self._tools.items()]

    def run(self, name: str, inputs: dict) -> str:
        try:
            return str(self._tools[name]["fn"](**inputs))
        except Exception as e:
            return f"ERROR: {type(e).__name__}: {e}"

def run_agent(prompt: str, system: str, registry: ToolRegistry, max_iter: int = 15) -> str:
    client = anthropic.Anthropic()
    state = State(messages=[{"role": "user", "content": prompt}])

    while state.status == "running" and state.iteration < max_iter:
        state.iteration += 1

        for attempt in range(3):
            try:
                resp = client.messages.create(
                    model="claude-opus-4-5", max_tokens=2048,
                    system=system, messages=state.messages, tools=registry.specs()
                )
                break
            except Exception:
                if attempt == 2: raise
                time.sleep((2 ** attempt) + random.random())

        if resp.stop_reason == "end_turn":
            text = next((b.text for b in resp.content if hasattr(b, "text")), "")
            state.messages.append({"role": "assistant", "content": text})
            state.status = "complete"

        elif resp.stop_reason == "tool_use":
            state.messages.append({"role": "assistant", "content": resp.content})
            results = [
                {"type": "tool_result", "tool_use_id": b.id,
                 "content": registry.run(b.name, b.input)}
                for b in resp.content if b.type == "tool_use"
            ]
            state.messages.append({"role": "user", "content": results})
        else:
            state.status = "error"

    return state.messages[-1]["content"] if state.messages else ""

if __name__ == "__main__":
    reg = ToolRegistry()
    reg.register("add", "Add two numbers", {
        "type": "object",
        "properties": {"a": {"type": "number"}, "b": {"type": "number"}},
        "required": ["a", "b"]
    }, lambda a, b: a + b)

    result = run_agent(
        prompt="What is 1337 + 42?",
        system="You are a helpful assistant. Use tools when needed.",
        registry=reg
    )
    print(result)
```

---

## When To Build vs. Adopt

| Situation | Recommendation |
|-----------|---------------|
| Solo developer, prototyping quickly | CrewAI or Claude Agent SDK |
| Complex workflow with conditional branching + human-in-the-loop | LangGraph |
| Code execution in a loop (data science, engineering) | AutoGen / Microsoft Agent Framework |
| Running 10+ agents as a "company" with budgets + governance | Paperclip |
| RAG-heavy, document-first agents | LlamaIndex |
| Enterprise NLP pipelines with type-safe components | Haystack |
| Microsoft/Azure stack | Semantic Kernel / Microsoft Agent Framework |
| Need full control, minimal dependencies, or custom execution model | Build your own |
| Your orchestration logic is < 500 lines | Build your own |
| Audit requirements, custom state schema, non-standard loop | Build your own |

---

## Sources

- [LangGraph Official Site](https://www.langchain.com/langgraph)
- [LangGraph Docs — Overview](https://docs.langchain.com/oss/python/langgraph/overview)
- [What is LangGraph? — IBM](https://www.ibm.com/think/topics/langgraph)
- [CrewAI Official Site](https://crewai.com/)
- [CrewAI Docs — Introduction](https://docs.crewai.com/en/introduction)
- [CrewAI GitHub](https://github.com/crewAIInc/crewAI)
- [What is CrewAI? — IBM](https://www.ibm.com/think/topics/crew-ai)
- [Paperclip — Control plane for AI labor](https://paperclip.ing/)
- [Paperclip GitHub](https://github.com/paperclipai/paperclip)
- [Claude Agent SDK Overview](https://code.claude.com/docs/en/agent-sdk/overview)
- [Claude Code Subagents Docs](https://code.claude.com/docs/en/sub-agents)
- [Building Agents with the Claude Agent SDK — Anthropic](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)
- [AutoGen — Microsoft Research](https://www.microsoft.com/en-us/research/project/autogen/)
- [AutoGen GitHub](https://github.com/microsoft/autogen)
- [Introducing Microsoft Agent Framework — Microsoft Foundry Blog](https://devblogs.microsoft.com/foundry/introducing-microsoft-agent-framework-the-open-source-engine-for-agentic-ai-apps/)
- [OpenAI Swarm GitHub](https://github.com/openai/swarm)
- [AI Agent Orchestration Patterns — Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns)
- [Top 7 AI Agent Orchestration Frameworks — KDnuggets](https://www.kdnuggets.com/top-7-ai-agent-orchestration-frameworks)
