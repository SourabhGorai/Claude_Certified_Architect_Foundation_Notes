# Domain 1: Agentic Architecture & Orchestration

**Exam Weight:** ~27% (the single heaviest domain on the Claude Certified Architect – Foundations exam)

**Why this domain matters**
This domain is the backbone of the entire certification. Almost every scenario on the exam — the Customer Support Resolution Agent, the Multi-Agent Research System, the Claude Code CI/CD pipeline, the Structured Data Extraction workflow — is built on top of an agentic loop and, in most cases, a multi-agent orchestration layer. If you don't have the agentic loop lifecycle and the coordinator/subagent model completely internalized, you will lose points across *every* scenario, not just the ones that look like "orchestration questions."

**Learning Objectives**
By the end of this domain you should be able to:
- Explain, from first principles, how a Claude "agent" actually works under the hood (there is no magic — it's a loop).
- Correctly use `stop_reason` to control loop termination, and identify every common anti-pattern the exam uses as a distractor.
- Design a hub-and-spoke multi-agent system: coordinator responsibilities, subagent isolation, task decomposition, parallel vs sequential execution.
- Decide when a task needs programmatic enforcement (hooks, gates) instead of "just tell the model to do it in the prompt."
- Recognize exam-style distractors that sound reasonable but violate core architectural principles.

**Estimated exam difficulty:** High. This domain has the most "trap" questions because the distractors are realistic mistakes people actually make in production, not obviously wrong answers.

**Prerequisites:** Basic familiarity with REST APIs and JSON; no prior agent-building experience required — this document starts from zero.

---

## 1. Introduction

### 1.1 Why does "agentic architecture" exist as a topic?

Before agentic patterns existed, using an LLM looked like this:

```
User → sends one message → Claude replies → conversation ends (or user sends another message manually)
```

This is fine for chat, but it breaks down the moment you want Claude to *do* something in the real world — look up a record in a database, call an internal API, edit a file, search the web, run a calculation. Claude, by itself, cannot reach outside the conversation. It can only produce text.

**Agentic architecture** is the pattern that lets Claude's text output trigger real actions, see the results of those actions, and decide what to do next — automatically, in a loop, without a human manually copy-pasting results back in.

### 1.2 What problem does it solve?

| Problem without agentic loop | Solution with agentic loop |
|---|---|
| Claude can't fetch live data (stock price, ticket status, file contents) | Claude requests a tool call, your code executes it, result is fed back |
| Multi-step tasks ("find the invoice, check if paid, then email the customer") require a human to babysit every step | Claude autonomously chains tool calls until the task is done |
| One "super-agent" trying to do everything gets confused, loses focus, or exceeds context limits | Multiple specialized agents each handle one job, coordinated by a hub |

### 1.3 Where is this used?

- Customer support bots that must look up order status, refund policy, and account history before answering.
- Coding agents (Claude Code) that read files, run tests, and edit code across a repo.
- Research assistants that search the web, read multiple sources, and synthesize a report.
- CI/CD reviewers that read diffs, run linters, and post structured feedback on pull requests.

### 1.4 How it fits inside Claude Architecture

```
                ┌─────────────────────────────┐
                │        Your Application      │
                │  (owns the loop, the tools,   │
                │   and the business logic)     │
                └───────────────┬───────────────┘
                                │
                     sends messages + tool defs
                                │
                                ▼
                ┌─────────────────────────────┐
                │        Claude (the model)     │
                │  reasons, decides, responds   │
                │  with either text or a         │
                │  tool_use request              │
                └───────────────┬───────────────┘
                                │
                     stop_reason: "tool_use"  OR  "end_turn"
                                │
                 ┌──────────────┴───────────────┐
                 ▼                               ▼
      Your app executes the tool         Your app shows final
      → appends result to history        answer to the user,
      → sends request again              loop ends
                 │
                 └──────────────► (loop repeats)
```

⭐ **The single most important idea in this entire domain:** Claude does not "run" anything. Claude only ever produces a *request* to run something (a `tool_use` block). Your application code is the one that actually executes the tool, and it is your application's responsibility to feed the result back in. Claude is the brain; your code is the hands.

### 1.5 Real-world analogy

Think of a **radiologist reading a scan remotely**. The radiologist (Claude) can look at an image and say "I need a second view from a different angle" (a tool call). A technician (your application code) actually goes and produces that second view and sends it back. The radiologist never touches the machine directly — but the *loop* of request → fulfillment → new information → next request is exactly the agentic loop.

---

## 2. Core Concepts

### 2.1 The Agentic Loop

**Definition:** The agentic loop is the repeating cycle of (1) sending Claude a message plus available tools, (2) inspecting how Claude's response ended, (3) if Claude requested a tool, executing it and sending the result back, and (4) repeating until Claude produces a final answer with no further tool requests.

**Purpose:** To let Claude complete multi-step tasks that require real-world information or actions, without a human manually relaying each step.

**How it works, step by step:**

1. Your app sends a request to the Messages API containing the conversation so far and a list of tool definitions (name, description, JSON schema for inputs).
2. Claude's response comes back with a `stop_reason` field. This field is the **only reliable signal** for what to do next.
   - `stop_reason: "tool_use"` → Claude wants to call one or more tools. The response contains one or more `tool_use` content blocks with the tool name and structured input.
   - `stop_reason: "end_turn"` → Claude has finished; there is nothing more to execute. This is the loop's termination condition.
   - (Other values like `max_tokens` or `stop_sequence` exist but are not the primary control signal for looping.)
3. If `tool_use`: your application code executes the named tool with the given input, wraps the result in a `tool_result` block, and appends it to the conversation history.
4. Your app sends the updated conversation (original messages + Claude's tool_use + your tool_result) back to Claude.
5. Repeat from step 2.

```
 ┌────────┐   send msgs+tools    ┌────────┐
 │  App   │ ────────────────────▶│ Claude │
 │        │                       │        │
 │        │◀──── response ────────│        │
 └────────┘   stop_reason?        └────────┘
      │
      ├── "tool_use" ──▶ execute tool ──▶ append tool_result ──▶ loop again
      │
      └── "end_turn" ──▶ show final answer to user ──▶ STOP
```

**Advantages:**
- Fully model-driven: Claude decides *which* tool to call and *when*, based on reasoning over the current context — not a hardcoded script.
- Naturally handles variable-length tasks (a simple lookup might take 1 tool call; a complex investigation might take 12).

**Disadvantages:**
- Non-deterministic step count — you must design for "I don't know how many iterations this will take."
- If loop control is implemented incorrectly, you can get infinite loops, premature termination, or runaway API costs.

**Common mistakes (this is HEAVILY tested):**
- ⚠ Parsing Claude's natural-language text to detect completion (e.g., checking if the reply contains the word "done" or "COMPLETE"). Wording varies and Claude may say something that looks like a completion phrase mid-task.
- ⚠ Using an arbitrary iteration cap (e.g., "stop after 10 loops") as the *primary* stopping mechanism. A cap is a valid **safety guardrail**, but it must never replace `stop_reason` as the actual termination logic.
- ⚠ Checking for the presence of assistant text content as a completion indicator — Claude can produce explanatory text alongside a tool_use block, so "there is text in the response" does not mean "the task is finished."
- ⚠ Forgetting to append the tool result to conversation history before the next call — this causes Claude to "forget" it ever asked for that data and can cause repeated identical tool calls.

**Best practices:**
- 💡 Always and only branch your control flow on `stop_reason`.
- 💡 Do use an iteration cap, but treat it purely as a circuit breaker / safety net, logged and alerted on, not as your normal exit path.
- 💡 Append every tool result to history immediately, in the same turn structure the API expects, before making the next call.
- 💡 Log the full loop trace (each request, each stop_reason, each tool call and result) for debugging and observability.

**Real-world example:** A support agent is asked "Why hasn't my order shipped?" Loop iteration 1: Claude calls `get_order_status(order_id)`, gets back "processing, backordered item." `stop_reason` was `tool_use`. Iteration 2: Claude calls `get_backorder_eta(sku)`. `stop_reason` was `tool_use` again. Iteration 3: Claude has both pieces of information and replies to the user directly — `stop_reason: end_turn`. Loop ends.

**Interview tip:** If asked "how do you know when an agent is done," the strong answer is always "the API tells you explicitly via `stop_reason: end_turn`; you never infer completion from content."

⭐ **Exam Tip:** Any answer option that says "check if the response text contains X" or "stop after N iterations" as the *core* termination strategy is a distractor. The correct answer virtually always centers on `stop_reason`.

---

### 2.2 Model-Driven Decisions vs. Pre-Configured Decision Trees

**Definition:** Model-driven decision-making means Claude itself reasons, at each loop iteration, about which tool (if any) to call next, based on the current context — as opposed to your application code following a fixed, hardcoded sequence of steps (a decision tree / flowchart written by a human in advance).

**Purpose:** To understand when each approach is appropriate, since the exam tests scenarios where one is clearly the better architectural fit.

**How it works:**
- *Model-driven:* You give Claude a broad toolbox and a goal. Claude decides the path. Good for ambiguous, open-ended tasks (research, investigation, customer support triage).
- *Pre-configured:* Your code decides the sequence; Claude is invoked only to fill in specific reasoning steps. Good for tasks with strict, known, repeatable order (e.g., "always validate ID before running a refund").

**Advantages / Disadvantages comparison:**

| Aspect | Model-driven | Pre-configured decision tree |
|---|---|---|
| Flexibility | High — adapts to novel situations | Low — only handles anticipated paths |
| Predictability | Lower | High |
| Best for | Research, support triage, open-ended investigation | Compliance-critical, financial, identity-verification steps |
| Risk | May pick a suboptimal or unsafe tool order if not constrained | Cannot handle unanticipated cases gracefully |

⭐ **Exam Tip:** When a scenario involves financial transactions, identity verification, or compliance, and the proposed fix is "update the system prompt to instruct Claude to always check X first," that answer is a trap. The correct fix is a **programmatic prerequisite gate** (see Section 2.5) — a hardcoded check in your code that blocks the next tool call until a condition is met. Prompts are instructions; they are not guarantees.

**Exam tip (paraphrased principle):** Prompt-based guidance tells Claude what it *should* do; programmatic enforcement tells the system what it *can* do. Only the latter gives you deterministic guarantees.

---

### 2.3 Multi-Agent Orchestration — Hub-and-Spoke Architecture

**Definition:** A design pattern where one **coordinator** (hub) agent receives the original task, breaks it into subtasks, delegates each subtask to a specialized **subagent** (spoke), collects their outputs, and synthesizes the final result. No subagent talks to another subagent directly.

**Purpose:** To let complex, multi-part tasks be handled by specialists rather than one overloaded generalist agent, while keeping the system observable and controllable.

**How it works:**

```
                     ┌───────────────────┐
                     │    Coordinator      │
                     │  (the hub / orchestrator)
                     └──────────┬──────────┘
                 delegates task │ collects result
        ┌────────────┬─────────┼─────────┬────────────┐
        ▼            ▼         ▼         ▼            ▼
   ┌─────────┐  ┌─────────┐        ┌─────────┐  ┌─────────┐
   │Subagent │  │Subagent │  ...   │Subagent │  │Subagent │
   │  (search)│  │(analyze) │        │(write)  │  │(verify) │
   └─────────┘  └─────────┘        └─────────┘  └─────────┘
```

**Coordinator responsibilities:**
- Decompose the incoming task into well-scoped subtasks.
- Delegate each subtask to the appropriate subagent (often via a `Task` tool call).
- Handle errors/failures from any subagent (retry, skip, escalate).
- Aggregate and synthesize all subagent outputs into one coherent final response.
- Route **all** inter-agent communication — subagents never talk to each other directly.

⭐ **Exam Principle (memorize this exact phrasing):** *Subagents have isolated context — they do NOT automatically inherit the coordinator's full conversation history.* Each subagent starts (typically) with only what the coordinator explicitly passes to it.

**Advantages:**
- Clear observability: every action flows through one place, so you can log/trace/debug centrally.
- Specialization: each subagent's system prompt, tools, and context can be tightly scoped to one job, improving quality and reducing token usage.
- Consistent error handling: one place decides what happens when something fails.

**Disadvantages:**
- Coordinator can become a bottleneck if not designed to delegate in parallel where possible.
- Overly narrow task decomposition can cause **coverage gaps** — a very commonly tested failure mode.

**Common mistakes:**
- ⚠ Decomposing a topic too narrowly. Example (this is a real exam-style scenario): asked to research "impact of AI on creative industries," the coordinator decomposes into "AI in digital art," "AI in graphic design," "AI in photography" — and the final report ends up missing music, writing, and film entirely, because the decomposition itself, not any single subagent, was the flawed step.
- ⚠ Letting subagents communicate directly with each other (breaks observability and error handling consistency).
- ⚠ Assuming subagents share memory/context with the coordinator or each other by default — they don't, unless you explicitly pass context.
- ⚠ Running subagents sequentially (one Task call per turn, waiting for each to finish) when they are independent and could run in parallel.

**Best practices:**
- 💡 To run subagents **in parallel**, emit multiple `Task` tool calls within a *single* coordinator response/turn. This is what actually triggers concurrent execution — issuing them across separate sequential turns forces serial execution, and total latency becomes the sum of each subagent's time instead of approaching the slowest single subagent's time.
- 💡 Use **iterative refinement**: after synthesis, the coordinator evaluates whether coverage/quality meets a threshold; if not, it re-delegates to fill the gap, then re-synthesizes.
- 💡 Give the coordinator (or a dedicated synthesis agent) explicit instructions/criteria for identifying coverage gaps — don't assume broad coverage will happen automatically just because you spawned several subagents.
- 💡 Keep each subagent's toolset restricted to only what its role needs (this is also central to Domain 2, but it's an orchestration decision made here in Domain 1).

**Real-world example:** A Multi-Agent Research System scenario: coordinator receives "research the impact of AI on creative industries," spawns 4 subagents in one turn (search, analyze, synthesize, fact-check), they run concurrently, results return to the coordinator, coordinator's synthesis agent checks coverage against the original request, spots the gap (only visual arts covered), and re-delegates a follow-up subtask for music/writing/film before producing the final report.

**Interview tip:** If asked to debug "why did my multi-agent system produce an incomplete report even though every subagent succeeded," always check the **coordinator's decomposition step** first — a technically successful run of narrow subtasks is still a failure if the decomposition itself was too narrow.

**Exam tip:** ⭐ A scenario where 4 independent research subtasks take ~15 seconds each but the total observed latency is ~60 seconds is a parallelization bug — the fix is "emit all Task calls in a single coordinator turn," not "use a faster model" (which only reduces per-agent time, not the sequential-sum problem) and not "add caching" (doesn't help distinct queries).

---

### 2.4 Task Decomposition Strategies

**Definition:** The method by which a coordinator breaks a large task into smaller subtasks for delegation.

**Two main approaches:**

| Strategy | Description | Best for |
|---|---|---|
| **Fixed sequential pipeline** | Predetermined, ordered list of subtasks (Step 1 → Step 2 → Step 3), always the same regardless of input | Predictable, repeatable workflows (e.g., "extract → validate → format") |
| **Adaptive / dynamic decomposition** | The coordinator (using Claude's reasoning) decides subtasks based on the specific request; can even generate *new* subtasks mid-investigation as findings emerge | Open-ended investigation, research, ambiguous requests |

**Advantages/Disadvantages:**
- Fixed pipelines are predictable and easy to test, but brittle against unusual inputs.
- Adaptive decomposition handles novelty well but is harder to test exhaustively and can produce coverage gaps if the initial decomposition step is flawed (see 2.3).

⭐ **Exam Tip:** "Investigation plans that generate new subtasks as the agent discovers information" is a hallmark phrase for *adaptive* decomposition — don't confuse it with a fixed pipeline just because it still uses subagents.

---

### 2.5 Programmatic Enforcement: Hooks, Prerequisite Gates, and Lifecycle Callbacks

**Definition:** Mechanisms in your application code (not in the prompt) that deterministically control or restrict what an agent can do, at specific points in the agent's lifecycle.

**Purpose:** For anything where a mistake has real consequences (money movement, identity verification, destructive file operations), you cannot rely on a system prompt instruction alone — Claude *usually* follows instructions well, but "usually" is not good enough when the downside is a compliance violation or a wrongly-issued refund.

**How it works:**
- **Prerequisite gate:** your code blocks a specific tool call from executing until a required condition is programmatically verified (e.g., `verify_identity()` must return `true` before `issue_refund()` is allowed to run at all — enforced in code, not just requested in the prompt).
- **Hooks:** callbacks that fire at defined points in the agent lifecycle (before a tool runs, after a tool runs, before the loop starts, etc.), letting you inject validation, logging, or blocking logic. (Hooks are explored in more depth in Domain 3 — Claude Code Configuration — but the *architectural decision* to use one belongs to this domain.)
- **Lifecycle callbacks:** similar concept — code that runs automatically at loop-lifecycle transitions (e.g., on every tool_result, on loop termination) for cross-cutting concerns like logging, metrics, or session cleanup.

**Common mistake:** ⚠ "Just add a strong instruction to the system prompt telling Claude that verification is mandatory before running the refund tool." This is the textbook wrong answer whenever the scenario involves financial/compliance/identity stakes.

**Best practice:** 💡 If a failure mode has real business or safety consequences, enforce it in code as a gate, not in a prompt as an instruction. Reserve prompt-only guidance for cases where an occasional deviation is an acceptable cost.

⭐ **Exam Tip:** Memorize this exact contrast — it appears in multiple question forms: *Prompt-based guidance tells Claude what it should do. Programmatic enforcement tells the system what it can do.*

---

### 2.6 Session / State Management in Agentic Systems

**Definition:** How an agentic system preserves (or intentionally does not preserve) conversation state, context, and progress across multiple turns, tool calls, or even across separate sessions.

**Key ideas:**
- Each loop iteration is stateful in the sense that tool results are appended to a growing conversation history that is resent on every call — Claude itself is stateless between API calls; *your application* holds and manages the state.
- Subagents typically get a fresh, isolated context rather than the coordinator's full history (see 2.3) — this is a deliberate state-management choice, not a limitation to "work around."
- For long-running or resumable agents, you need a strategy for session resumption (picking a session back up) distinct from context isolation (deliberately not sharing context). These are covered in more depth in Domain 5 (Context Management & Reliability), but the initial *architectural* decision of "should this agent's state be isolated or shared" is made here in Domain 1.

⭐ **Exam Tip:** Don't confuse "isolated context" (an intentional design choice for subagents) with "lost context" (a bug/failure mode). The exam will sometimes describe isolated context working exactly as intended and ask you to identify that it is *not* a bug.

---

## 3. Deep Dive

### 3.1 Why `stop_reason` and not something else?

`stop_reason` is a structured, machine-readable field returned directly by the API — it is deterministic and unambiguous by design. Every other signal you might be tempted to use (text content, keyword matching, timing, iteration count) is either probabilistic (text can vary) or arbitrary (a fixed cap doesn't know if the task is actually done). This is *why* the exam treats `stop_reason` as the only architecturally correct termination signal, and treats every alternative as, at best, a supplementary safety net.

### 3.2 Why hub-and-spoke instead of mesh (agents talking directly to each other)?

A mesh topology (every agent can message every other agent) creates an observability nightmare — there is no single place to look to understand what the system did, no single place to enforce consistent error handling, and debugging becomes exponentially harder as agent count grows. Hub-and-spoke trades a small amount of flexibility for a large gain in observability, consistency, and debuggability — which is exactly the tradeoff production systems need.

### 3.3 Why does narrow decomposition cause coverage gaps, specifically?

The coordinator's decomposition step defines the *ceiling* of what the system can possibly produce. If the coordinator only ever conceives of three narrow subtopics, no amount of excellence at the subagent level can recover the missing scope — subagents can only be as good as the instructions they're given, and they have no visibility into what other subagents are (or aren't) covering, since they don't share context. This is why the exam frequently places the root cause of a "final output is incomplete" bug at the coordinator/decomposition layer rather than at any individual subagent.

### 3.4 Why must parallel Task calls be emitted in a single turn?

The Claude API executes tool calls that appear together in a single assistant response as a batch that your application can dispatch concurrently. If your orchestration code instead calls the coordinator once per subagent, waits for a full round trip, and only then issues the next Task call, you've architected sequential execution regardless of the fact that the subagents themselves have no dependency on each other. This is a pure orchestration-layer decision, and it's one of the highest-yield "explain WHY" concepts in this domain.

---

## 4. Architecture

### 4.1 Full Request Lifecycle (Single-Agent Loop)

```
1. Application builds initial message list + tool schemas
2. Application → POST /v1/messages → Claude
3. Claude returns response with stop_reason
        │
        ├── stop_reason = "tool_use"
        │      │
        │      ▼
        │   Application extracts tool_use block(s)
        │      │
        │      ▼
        │   Application executes tool(s) in real system
        │      │
        │      ▼
        │   Application appends tool_result block(s) to message list
        │      │
        │      └──► back to step 2 (loop)
        │
        └── stop_reason = "end_turn"
               │
               ▼
           Application surfaces final text to end user / caller
           LOOP ENDS
```

### 4.2 Full Request Lifecycle (Multi-Agent / Hub-and-Spoke)

```
1. User request → Coordinator agent
2. Coordinator decomposes request into N subtasks
3. Coordinator emits N "Task" tool_use calls
        (in ONE turn if subtasks are independent → parallel execution)
4. Application dispatches each Task to its subagent
        Each subagent runs its OWN internal agentic loop
        (with its own isolated context, own tools, own stop_reason cycle)
5. Each subagent returns its final result to the Coordinator
        (as a tool_result for the corresponding Task call)
6. Coordinator synthesizes all results
7. Coordinator evaluates coverage/quality
        │
        ├── Gap found → re-delegate targeted follow-up subtask → back to step 3/4
        │
        └── Coverage sufficient → produce final answer → stop_reason: end_turn → done
```

### 4.3 Component Responsibilities Table

| Component | Responsibility | Does NOT do |
|---|---|---|
| Claude (model) | Reason, decide next action, produce tool_use or final text | Execute tools, persist state, access the network/filesystem directly |
| Application / orchestration code | Execute tools, manage loop control flow, manage session state, enforce gates | Decide *what* action to take next (that's Claude's job) |
| Coordinator agent | Decompose, delegate, aggregate, error-handle, synthesize | Perform the specialized subtask work itself |
| Subagent | Perform one specialized subtask within isolated context | Talk to other subagents, decide global task strategy |
| Tool | Perform one well-defined action and return a result | Reason about whether it *should* be called |

---

## 5. Configuration

> Note: Deep configuration syntax for the Claude Agent SDK, `.mcp.json`, and CLAUDE.md belongs primarily to Domains 2 and 3. This section covers only the orchestration-relevant configuration decisions that fall inside Domain 1's scope.

### 5.1 Configuring loop control flow (conceptual, SDK-agnostic)

**Good configuration pattern:**
```python
while True:
    response = client.messages.create(
        model="claude-...",
        messages=messages,
        tools=tool_definitions,
    )
    messages.append({"role": "assistant", "content": response.content})

    if response.stop_reason == "end_turn":
        break  # correct, deterministic termination

    if response.stop_reason == "tool_use":
        tool_results = []
        for block in response.content:
            if block.type == "tool_use":
                result = execute_tool(block.name, block.input)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": result,
                })
        messages.append({"role": "user", "content": tool_results})

    # safety net only — not the primary stop condition
    if loop_count > MAX_ITERATIONS:
        log_warning("Max iterations hit — investigate")
        break
```

**Bad configuration pattern (exam distractor style):**
```python
while "DONE" not in response.text and loop_count < 10:
    ...
```
⚠ This is wrong on two counts: it parses text content, and it uses the iteration cap as a co-primary mechanism rather than a safety net.

### 5.2 Configuring parallel subagent delegation

**Good:** Coordinator's single response contains multiple `tool_use` (Task) blocks → application dispatches all of them concurrently (e.g., via async/await or a thread pool) and waits for all to resolve before continuing.

**Bad:** Application code calls the coordinator, gets one Task call, executes it, sends result back, gets the *next* Task call, executes it — repeating one-at-a-time even though the subtasks have no dependency on each other.

### 5.3 Common pitfalls in configuration

- Not setting any iteration cap at all (pure risk of runaway loops/cost).
- Setting the cap too low for legitimately long tasks, causing premature, silent truncation of complex investigations.
- Failing to pass enough context to a subagent (since it does NOT inherit full history) — resulting in the subagent failing or hallucinating due to missing information the coordinator "assumed" it had.

---

## 6. Practical Examples

### 6.1 Beginner: Single-agent loop, one tool

**Scenario:** A weather bot with one tool, `get_weather(city)`.
- User: "What's the weather in Tokyo?"
- Iteration 1: Claude emits `tool_use` for `get_weather("Tokyo")`. `stop_reason: tool_use`.
- App executes the tool, gets `{"temp_c": 24, "condition": "clear"}`, appends as `tool_result`.
- Iteration 2: Claude replies "It's 24°C and clear in Tokyo." `stop_reason: end_turn`. Loop ends.

### 6.2 Intermediate: Single-agent loop, multiple sequential tool calls

**Scenario:** Customer support bot: "Why hasn't my order #4521 shipped?"
- Iteration 1: `get_order_status(4521)` → "backordered, item SKU-99."
- Iteration 2: `get_backorder_eta("SKU-99")` → "ETA 5 days."
- Iteration 3: Claude composes the final explanation to the customer using both results. `end_turn`.

This demonstrates the loop naturally handling a task whose exact number of steps wasn't known in advance — Claude discovered it needed a second piece of information only after seeing the first tool result.

### 6.3 Advanced: Hub-and-spoke multi-agent research system

**Scenario:** "Research the impact of AI on the creative industries and produce a report."

1. Coordinator receives the request.
2. Coordinator decomposes (correctly this time, covering the full scope) into: visual arts, music, writing/publishing, film/video — 4 subtasks.
3. Coordinator emits 4 `Task` tool_use blocks in a single turn → all 4 subagents run concurrently.
4. Each subagent runs its own internal loop (search tool → analyze → produce a findings summary), isolated from the others.
5. Each subagent's final summary returns to the coordinator as a `tool_result`.
6. Coordinator's synthesis step checks coverage against the original request — confirms all four areas are represented — and produces the final report.
7. `end_turn`. Done.

**Failure-mode variant (exam-style):** Same scenario, but the coordinator decomposes into only "digital art," "graphic design," "photography" — three subtopics that are all still visual-arts-adjacent. Every subagent succeeds at its narrow task, but the final report is missing music, writing, and film. The bug is in the decomposition step, not in any subagent, and not in the synthesis step either (synthesis can only synthesize what it was given).

---

## 7. Best Practices

**Performance**
- 💡 Parallelize independent subagent calls by issuing them in a single coordinator turn.
- 💡 Scope each subagent's context tightly — smaller, focused context is faster and cheaper than a giant shared history.

**Reliability**
- 💡 Always branch loop control on `stop_reason`; treat everything else as supplementary.
- 💡 Use programmatic prerequisite gates for anything with real-world consequences.
- 💡 Build in iterative refinement (evaluate → re-delegate → re-synthesize) rather than assuming one pass is always sufficient.

**Security**
- 💡 Route all inter-agent communication through the coordinator so there is one auditable place for access control and logging.
- 💡 Enforce identity/compliance checks in code (gates), never rely on prompt instructions alone.

**Maintainability**
- 💡 Keep coordinator logic (decomposition, routing, synthesis) separate and well-tested independently of subagent prompts — a decomposition bug is invisible if you only test subagents in isolation.

**Scalability**
- 💡 Design decomposition to be extensible — adding a new subagent for a new subtopic should not require rewriting the coordinator's core loop, just adding a new delegation branch.

**Cost optimization**
- 💡 Isolated, tightly-scoped subagent contexts reduce token usage per subagent compared to one giant agent carrying the entire task history.
- 💡 An iteration cap, used correctly as a safety net, also caps worst-case cost per request.

---

## 8. Common Exam Traps

1. **"Check the response text for completion keywords"** — always wrong; `stop_reason` is the only correct signal.
2. **"Increase the iteration cap to fix incomplete answers"** — treats a symptom; if a task is legitimately incomplete because of `end_turn` firing too early or a decomposition gap, a bigger cap doesn't fix the actual root cause.
3. **"Instruct Claude via the system prompt to always verify identity before refunding"** — wrong whenever the scenario has financial/compliance stakes; the correct answer is a programmatic gate.
4. **"Subagents should share full context with the coordinator for better results"** — wrong; isolation is the intended design, and the fix for a subagent lacking needed info is to explicitly pass the relevant context, not to remove isolation entirely.
5. **"Use a faster model to fix a slow multi-agent pipeline"** — a distractor when the actual issue is sequential (not parallel) execution; the real fix is architectural (parallel Task calls), not a model swap.
6. **"Merge all subagents into one big agent to remove coordination overhead"** — trades away specialization and observability, and doesn't scale; rarely the correct exam answer.
7. **Confusing isolated context (intended) with lost context (a bug)** — read scenario questions carefully to determine which is being described.
8. **Treating a coverage gap as a subagent failure** — the exam frequently places root cause at the coordinator/decomposition layer even when every individual subagent "succeeded" at the narrow task it was given.

---

## 9. Comparison Tables

**Model-driven vs Pre-configured decision-making**

| | Model-driven | Pre-configured |
|---|---|---|
| Who decides next step | Claude, via reasoning | Application code, hardcoded |
| Flexibility | High | Low |
| Predictability | Lower | Higher |
| Use when | Task is open-ended/ambiguous | Task is compliance-critical/repeatable |

**Fixed sequential pipeline vs Adaptive decomposition**

| | Fixed pipeline | Adaptive decomposition |
|---|---|---|
| Subtasks known in advance | Yes | No — discovered dynamically |
| Best for | Repeatable, well-understood workflows | Research/investigation, novel requests |
| Risk | Brittle on unusual input | Coverage gaps if initial decomposition is weak |

**Prompt-based guidance vs Programmatic enforcement**

| | Prompt-based | Programmatic |
|---|---|---|
| Guarantee level | Best-effort | Deterministic |
| Use when | Low-stakes deviation acceptable | Financial, identity, compliance, destructive actions |

**Sequential vs Parallel subagent dispatch**

| | Sequential | Parallel |
|---|---|---|
| How triggered | Task calls issued across separate turns | Multiple Task calls issued in one turn |
| Total latency | Sum of all subagent times | ≈ slowest single subagent's time |
| When appropriate | Subtasks have dependencies on each other's output | Subtasks are independent |

---

## 10. Real-world Case Studies

**Case Study A — Customer Support Resolution Agent**
A support agent needs order status, refund policy, and account history before responding to "where's my refund?" A single-agent loop (not multi-agent) is the right architecture here, because the steps are tightly coupled and sequential dependency (you need order status before you know if a refund even applies) — introducing a coordinator/subagent split would add coordination overhead without benefit. The exam expects you to recognize when *not* to over-engineer with multi-agent orchestration.

**Case Study B — Multi-Agent Research System**
As covered in Section 6.3 — hub-and-spoke is the right call because the subtasks (visual arts, music, writing, film) are genuinely independent and benefit from parallel execution and specialization. The key architecture decision tested is correct, full-coverage decomposition plus parallel dispatch.

**Case Study C — Claude Code in CI/CD (automated PR review)**
Here the "agent" is Claude Code running non-interactively (e.g., via a `-p` flag / programmatic invocation) inside a pipeline. The orchestration decision tested is usually about session/context isolation between separate PR review runs (so that one PR's review doesn't leak context into another's) — an application of the same isolated-context principle from subagents, applied to session boundaries instead of agent boundaries.

**Why one approach is preferred, generally:** The exam consistently rewards the *minimum architecture necessary* for the stated reliability/observability requirement — don't reach for multi-agent orchestration when a single well-designed loop suffices, and don't reach for prompt-only guidance when the stakes call for a programmatic gate.

---

## 11. Interview Questions (with answers)

**Beginner**

1. *Q: What triggers a Claude agent to stop looping?* A: `stop_reason` returning `"end_turn"`. `"tool_use"` means continue the loop.
2. *Q: What is a tool_result?* A: The structured content block your application sends back to Claude containing the output of a tool it requested, appended to the conversation history for the next iteration.
3. *Q: Can Claude execute a tool itself?* A: No — Claude only requests a tool call; your application code is responsible for actually executing it.

**Intermediate**

4. *Q: Why shouldn't you use an iteration cap as your primary loop-termination logic?* A: Because it's arbitrary relative to the actual task — a cap that's too low truncates legitimate long tasks, and a cap that's too high doesn't prevent runaway loops in edge cases; `stop_reason` is the deterministic signal that actually reflects task completion.
5. *Q: In a hub-and-spoke system, why don't subagents talk to each other directly?* A: To preserve centralized observability, consistent error handling, and controlled information flow — all coordination logic lives in one auditable place.
6. *Q: What's the difference between isolated context and lost context?* A: Isolated context is an intentional design choice (subagents start fresh, without the coordinator's full history, by design); lost context is an unintended bug where information that *should* have been available was dropped.

**Advanced**

7. *Q: A multi-agent system's subagents all report success, but the final synthesized report is missing entire sub-topics. Where do you look first?* A: The coordinator's task decomposition step — narrow or incomplete decomposition caps what the system can possibly produce, regardless of individual subagent quality.
8. *Q: Four independent subagents each take ~15 seconds, but your pipeline takes ~60 seconds end-to-end. What's the likely architecture bug, and what's the fix?* A: The Task calls are being issued sequentially across separate turns instead of together in one turn; the fix is to have the coordinator emit all independent Task calls within a single response so they execute concurrently.
9. *Q: When should you use a programmatic prerequisite gate instead of a prompt instruction?* A: Whenever the downstream action has real financial, compliance, identity-verification, or safety consequences — situations where "usually follows instructions" isn't an acceptable guarantee.

**Scenario-based**

10. *Q: You're designing a support agent that needs order status, then refund eligibility, then possibly a refund tool call, and the business has zero tolerance for wrongly-issued refunds. What two architectural decisions matter most?* A: (1) A single, tightly-scoped agentic loop is likely sufficient (no need for multi-agent complexity for a linear, dependent sequence); (2) the refund tool call itself must sit behind a programmatic prerequisite gate that verifies eligibility in code, not merely via a prompt instruction.

**Architecture-based**

11. *Q: Draw (verbally describe) the lifecycle of a coordinator receiving a request, delegating to 3 independent subagents, and producing a final answer, including a re-delegation step.* A: Request → coordinator decomposes into 3 subtasks → all 3 Task calls emitted in one turn → subagents run in parallel with isolated context → results return as tool_results → coordinator synthesizes → coordinator evaluates coverage → if gap found, re-delegate a targeted follow-up subtask → re-synthesize → `end_turn` once coverage is sufficient.

---

## 12. Certification Questions (40 MCQs)

Each question: 4 options, correct answer marked, explanation, why others are wrong, difficulty.

**Q1.** What is the sole reliable signal for terminating an agentic loop?
A) The word "done" appearing in Claude's text B) `stop_reason: "end_turn"` C) A fixed iteration count D) Response latency exceeding a threshold
**Answer: B.** `stop_reason` is a structured API field, not inferred text. A is unreliable (wording varies); C is a safety net, not primary logic; D is unrelated to task completion.
*Difficulty: Easy*

**Q2.** Which `stop_reason` value indicates Claude wants to call a tool?
A) `end_turn` B) `tool_use` C) `max_tokens` D) `stop_sequence`
**Answer: B.** By definition. A means finished; C/D relate to output limits, not tool requests.
*Difficulty: Easy*

