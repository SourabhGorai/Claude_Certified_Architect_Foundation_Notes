# Domain 4: Tool Design & MCP Integration

- **Exam Weight:** 18%
- **Why this domain matters:** Tests whether you can design tools/MCP servers that Claude uses *correctly and reliably* in production — not just whether you know MCP exists.
- **Top 5 exam takeaways:**
  1. **Tool descriptions are prompts.** Vague/ambiguous descriptions are the #1 cause of wrong tool selection or misuse.
  2. **MCP standardizes the connection**, not the tool-calling mechanism itself — Claude still decides when/how to call tools the same way (via `tool_use`).
  3. Know MCP's three core primitives: **Tools** (model-controlled actions), **Resources** (app-controlled data), **Prompts** (user-controlled templates).
  4. **Tool results are just messages back to Claude** — errors should be returned as structured, readable text, not raw stack traces.
  5. MCP scopes (Local/Project/User) and transport types (stdio vs. HTTP/SSE) are a favorite factual-recall area.

---

## 1. Quick Overview

**Purpose:** Covers designing effective custom tools for Claude and integrating external systems via the Model Context Protocol (MCP) — the open standard for connecting AI models to tools/data/prompts.

**Where it fits:** Sits below Agentic Architecture (Domain 1, which governs *how* Claude loops through tool calls) — this domain is about designing the tools/servers themselves so that loop works reliably.

**Why it matters:** A well-orchestrated agent with badly designed tools still fails. Most real-world agent bugs trace back to poor tool descriptions, bad error handling, or wrong scoping — exactly what this domain tests.

---

## 2. Key Concepts

### 2.1 Tool Definition Anatomy
- **Definition:** A tool has a `name`, `description`, and `input_schema` (JSON Schema) that together tell Claude what the tool does and how to call it.
- **Why it matters:** Claude relies entirely on this metadata (not the underlying code) to decide when/how to use a tool.
- **When to use:** Every custom tool needs all three, written for a model audience, not a human API-doc audience.
- **Common mistake:** Reusing internal/technical API naming ("get_v2_data") instead of a clear, task-oriented name/description.
- **⭐ Exam Tip:** The `description` field is the single highest-leverage lever for correct tool selection — treat it as a mini-prompt.

### 2.2 Tool Description Best Practices
- **Definition:** Descriptions should state what the tool does, when to use it, what it returns, and edge cases/limitations.
- **Why it matters:** Ambiguous or overlapping descriptions across multiple tools cause Claude to pick the wrong one.
- **When to use:** Always — especially when several tools have similar-sounding purposes.
- **Common mistake:** Two tools with overlapping descriptions (e.g., `search_docs` and `find_docs`) with no differentiation, causing inconsistent tool choice.
- **⭐ Exam Tip:** Good descriptions include: purpose, expected inputs, what "success" looks like, and any known limitation ("does not support date ranges before 2020").

### 2.3 Tool Granularity (Scope of a Single Tool)
- **Definition:** Deciding how much a single tool should do — one narrow action vs. a broad multi-purpose action.
- **Why it matters:** Too many narrow tools increase selection errors and context/token overhead; overly broad tools become hard to specify correctly.
- **When to use:** Group closely-related, always-sequential actions into one tool; keep independent actions separate.
- **Common mistake:** Building one tool per tiny CRUD operation, exploding the tool list and confusing selection.
- **⭐ Exam Tip:** Favor **fewer, higher-level tools** that map to real tasks over many low-level, API-mirroring tools — a common scenario-question theme.

### 2.4 Error Handling & Tool Results
- **Definition:** When a tool call fails, the result returned to Claude should be a clear, structured, human-readable error message — not a raw exception/stack trace.
- **Why it matters:** Claude uses the tool result content to decide its next action (retry, ask user, try another tool); unreadable errors break that reasoning.
- **When to use:** Every tool's failure path, including validation errors, timeouts, and permission failures.
- **Common mistake:** Returning an empty result or raw JSON exception with no explanation on failure.
- **⭐ Exam Tip:** Tool errors should be returned as `is_error: true` **tool_result** content Claude can read and reason about — this lets Claude self-correct (e.g., retry with corrected parameters) instead of just breaking the turn.