**Q3.** In a hub-and-spoke architecture, who handles error recovery for a failed subagent?
A) The failed subagent itself, silently retrying B) Another subagent, peer-to-peer C) The coordinator D) The end user, via an error message with no recovery
**Answer: C.** Centralizing error handling in the coordinator preserves consistency and observability. B violates the "no direct subagent communication" principle.
*Difficulty: Medium*

**Q4.** By default, do subagents inherit the coordinator's full conversation history?
A) Yes, always B) No — they have isolated context unless explicitly passed C) Only if using the same model D) Only for the first tool call
**Answer: B.** Isolated context is the exam's core principle here.
*Difficulty: Medium*

**Q5.** Four independent subagents take 15s each but the pipeline takes 60s. Best fix?
A) Use a faster model for subagents B) Add caching to the coordinator C) Emit all 4 Task calls in a single coordinator turn D) Merge all subagents into one
**Answer: C.** This enables true parallel execution. A reduces per-agent time only; B doesn't help distinct queries; D removes specialization/observability without solving the actual sequencing bug.
*Difficulty: Hard*

**Q6.** A research report on "AI in creative industries" is missing music, writing, and film despite all subagents succeeding. Root cause?
A) The synthesis agent failed to write well B) The subagents used the wrong tools C) The coordinator's decomposition was too narrow D) The model hallucinated
**Answer: C.** Decomposition defines the ceiling of possible coverage; subagents succeeded at the (too-narrow) tasks they were given.
*Difficulty: Hard*

**Q7.** Which is a valid use of an iteration cap in an agentic loop?
A) As the primary way to detect task completion B) As a safety-net circuit breaker, logged and alerted on C) As a replacement for stop_reason checks D) As a way to force shorter model responses
**Answer: B.** Caps are guardrails, not primary logic.
*Difficulty: Easy*

**Q8.** A scenario involves identity verification before a financial operation. The proposed fix is "add a stronger instruction to the system prompt." Correct assessment?
A) Correct — prompts are sufficient for compliance B) Incorrect — use a programmatic prerequisite gate instead C) Correct, if paired with a temperature of 0 D) Incorrect — this can only be solved with a bigger model
**Answer: B.** Prompt-only guidance is best-effort; compliance/financial stakes require deterministic programmatic enforcement.
*Difficulty: Medium*

**Q9.** What best describes model-driven decision-making?
A) A human-authored flowchart that Claude follows exactly B) Claude reasoning, at each step, about which action to take based on current context C) A fixed sequence of tool calls regardless of input D) Claude selecting tools at random
**Answer: B.**
*Difficulty: Easy*

**Q10.** Adaptive task decomposition is best suited for:
A) Highly repeatable, identical workflows B) Open-ended research/investigation where subtasks aren't known upfront C) Situations requiring strict regulatory audit trails only D) Tasks with exactly one step
**Answer: B.**
*Difficulty: Medium*