### 2.5 Model Context Protocol (MCP) — Overview
- **Definition:** An open protocol standardizing how AI applications connect to external tools, data sources, and prompt templates via MCP **servers**.
- **Why it matters:** Removes the need for custom integration code per data source per app — "write once, connect to any MCP client."
- **When to use:** Connecting Claude to external systems (databases, SaaS apps, internal services) in a reusable, standardized way.
- **Common mistake:** Assuming MCP changes how Claude decides to call tools — it doesn't; MCP standardizes the **connection/transport**, not model reasoning.
- **⭐ Exam Tip:** MCP follows a client-server architecture: the **host app** (e.g., Claude Code) runs an **MCP client** that connects to one or more **MCP servers**.

### 2.6 MCP Primitives
- **Definition:** MCP defines three primitive types servers can expose: **Tools** (executable actions, model-invoked), **Resources** (readable data/context, app-invoked), **Prompts** (reusable templates, user-invoked).
- **Why it matters:** Distinguishing who controls invocation (model vs. app vs. user) is a core, frequently tested concept.
- **When to use:** Tools for actions Claude should decide to call; Resources for data the app attaches to context; Prompts for pre-built user-triggered workflows.
- **Common mistake:** Building a "tool" for something that's really just static reference data — should be a Resource instead (saves Claude from having to actively call it every time).
- **⭐ Exam Tip:** Memorize the control axis: **Tools = model-controlled, Resources = application-controlled, Prompts = user-controlled.**

### 2.7 MCP Transport Types
- **Definition:** MCP servers communicate via **stdio** (local subprocess, standard input/output) or **HTTP/SSE (Streamable HTTP)** (remote, network-based).
- **Why it matters:** Determines deployment model — local dev tools vs. shared remote services.
- **When to use:** stdio for local-only tools (file system, local git); HTTP/SSE for remote/shared servers (a hosted internal API).
- **Common mistake:** Assuming all MCP servers must be local processes — remote HTTP-based servers are equally valid and common for team-shared integrations.
- **⭐ Exam Tip:** stdio = simplest, local, one process per client. Streamable HTTP = supports remote hosting, multiple concurrent clients.

### 2.8 MCP Scopes & Configuration
- **Definition:** MCP servers can be registered at **Local** (personal, this project only), **Project** (`.mcp.json`, shared via git), or **User** (personal, all projects) scope.
- **Why it matters:** Mirrors the settings-scope pattern from Domain 2 — determines who is affected and whether config is shared.
- **When to use:** Project scope for team-shared integrations (checked into git); User scope for personal tools used across all projects; Local for personal, project-specific experiments.
- **Common mistake:** Committing credentials into `.mcp.json` (project/shared scope) instead of using environment variable references.
- **⭐ Exam Tip:** Precedence pattern mirrors settings: more specific/local scopes can add to, but org/security policy can still restrict, which servers are allowed to connect.

### 2.9 Tool Search / Progressive Tool Discovery
- **Definition:** Mechanisms (e.g., a `tool_search` style capability) that let Claude discover relevant tools/servers on demand rather than loading every tool definition into context up front.
- **Why it matters:** Reduces context bloat and selection errors when many tools/servers are connected.
- **When to use:** Environments with a large number of available tools/connectors (enterprise deployments with many MCP servers).
- **Common mistake:** Registering dozens of MCP servers all "always on," ballooning the context with tool definitions Claude rarely needs.
- **⭐ Exam Tip:** Scoping tools to a **subagent** (loading only relevant MCP servers/tools per subagent) is a common architecture pattern to control context and reduce wrong-tool selection (crossover with Domain 2 subagents).

### 2.10 MCP vs. Traditional API Integration
- **Definition:** Traditional integration = custom code per app/per API. MCP = a standardized protocol layer any MCP-compatible client can use against any MCP server.
- **Why it matters:** Understanding the reusability/interoperability benefit is central to "why MCP" scenario questions.
- **When to use:** MCP when you want an integration reusable across multiple AI applications/clients; direct API calls when building a single bespoke tool with no reuse need.
- **Common mistake:** Believing MCP is "just another SDK" — it's a protocol/standard, not a specific library.
- **⭐ Exam Tip:** MCP's core value proposition: **decouples tool/data providers from AI application clients**, similar in spirit to how LSP decoupled language tooling from editors.

---

## 3. Important Workflows

### 3.1 MCP Client-Server Connection
```
Host Application (e.g., Claude Code)
        │
        ▼
   MCP Client  ──connects──► MCP Server A (stdio, local)
        │
        └───────connects──► MCP Server B (HTTP/SSE, remote)
```