**Q11.** What is the risk specific to adaptive decomposition (vs. fixed pipelines)?
A) It cannot use tools B) It is harder to test exhaustively and can produce coverage gaps C) It always costs more tokens D) It cannot run in production
**Answer: B.**
*Difficulty: Medium*

**Q12.** Which of the following is an anti-pattern for loop termination?
A) Checking `stop_reason == "end_turn"` B) Parsing assistant text for the word "complete" C) Using a logged iteration cap as a safety net D) Appending tool_results before the next call
**Answer: B.** A, C, D are correct practices; B is the classic anti-pattern.
*Difficulty: Easy*

**Q13.** What must happen to a tool's output before the next loop iteration?
A) It's discarded once shown to the user B) It's appended to conversation history as a tool_result C) It's stored only in application logs, not sent back to Claude D) It's converted into a new system prompt
**Answer: B.**
*Difficulty: Easy*

**Q14.** Why is hub-and-spoke preferred over direct subagent-to-subagent (mesh) communication?
A) Mesh is technically impossible with the API B) Hub-and-spoke centralizes observability, error handling, and information flow control C) Mesh uses less context D) Hub-and-spoke is always faster
**Answer: B.**
*Difficulty: Medium*

**Q15.** A coordinator's synthesis step should include:
A) No evaluation — just concatenate subagent outputs B) A coverage/quality check with the ability to re-delegate on gaps C) A random sampling of subagent outputs only D) Rewriting each subagent's raw output verbatim
**Answer: B.** This is the iterative refinement best practice.
*Difficulty: Medium*

**Q16.** In a customer support scenario needing sequential, dependent lookups (order status → refund eligibility → refund action), the best architecture is:
A) A 5-agent hub-and-spoke system B) A single well-designed agentic loop C) A fixed pipeline with no Claude reasoning at all D) Direct mesh communication between three agents
**Answer: B.** Steps are tightly dependent; multi-agent orchestration adds overhead without benefit here.
*Difficulty: Hard*

**Q17.** Claude Code running non-interactively inside a CI/CD pipeline reviewing multiple PRs should ensure:
A) All PR reviews share one continuous context for consistency B) Each PR review run has isolated session context to avoid cross-contamination C) Reviews should reuse the exact same conversation object across PRs D) Session isolation is irrelevant in CI/CD
**Answer: B.**
*Difficulty: Medium*

**Q18.** What's the correct relationship between prompts and programmatic gates?
A) Prompts always override programmatic gates B) Programmatic gates are only for tool descriptions C) Prompts tell Claude what it should do; programmatic gates control what it can actually do D) They serve identical purposes
**Answer: C.**
*Difficulty: Medium*

**Q19.** Which scenario most justifies a fixed sequential pipeline over adaptive decomposition?
A) Open-ended market research B) A well-understood, repeatable compliance checklist process C) Ambiguous creative brainstorming D) Investigative journalism research
**Answer: B.**
*Difficulty: Medium*