### 3.2 Tool Call Lifecycle (Same Regardless of MCP or Custom Tool)
```
Claude decides a tool is needed
        │
        ▼
tool_use block (name + input) generated
        │
        ▼
Host executes tool / forwards to MCP server
        │
        ▼
tool_result returned (success or is_error: true)
        │
        ▼
Claude reasons over result → next action or final answer
```

### 3.3 Choosing Tool vs. Resource vs. Prompt
```
Is it data the app should just attach to context?
   │Yes ──► Resource
   │No
   ▼
Is it a user-triggered reusable workflow template?
   │Yes ──► Prompt
   │No
   ▼
Is it an action Claude should decide to invoke?
   │Yes ──► Tool
```

---

## 4. Configuration / Syntax

### Example tool definition
```json
{
  "name": "get_customer_orders",
  "description": "Retrieves all orders for a given customer ID within a date range. Use this when the user asks about a specific customer's order history. Returns an empty list (not an error) if no orders exist. Does not support customer names — requires a numeric customer ID.",
  "input_schema": {
    "type": "object",
    "properties": {
      "customer_id": { "type": "integer" },
      "start_date": { "type": "string", "format": "date" },
      "end_date": { "type": "string", "format": "date" }
    },
    "required": ["customer_id"]
  }
}
```

### Example MCP server registration (project scope, `.mcp.json`)
```json
{
  "mcpServers": {
    "internal-crm": {
      "command": "npx",
      "args": ["-y", "@company/crm-mcp-server"],
      "env": { "CRM_API_KEY": "${CRM_API_KEY}" }
    }
  }
}
```

### Example remote (HTTP) MCP server
```json
{
  "mcpServers": {
    "hosted-analytics": {
      "url": "https://mcp.internal.company.com/analytics",
      "transport": "http"
    }
  }
}
```

### Example error tool_result
```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01A...",
  "is_error": true,
  "content": "Customer ID 48213 not found. Verify the ID or search by name using find_customer first."
}
```

### Configuration mistakes to avoid
- Hardcoding secrets in a committed `.mcp.json` instead of referencing environment variables.
- Registering too many always-on MCP servers, bloating context with unused tool definitions.
- Returning raw stack traces as tool_result content instead of actionable error text.
- Building a "tool" for static reference data that should be a Resource.

---

## 5. Best Practices

**Performance**
- Keep tool count per session manageable; use scoping (per-subagent MCP servers) for large tool catalogs.
- Prefer coarser, task-level tools over many fine-grained CRUD-style tools.

**Reliability**
- Write descriptions that state purpose, inputs, expected output, and known limitations.
- Return structured, informative errors (`is_error: true` + actionable text) so Claude can self-correct.
- Test tools with ambiguous/adversarial inputs, not just the happy path.

**Maintainability**
- Version MCP server configs in project scope (`.mcp.json`) for team sharing.
- Keep tool naming consistent across a toolset (e.g., verb_noun pattern).

**Security**
- Never embed secrets directly in shared config files — use environment variable references.
- Apply least-privilege scoping: only expose the MCP servers/tools a given session or subagent actually needs.
- Validate/sanitize tool inputs server-side; don't trust that Claude's input always matches intent.

---

## 6. Common Pitfalls

- **Vague/overlapping tool descriptions** causing Claude to pick the wrong tool.
- **Treating MCP as a tool-calling mechanism change** — it's a connection/transport standard; the underlying `tool_use` loop is unchanged.
- **Confusing Tools, Resources, and Prompts** — remember the control axis (model/app/user).
- **Raw error dumps** instead of structured, readable `tool_result` errors.
- **Over-granular tool design** (one tool per tiny operation) inflating the tool list and hurting selection accuracy.
- **Committing secrets** into project-scoped MCP config files.

---

## 7. Comparison Tables

### MCP vs. Traditional API Integration
| | MCP | Traditional API Integration |
|---|---|---|
| Reusability | Write once, any MCP client can connect | Custom code per app/integration |
| Standardization | Open protocol (tools/resources/prompts) | Ad hoc per API |
| Best for | Shared, reusable connections across AI apps | One-off, bespoke single-app integration |

### Tools vs. Resources vs. Prompts (MCP Primitives)
| | Tools | Resources | Prompts |
|---|---|---|---|
| Invoked by | Model (Claude decides) | Application | User |
| Purpose | Perform an action/computation | Provide read-only data/context | Reusable task templates |
| Analogy | Function call | File/data attachment | Slash-command template |