**Q20.** What happens if you fail to append a tool_result before calling the API again?
A) Nothing, Claude remembers automatically B) Claude may act as if it never received that information, potentially repeating the tool call C) The API rejects the request D) The loop terminates immediately
**Answer: B.**
*Difficulty: Medium*

**Q21.** Which of these is a legitimate reason to increase subagent count in a research task?
A) To make the architecture look more sophisticated B) Because the task decomposes into genuinely independent, specialized subtopics C) Because the exam always rewards more agents D) To reduce token usage overall
**Answer: B.**
*Difficulty: Medium*

**Q22.** True isolation of subagent context means:
A) Subagents cannot use any tools B) Subagents don't automatically see the coordinator's full history unless it's explicitly passed C) Subagents cannot return results D) Subagents run on a different model
**Answer: B.**
*Difficulty: Easy*

**Q23.** A distractor answer to "how do I make my multi-agent pipeline faster" is:
A) Emit independent Task calls in a single turn B) Use a faster underlying model for each subagent, as the sole fix C) Cache repeated identical subagent queries D) Reduce coordinator overhead via clear synthesis criteria
**Answer: B.** It only helps per-agent latency, not the sequential-architecture problem — a classic distractor when presented as the *sole* fix.
*Difficulty: Hard*

**Q24.** Which best defines "programmatic enforcement"?
A) A strongly worded system prompt B) A deterministic, code-level check that blocks or gates an action C) A retry policy with no verification D) A user confirmation dialog only
**Answer: B.**
*Difficulty: Easy*

**Q25.** What's the main risk of merging all subagents into a single generalist agent?
A) It's always slower B) Loss of specialization and coordination observability, without necessarily fixing the underlying architecture problem C) It cannot use tools at all D) It violates API limits
**Answer: B.**
*Difficulty: Medium*

**Q26.** Coverage gap failures are most often caused by:
A) Subagent tool errors B) Model hallucination during synthesis only C) Overly narrow initial task decomposition D) Network timeouts
**Answer: C.**
*Difficulty: Medium*

**Q27.** The correct order of operations in a single loop iteration when Claude requests a tool is:
A) Execute tool → send request → append result B) Send request → receive tool_use → execute tool → append result → send request again C) Append result → execute tool → send request D) Execute tool → append result → discard request
**Answer: B.**
*Difficulty: Easy*

**Q28.** Which statement about parallel Task dispatch is TRUE?
A) It requires a special API parameter called `parallel: true` B) It happens automatically whenever multiple tool_use blocks appear in a single assistant response, and your app dispatches them concurrently C) It only works with exactly 2 subagents D) It's not supported by the Messages API
**Answer: B.**
*Difficulty: Medium*

**Q29.** In the exam's financial/compliance framing, which answer is almost always correct?
A) Strengthen the prompt language B) Add a programmatic prerequisite gate C) Increase temperature for more careful reasoning D) Add more few-shot examples
**Answer: B.**
*Difficulty: Easy*

**Q30.** What is a key disadvantage of model-driven decision-making?
A) It cannot use any tools B) Lower predictability compared to a pre-configured decision tree C) It cannot be logged D) It is deprecated
**Answer: B.**
*Difficulty: Easy*

**Q31.** Isolated subagent context primarily protects against:
A) API rate limits B) Context bloat/pollution and unintended cross-task information leakage C) Network failures D) Token pricing changes
**Answer: B.**
*Difficulty: Medium*

**Q32.** Which of the following is NOT a coordinator responsibility?
A) Task decomposition B) Executing specialized domain research itself instead of delegating C) Result aggregation D) Error handling
**Answer: B.** That's a subagent's job in a well-designed hub-and-spoke system.
*Difficulty: Medium*

**Q33.** A support agent scenario has no need for multiple specialized subagents. What signals this?
A) The task has many unrelated independent subtopics B) The task is a short, tightly sequential dependency chain C) The company has a large budget D) The user asked for "the fastest possible answer"
**Answer: B.**
*Difficulty: Medium*

**Q34.** What does "iterative refinement" refer to in orchestration?
A) Increasing the model's temperature repeatedly B) Coordinator evaluates synthesis, re-delegates gaps, and re-synthesizes C) Rewriting the system prompt after every failure D) Running the exact same subagent twice for redundancy only
**Answer: B.**
*Difficulty: Medium*

**Q35.** Why is checking "assistant text content" unreliable as a completion signal?
A) Text content is encrypted B) Claude can produce explanatory text alongside a tool_use block, so text presence doesn't imply the task is finished C) Text content is never returned by the API D) Text content always contains the word "end_turn"
**Answer: B.**
*Difficulty: Medium*

**Q36.** Which best distinguishes a hook/lifecycle callback from a system prompt instruction?
A) They're identical in effect B) A hook runs deterministically in code at a defined lifecycle point; a prompt instruction is a request to the model that it usually, but not always, follows precisely C) Hooks are slower D) Prompts execute before the API call; hooks execute after, always
**Answer: B.**
*Difficulty: Medium*

**Q37.** What's the correct exam framing for "should we use multi-agent orchestration for this task"?
A) Always use multi-agent for anything nontrivial B) Use the minimum architecture necessary — multi-agent when subtasks are genuinely independent/specialized, single-loop otherwise C) Multi-agent is required whenever more than 2 tools exist D) Multi-agent is only for coding tasks
**Answer: B.**
*Difficulty: Hard*

**Q38.** A coordinator delegates 4 subtasks sequentially across 4 separate turns instead of one. What's the architectural consequence?
A) No consequence, results are identical B) Total latency approaches the sum of all subagent times instead of the slowest one C) The API will reject subsequent calls D) Subagents will run out of context
**Answer: B.**
*Difficulty: Medium*

**Q39.** Which of these is a valid safety net (not primary mechanism) in agentic loop design?
A) `stop_reason` check B) A logged, alerted iteration cap C) Text keyword parsing D) Randomized early exit
**Answer: B.**
*Difficulty: Easy*

**Q40.** Overall, which single field should virtually all "how does the loop know to continue/stop" exam questions resolve to?
A) `stop_reason` B) `finish_condition` C) `loop_state` D) `agent_status`
**Answer: A.**
*Difficulty: Easy*

---

## 13. Revision Notes (One-Page Summary)

- Agentic loop = send → check `stop_reason` → (`tool_use`: execute + append result + repeat) or (`end_turn`: stop).
- `stop_reason` is the ONLY correct termination signal. Text parsing, iteration caps as primary logic, and text-presence checks are all anti-patterns.
- Iteration caps are valid, but only as logged safety nets, never as primary stop logic.
- Always append tool_results to history before the next call.
- Model-driven decisions = Claude reasons per step; pre-configured decision trees = hardcoded sequence. Use model-driven for ambiguous tasks, pre-configured/gated for compliance-critical steps.
- Hub-and-spoke: coordinator decomposes, delegates, aggregates, synthesizes, handles errors. Subagents never talk directly to each other.
- Subagents have isolated context by default — not a bug, a design choice.
- Parallel subagent execution requires multiple Task calls in ONE coordinator turn.
- Coverage gaps are usually a decomposition problem at the coordinator level, not a subagent execution problem.
- Iterative refinement: evaluate → re-delegate gaps → re-synthesize.
- Fixed pipelines suit repeatable workflows; adaptive decomposition suits open-ended research but risks coverage gaps.
- For financial/compliance/identity stakes: always prefer a programmatic prerequisite gate over a prompt instruction.
- Prompt-based guidance = "should"; programmatic enforcement = "can."
- Don't over-engineer: a tightly sequential, dependent task usually needs one good loop, not a multi-agent system.

---

## 14. Cheat Sheet

**Keywords/definitions**
- `stop_reason`: API field indicating why the model stopped generating; `tool_use` = continue loop, `end_turn` = stop.
- `tool_use` block: Claude's structured request to call a specific tool with specific input.
- `tool_result` block: your application's structured response containing the tool's output, appended to history.
- Coordinator: the hub agent that decomposes, delegates, aggregates, and synthesizes.
- Subagent: a specialized spoke agent with isolated context, handling one subtask.
- Hub-and-spoke: orchestration topology where all communication routes through one coordinator.
- Prerequisite gate: a code-level check that blocks an action until a condition is verified.
- Isolated context: subagents do not automatically inherit the coordinator's full history.
- Iterative refinement: evaluate → re-delegate → re-synthesize loop at the coordinator level.