### stdio vs. HTTP/SSE Transport
| | stdio | HTTP / Streamable HTTP (SSE) |
|---|---|---|
| Location | Local subprocess | Remote/network |
| Setup | Simple, single-client | Supports multiple concurrent clients |
| Use case | Local dev tools, file system | Shared/enterprise remote services |

### Coarse-Grained vs. Fine-Grained Tools
| | Coarse-grained (task-level) | Fine-grained (CRUD-level) |
|---|---|---|
| Tool count | Few | Many |
| Selection accuracy | Higher | Lower (overlap/confusion risk) |
| Flexibility | Lower per-call | Higher, but harder to orchestrate |

---

## 8. Real-World Scenarios

**1. Problem:** Claude frequently calls the wrong tool between two similarly named search tools.
**Approach:** Rewrite both descriptions to clearly differentiate scope/use case (e.g., "use for internal docs" vs. "use for customer-facing help articles").
**Why:** Tool descriptions are the model's only signal for selection — ambiguity directly causes misuse.

**2. Problem:** A tool call fails due to an invalid customer ID, and the pipeline just shows a raw 500 error.
**Approach:** Return a structured `tool_result` with `is_error: true` and a clear, actionable message.
**Why:** Lets Claude reason about the failure and retry/correct instead of dead-ending.

**3. Problem:** An enterprise has 40 MCP servers connected, and Claude increasingly picks wrong tools or slows down.
**Approach:** Scope MCP servers per subagent/task rather than loading all 40 into every session.
**Why:** Reduces context bloat and tool-selection error rate (Domain 2 crossover: MCP servers scoped to subagents).

**4. Problem:** A team wants to expose a static list of product categories to Claude for reference.
**Approach:** Expose it as an MCP **Resource**, not a Tool.
**Why:** It's read-only reference data the app can attach directly, not an action Claude needs to actively decide to invoke.

**5. Problem:** A vendor integration needs to work across Claude Code, a custom internal chatbot, and a partner's AI app.
**Approach:** Build it as an MCP server rather than three separate bespoke integrations.
**Why:** MCP's protocol standardization allows reuse across any compliant client.

**6. Problem:** A tool has 15 near-duplicate parameters mirroring a legacy internal API 1:1.
**Approach:** Redesign the tool interface to be task-oriented and higher-level, not a mirror of the internal API.
**Why:** Coarser, purpose-built tools are easier for Claude to use correctly than raw API mirrors.

---

## 9. Certification Tips

⭐ **Frequently tested:** Tool description quality as the top lever for correct tool use; MCP's three primitives and their control axis; MCP not changing the underlying tool-calling loop; error-handling via `is_error`.

⭐ **Common distractors:** Answers suggesting MCP is "a new way for the model to decide to call tools" — it isn't; it's a connection standard.

⭐ **Trick questions:** Whether a piece of static data should be a Tool or a Resource (should be a Resource); whether transport type changes tool-calling semantics (it doesn't — only connection/deployment).

⭐ **Frequently confused topics:**
- Tools vs. Resources vs. Prompts (model/app/user control).
- MCP scopes (Local/Project/User) vs. settings scopes (Domain 2) — same conceptual pattern, different config surface.
- Coarse vs. fine-grained tool design tradeoffs.

---

## 10. Practice Questions

**Q1.** What is the single most important lever for correct tool selection by Claude?
A) The tool's internal code B) The tool's `description` field C) The transport type D) The MCP server's uptime
**Answer: B.**

**Q2.** In MCP, who controls the invocation of a Tool?
A) The application B) The user C) The model D) The MCP server admin
**Answer: C.**

**Q3.** In MCP, who controls the invocation of a Resource?
A) The model B) The application C) The user D) None — it's automatic with no control
**Answer: B.**

**Q4.** In MCP, who controls the invocation of a Prompt?
A) The model B) The application C) The user D) The MCP server
**Answer: C.**

**Q5.** What does MCP primarily standardize?
A) How the model decides to call tools B) The connection between AI applications and external tools/data C) The pricing of API calls D) The model's reasoning process
**Answer: B.**

**Q6.** Which transport type is best suited to a shared, remote, multi-client MCP server?
A) stdio B) HTTP/SSE (Streamable HTTP) C) Neither supports remote D) Both are local-only
**Answer: B.**