**Decision tree — "Which architecture?"**
```
Is the task a short, tightly sequential dependency chain?
   YES → single agentic loop
   NO  → does it decompose into genuinely independent subtopics?
            YES → hub-and-spoke multi-agent, parallel dispatch
            NO  → reconsider decomposition before adding agents

Does the action have financial / identity / compliance consequences?
   YES → programmatic prerequisite gate (never prompt-only)
   NO  → prompt-based guidance may be sufficient
```

**Memory trick:** "STOP is the only real STOP" — `stop_reason` is your only real stop signal; everything else (caps, keywords) is a guardrail, not a gate.

**Memory trick:** "Hub talks, spokes don't" — all communication in hub-and-spoke passes through the coordinator.

---

## 15. Flash Cards (50)

1. Q: What field tells your app whether to continue the agentic loop? A: `stop_reason`.
2. Q: Which `stop_reason` value continues the loop? A: `tool_use`.
3. Q: Which `stop_reason` value ends the loop? A: `end_turn`.
4. Q: What must be appended to history after a tool executes? A: A `tool_result` block.
5. Q: Who actually executes tools — Claude or the application? A: The application.
6. Q: Is checking response text for "done" a valid completion signal? A: No — anti-pattern.
7. Q: Is an iteration cap a valid primary stop mechanism? A: No — valid only as a safety net.
8. Q: What is model-driven decision-making? A: Claude reasons per-step about which action to take.
9. Q: What is a pre-configured decision tree? A: A hardcoded, human-authored sequence of steps.
10. Q: When is pre-configured/gated logic preferred over model-driven? A: Compliance-critical or financial/identity steps.
11. Q: What is hub-and-spoke architecture? A: A coordinator manages all communication with specialized subagents.
12. Q: Do subagents talk directly to each other? A: No.
13. Q: Do subagents inherit the coordinator's full history by default? A: No — isolated context.
14. Q: What are the coordinator's 4 core responsibilities? A: Decompose, delegate, aggregate, synthesize (plus error handling).
15. Q: How do you trigger parallel subagent execution? A: Emit multiple Task calls in a single coordinator turn.
16. Q: What happens if Task calls are issued across separate turns instead? A: Execution becomes sequential; latency sums instead of maxing.
17. Q: What usually causes a "missing topic coverage" bug in multi-agent research? A: Overly narrow coordinator decomposition.
18. Q: What is iterative refinement? A: Evaluate synthesis → re-delegate gaps → re-synthesize.
19. Q: What is a fixed sequential pipeline? A: A predetermined, always-the-same-order set of subtasks.
20. Q: What is adaptive decomposition? A: Coordinator dynamically decides/generates subtasks based on the specific request.
21. Q: What's the main risk of adaptive decomposition? A: Coverage gaps if the initial decomposition is weak.
22. Q: What is a programmatic prerequisite gate? A: A code-level check that blocks an action until a condition is verified.
23. Q: What's the wrong fix for compliance-critical scenarios? A: Relying only on a system prompt instruction.
24. Q: Prompt-based guidance tells Claude what it ___? A: Should do.
25. Q: Programmatic enforcement tells the system what it ___? A: Can do.
26. Q: Is isolated subagent context a bug or a design choice? A: A deliberate design choice.
27. Q: What should you do if a subagent needs info from the coordinator's history? A: Explicitly pass that context — don't remove isolation globally.
28. Q: Why is mesh (direct subagent-to-subagent) communication avoided? A: Breaks centralized observability and consistent error handling.
29. Q: What's the correct fix for 4 parallel-capable subagents taking 4x as long as expected? A: Emit all Task calls in one turn for concurrent execution.
30. Q: Is "use a faster model" the correct fix for a sequential-execution bug? A: No — it only reduces per-agent time, not the architecture problem.
31. Q: When should you NOT use multi-agent orchestration? A: When the task is a short, tightly sequential dependency chain.
32. Q: What's the risk of merging all subagents into one generalist agent? A: Loss of specialization and observability.
33. Q: What does the coordinator do when coverage is insufficient? A: Re-delegates a targeted follow-up subtask.
34. Q: Give an example of a tool result being needed before proceeding. A: Support bot needs order status before checking backorder ETA.
35. Q: What signal should never replace `stop_reason`? A: Text-content or keyword parsing.
36. Q: What's a hook, conceptually? A: A callback firing at a defined lifecycle point to inject validation/logging/blocking logic.
37. Q: What's a lifecycle callback used for? A: Cross-cutting concerns like logging, metrics, cleanup at loop transitions.
38. Q: Should an iteration cap be silent or logged/alerted? A: Logged and alerted — treated as an exceptional safety event.
39. Q: What is session isolation in Claude Code CI/CD reviews used for? A: Preventing one PR review's context from leaking into another's.
40. Q: What's the exam's default answer bias for "financial consequences + proposed prompt-only fix"? A: It's the wrong answer — a gate is correct.
41. Q: What best characterizes the exam's distractors in this domain? A: Realistic architectural mistakes, not obviously wrong answers.
42. Q: Name one advantage of model-driven decisions. A: Handles novel/ambiguous situations flexibly.
43. Q: Name one disadvantage of model-driven decisions. A: Lower predictability than a fixed decision tree.
44. Q: What determines the "ceiling" of a multi-agent system's output completeness? A: The coordinator's decomposition step.
45. Q: True or false: Subagents can decide global task strategy. A: False — that's the coordinator's job.
46. Q: What's the minimum architecture principle? A: Use the simplest architecture that meets the reliability/observability requirement — don't over-engineer.
47. Q: What does "append tool_result before next call" prevent? A: Claude "forgetting" it requested that data / repeating identical tool calls.
48. Q: In the weather bot example, how many loop iterations were needed? A: 2 (one tool_use, one end_turn).
49. Q: In the support bot example needing 2 lookups, how many iterations? A: 3 (two tool_use iterations, one final end_turn).
50. Q: What's the single highest-yield concept to memorize for this domain? A: Loop control is governed exclusively by `stop_reason`; everything else is either a design choice (isolation) or a safety net (caps), never a substitute.

---

## 16. Exam Strategy for This Domain

- **Highest-yield concept:** `stop_reason` as the sole loop-control signal. A large fraction of Domain 1 questions, even ones that look like they're about something else, ultimately hinge on this.
- **Second highest-yield concept:** Hub-and-spoke coordinator responsibilities + subagent isolation + parallel dispatch via single-turn Task calls.
- **Third highest-yield concept:** Programmatic gates vs. prompt instructions, specifically in financial/compliance/identity scenarios.
- **Likely question pattern:** A scenario describes a system that is *technically working as designed* at the component level, but the *aggregate outcome* is wrong (e.g., missing coverage, slow pipeline). You're asked to find the architectural root cause. Always check decomposition and orchestration-layer decisions before blaming individual components.
- **Last-minute revision tip:** Re-read Section 13 (Revision Notes) and Section 8 (Common Exam Traps) one hour before the exam — these two sections cover the majority of repeat question patterns.
- **Time management:** Domain 1 questions tend to be longer/scenario-based; budget slightly more time per question here than in smaller domains, but don't overthink — the correct answer is almost always the option that maps cleanly onto one of the core principles above, not the most "sophisticated-sounding" option.

---

*End of Domain 1. Reply "Generate Domain 2" when you're ready to continue to Claude Code Configuration & Workflows.*