**Q7.** What should a failed tool call return to Claude?
A) An empty response B) A raw stack trace C) A structured `is_error: true` tool_result with actionable text D) Nothing — the turn should just end
**Answer: C.**

**Q8.** Why is over-granular tool design (one tool per tiny CRUD operation) a common mistake?
A) It's against MCP spec B) It increases selection errors and context overhead C) It's more secure D) It has no downside
**Answer: B.**

**Q9.** A team wants to expose static reference data (e.g., product categories) to Claude. What MCP primitive fits best?
A) Tool B) Resource C) Prompt D) Hook
**Answer: B.**

**Q10.** Where should MCP server credentials be stored for a project-scoped, git-shared config?
A) Hardcoded directly in `.mcp.json` B) Referenced via environment variables C) In the tool's `description` field D) In CLAUDE.md
**Answer: B.**

**Q11.** What is the main advantage of MCP over a traditional bespoke API integration?
A) It's always faster at runtime B) Reusability/interoperability across any MCP-compliant client C) It removes the need for a schema D) It eliminates all tool errors
**Answer: B.**

**Q12.** Which MCP scope pattern most closely mirrors Claude Code settings scopes (Domain 2)?
A) MCP has no scopes B) Local / Project / User scopes for server registration C) Only a single global scope exists D) Scopes only apply to Resources
**Answer: B.**

**Q13.** A large enterprise has dozens of MCP servers connected; Claude's tool selection is degrading. Best fix?
A) Add more servers B) Scope MCP servers per subagent/task instead of loading all at once C) Switch all servers to stdio D) Remove all tool descriptions
**Answer: B.**

**Q14.** Why is "does not support X" language valuable in a tool description?
A) It's required by JSON Schema B) It helps Claude avoid misusing the tool for unsupported cases C) It has no functional value D) It slows down tool calls
**Answer: B.**

---

## 11. One-Page Revision Sheet

- **Tool description = mini-prompt.** State purpose, inputs, output, and limitations.
- **Prefer coarse, task-level tools** over many fine-grained CRUD tools.
- **Errors:** return structured `is_error: true` + actionable text, never raw stack traces.
- **MCP = protocol for connections**, not a change to the tool-calling loop.
- **Three MCP primitives:** Tools (model-controlled), Resources (app-controlled), Prompts (user-controlled).
- **Transports:** stdio (local, single-client), HTTP/SSE (remote, multi-client).
- **MCP scopes:** Local (personal/project), Project (`.mcp.json`, shared), User (personal/all-projects) — mirrors settings scopes.
- **Never hardcode secrets** in shared MCP config; use env var references.
- **Scope tools/servers per subagent** to control context bloat in large deployments.
- **Static data → Resource; action → Tool; reusable user workflow → Prompt.**

---

## 12. Cheat Sheet

**Terminology**
- **MCP (Model Context Protocol)** — open standard connecting AI apps to tools/data/prompts.
- **MCP Client** — lives in the host app (e.g., Claude Code), connects to servers.
- **MCP Server** — exposes Tools/Resources/Prompts to clients.
- **Tool** — model-invoked executable action.
- **Resource** — application-invoked read-only data/context.
- **Prompt (MCP)** — user-invoked reusable template.
- **stdio** — local subprocess transport.
- **Streamable HTTP/SSE** — remote/network transport.
- **`is_error`** — tool_result flag marking a failed call.

**Architecture summary**
```
Host App (Claude Code)
   │
   ▼
MCP Client
   │
   ├──stdio──► Local MCP Server (e.g., filesystem)
   │
   └──HTTP───► Remote MCP Server (e.g., CRM, analytics)
                    │
                    ├── Tools (model decides)
                    ├── Resources (app attaches)
                    └── Prompts (user triggers)
```

**Decision tree**
```
Building a new capability for Claude?
   │
   ├─ Is it an action Claude should decide to call? → Tool
   ├─ Is it read-only data the app just attaches?   → Resource
   └─ Is it a user-triggered reusable template?     → Prompt

Need it reused across multiple AI apps/clients?
   │
   ├─ Yes → Build as MCP server
   └─ No  → Bespoke direct API integration is fine
```

**High-yield facts**
- Tool description quality is the #1 fix for wrong-tool-selection issues.
- MCP does not change how/why Claude decides to call a tool — only how the connection works.
- Tools/Resources/Prompts control axis: model / app / user.
- stdio = local; HTTP/SSE = remote, multi-client.
- Always return actionable, structured errors — never raw exceptions — as `tool_result`.
