# Domain 2: Claude Code Configuration & Workflows

- **Exam Weight:** 20%
- **Why this domain matters:** This is the second-largest domain. It tests whether you can configure Claude Code for real teams — settings scopes, CLAUDE.md, permissions, hooks, subagents, skills, plugins — not just use the CLI casually.
- **Top 5 exam takeaways:**
  1. Know the **settings precedence order**: Managed > CLI args > Local > Project > User. Permission rules *merge* across scopes; most other keys *override*.
  2. **CLAUDE.md is context, not enforcement.** Only hooks and permission rules are hard enforcement. This distinction is a favorite trick question.
  3. **Hooks are deterministic; skills/subagents/CLAUDE.md are probabilistic** (LLM decides). Pick hooks whenever a question says "must always happen."
  4. Know when to use **subagent vs skill vs plugin**: subagent = isolated context + own tools; skill = reusable prompt/workflow in main context; plugin = packaging/distribution of skills+agents+hooks+MCP together.
  5. Permission modes (`default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) each have a specific use case — expect scenario matching questions.

---

## 1. Quick Overview

**Purpose:** Claude Code is Anthropic's agentic CLI/IDE/desktop coding tool. "Configuration & Workflows" covers how architects tune its behavior for individuals, teams, and enterprises: settings files, memory, permissions, automation (hooks), delegation (subagents), reusable capability packages (skills, plugins), and non-interactive/CI usage.

**Where it fits:** Claude Code sits between the raw Claude API and the end developer. Configuration determines *safety* (permissions, sandboxing), *consistency* (CLAUDE.md, skills), *cost* (model selection, context management), and *scale* (managed settings, plugins, CI/CD).

**Why it's important for architects:** Foundation-level scenario questions often describe a team pain point (e.g., "developers keep re-explaining conventions," "we need to block writes to secrets," "CI needs to run Claude non-interactively") and ask you to pick the *correct configuration mechanism*.

---

## 2. Key Concepts

### 2.1 Settings Scopes
- **Definition:** Claude Code layers configuration across four scopes: **Managed** (org-enforced), **User** (`~/.claude/settings.json`), **Project** (`.claude/settings.json`, committed), **Local** (`.claude/settings.local.json`, gitignored).
- **Why it matters:** Determines who is affected and whether a setting is shareable via git.
- **When to use:** Managed = compliance/security; User = personal prefs; Project = team-shared config; Local = personal overrides/experiments.
- **Common mistake:** Assuming Local settings are shared with the team — they are gitignored and personal only.
- **⭐ Exam Tip:** Precedence for most keys: **Managed > CLI args > Local > Project > User**. Permission `allow`/`deny`/`ask` rules **merge** across all scopes instead of overriding (most-restrictive-wins for conflicts).

### 2.2 CLAUDE.md (Project Memory)
- **Definition:** A markdown file with persistent instructions, loaded into every session's context as a **user message**, not the system prompt.
- **Why it matters:** Standardizes conventions (build commands, architecture, style) across a team without re-explaining every session.
- **When to use:** Facts Claude should hold in *every* session — build/test commands, architecture, naming conventions. NOT for occasional/procedural steps (use a skill) or hard rules (use a hook/permission).
- **Common mistake:** Treating CLAUDE.md as enforcement. It's *context*; Claude can still deviate. Believing longer = better — files over ~200 lines reduce adherence.
- **⭐ Exam Tip:** CLAUDE.md loads by walking up the directory tree (root → cwd order); it survives `/compact` for the project root file (re-read from disk) but nested subdirectory CLAUDE.md files do not auto-reinject. `AGENTS.md` is NOT read directly — import it with `@AGENTS.md` or symlink it.

### 2.3 Auto Memory
- **Definition:** Claude-written notes (not user-written) saved automatically based on corrections/preferences, stored in `~/.claude/projects/<project>/memory/`.
- **Why it matters:** Captures learnings (debugging insights, discovered build quirks) without manual CLAUDE.md maintenance.
- **When to use:** Ongoing learnings Claude discovers itself; complements (doesn't replace) CLAUDE.md.
- **Common mistake:** Confusing Auto Memory with CLAUDE.md on the exam — CLAUDE.md = **you write it**; Auto Memory = **Claude writes it**. Only the first ~200 lines/25KB of `MEMORY.md` load per session; topic files load on demand.
- **⭐ Exam Tip:** Auto memory is machine-local and per-repo (shared across worktrees of the same repo), not synced across machines.

### 2.4 Permission Modes
- **Definition:** Session-wide modes controlling how tool-use approval works.
- **Why it matters:** Balances safety vs. velocity for different work types.
- **When to use:**
  - `default` — standard prompts for every risky action.
  - `acceptEdits` — auto-accept file edits/common FS commands (fast iterative coding).
  - `plan` — read-only research before presenting a plan (safe exploration of unfamiliar/risky changes).
  - `auto` — background classifier auto-approves/denies based on rules (scale trusted automation).
  - `dontAsk` — auto-**deny** anything not explicitly allowed (locked-down automation).
  - `bypassPermissions` — skip all prompts (dangerous; CI/sandboxed use only).
- **Common mistake:** Using `bypassPermissions` for convenience in a shared/production repo — it still blocks a few hard-coded destructive patterns (e.g. `rm -rf /`) but is otherwise wide open.
- **⭐ Exam Tip:** A **PreToolUse hook returning `deny` overrides even `bypassPermissions`** — hooks can tighten permissions but never loosen past explicit deny rules. This is a classic trick question.

### 2.5 Hooks
- **Definition:** User-defined shell (or HTTP/MCP-tool/prompt/agent) commands that fire deterministically at lifecycle events (e.g., `PreToolUse`, `PostToolUse`, `Stop`, `SessionStart`).
- **Why it matters:** The only mechanism that **guarantees** an action happens/is blocked, regardless of what the LLM decides.
- **When to use:** Auto-formatting after edits, blocking edits to protected files, notifications, audit logging, compliance gates.
- **Common mistake:** Using CLAUDE.md instructions ("always run lint before committing") when the requirement is a hard rule — that should be a `PreToolUse`/`Stop` hook instead.
- **⭐ Exam Tip:** Exit codes: **0 = no objection** (normal flow continues); **2 = block** (stderr fed back to Claude as feedback); other codes = proceed + show a non-blocking error. `PreToolUse` hooks fire **before** the permission-mode check, so they can override even `bypassPermissions`.

### 2.6 Subagents
- **Definition:** Specialized assistants with their own context window, system prompt, tool restrictions, and (optionally) model — invoked to isolate or parallelize work.
- **Why it matters:** Preserves main-conversation context by keeping verbose exploration/output in a separate window; enables tool/permission restriction and cost control (route to cheaper models).
- **When to use:** Verbose operations (test runs, log analysis), parallel independent research, enforcing restricted tool access (e.g., read-only DB agent).
- **Common mistake:** Using a subagent for a task needing frequent iterative back-and-forth with shared context — subagents start with a **fresh context** and don't see conversation history (except **forks**, which inherit full history).
- **⭐ Exam Tip:** Built-in subagents: **Explore** (read-only search, skips CLAUDE.md/git status), **Plan** (read-only research for plan mode, skips CLAUDE.md/git status), **general-purpose** (all tools, full context load). A **fork** (`/fork`) is the exception that *does* inherit the full parent conversation.

### 2.7 Skills
- **Definition:** Markdown files with YAML frontmatter (`SKILL.md`) that package reusable instructions/prompts/scripts, auto-discovered and invoked by Claude when relevant (or explicitly via slash command).
- **Why it matters:** Keeps CLAUDE.md lean by moving occasional/procedural knowledge into on-demand-loaded packages; reduces context cost vs. always-loaded CLAUDE.md content.
- **When to use:** Repeatable workflows (e.g., PDF generation, a specific migration procedure) not needed in every session.
- **Common mistake:** Confusing Skills (run in the **main conversation context**) with Subagents (run in **isolated context**). Also: putting a skill's content into CLAUDE.md, bloating every session.
- **⭐ Exam Tip:** Skills can restrict tool access (`allowed-tools` in frontmatter), be scoped to personal/project/plugin locations, and can be run inside a subagent via `context: fork` in the skill (inverse of preloading skills into a subagent via the `skills` field).

### 2.8 Plugins
- **Definition:** Distributable bundles that can include skills, subagents (agents), hooks, MCP servers, LSP servers, and themes — installed via marketplaces.
- **Why it matters:** The standard way to **share** a complete capability (e.g., a security-review workflow) across teams/projects without copy-pasting config.
- **When to use:** When you want to package multiple related extensions (skill + hook + MCP server) for reuse/distribution; enterprise-wide standardization via managed marketplaces.
- **Common mistake:** Thinking a plugin is just a skill — plugins are a **packaging/distribution layer** that can bundle several extension types together.
- **⭐ Exam Tip:** Plugin subagents do **not** support `hooks`, `mcpServers`, or `permissionMode` frontmatter fields (security restriction) — copy the agent file to `.claude/agents/` if you need those.

### 2.9 Output Styles
- **Definition:** Configuration that adjusts Claude's **system prompt** to change its default behavior/persona persistently (e.g., more explanatory, more concise).
- **Why it matters:** Distinguishes from skills (on-demand instructions) and CLAUDE.md (context, not system prompt) — output styles are a **system-prompt-level, session-wide** customization.
- **When to use:** Persistent behavior changes that should apply broadly, not situationally.
- **Common mistake:** Using an output style when a one-off instruction or skill would suffice.
- **⭐ Exam Tip:** `outputStyle` is one of the few settings that's read once at session start (applies on `/clear` or restart, not live).

### 2.10 MCP Configuration (brief — full depth in Domain 4)
- **Definition:** `.mcp.json` (project) / `~/.claude.json` (user/local) register external MCP servers as tool providers.
- **Why it matters:** Extends Claude Code's tool access to external systems.
- **When to use:** Connecting databases, issue trackers, browser automation, etc.
- **Common mistake:** Not understanding **scope hierarchy**: Local > Project > User for MCP server definitions (same general pattern as settings).
- **⭐ Exam Tip:** MCP servers can also be scoped **only to a subagent** via the `mcpServers` frontmatter field — keeps the server's tools out of the main conversation's context entirely.

### 2.11 Non-Interactive (Headless) Mode
- **Definition:** `claude -p "<prompt>"` runs Claude Code without an interactive session — used for CI/CD, scripts, automation.
- **Why it matters:** Enables Claude Code in build pipelines, git hooks, scheduled jobs.
- **When to use:** CI checks, automated PR review, batch processing piped via stdin/stdout.
- **Common mistake:** Expecting `PermissionRequest` hooks to fire in headless mode — they **don't**; use `PreToolUse` hooks for automated permission decisions instead.
- **⭐ Exam Tip:** Headless mode supports streaming JSON output, custom system prompts via `--append-system-prompt`, and session continuation — key for CI integration questions.

---

## 3. Important Workflows

### 3.1 First-Session Project Setup
```
Clone repo
   │
   ▼
Run /init  ──────────► generates starter CLAUDE.md
   │
   ▼
Run /memory ─────────► refine CLAUDE.md
   │
   ▼
Run /mcp, /agents ───► configure servers & subagents
   │
   ▼
Run /permissions ────► set allow/deny rules
```

### 3.2 The Hook Lifecycle (Deterministic Enforcement)
```
User/Claude Action
   │
   ▼
PreToolUse hook ───► exit 2? ──Yes──► BLOCK (feedback to Claude)
   │ exit 0
   ▼
Tool Executes
   │
   ▼
PostToolUse hook ───► (cannot undo, can flag/log/lint)
```

### 3.3 Subagent Delegation
```
Main Conversation (full context)
   │  "verbose task detected"
   ▼
Delegate to Subagent (fresh, isolated context)
   │  subagent runs tools, generates lots of output
   ▼
Subagent returns SUMMARY ONLY
   │
   ▼
Main Conversation context stays clean
```

### 3.4 Team Standardization Flow (Enterprise)
```
Org Admin
   │
   ▼
managed-settings.json / MDM policy ─► enforced org-wide (cannot be overridden)
   │
   ▼
Project .claude/settings.json ──────► team-shared (git-committed)
   │
   ▼
Developer .claude/settings.local.json ─► personal overrides (gitignored)
```

---

## 4. Configuration / Syntax

### Settings file locations
| Scope | Location | Shared? |
|---|---|---|
| Managed | `managed-settings.json` (OS-specific system path) or MDM/server-managed | Yes (IT-deployed) |
| User | `~/.claude/settings.json` | No |
| Project | `.claude/settings.json` | Yes (git) |
| Local | `.claude/settings.local.json` | No (gitignored) |

### Example settings.json
```json
{
  "permissions": {
    "allow": ["Bash(npm run test *)"],
    "deny": ["Bash(curl *)", "Read(./.env)"]
  },
  "env": { "CLAUDE_CODE_ENABLE_TELEMETRY": "1" },
  "model": "claude-sonnet-5",
  "outputStyle": "Explanatory"
}
```

### Example hook (block protected file edits)
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "./scripts/protect-files.sh" }
        ]
      }
    ]
  }
}
```

### Example subagent frontmatter
```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices. Use proactively after changes.
tools: Read, Grep, Glob
model: sonnet
permissionMode: default
---
You are a senior code reviewer...
```

### Configuration mistakes to avoid
- Committing `.claude/settings.local.json` (defeats its purpose — it's meant to be personal/gitignored).
- Writing a hard rule into CLAUDE.md instead of a hook (unenforced).
- Forgetting the matcher on a hook (fires on *every* event of that type — e.g., `PermissionRequest` with no matcher auto-approves *everything*, a dangerous mistake).
- Assuming subagents inherit conversation history (only **forks** do).
- Putting frequently-changing or rarely-needed info directly in CLAUDE.md instead of a skill (wastes context every session).

---

## 5. Best Practices

**Performance / Cost**
- Move occasional/procedural instructions from CLAUDE.md into **skills** (loaded on demand, not every session).
- Use cheaper models (Haiku) for subagents doing simple/high-volume work.
- Keep CLAUDE.md under ~200 lines; use path-scoped rules (`.claude/rules/`) for large projects.

**Reliability**
- Use **hooks**, not CLAUDE.md instructions, for anything that must *always* happen (formatting, blocking, logging).
- Use `plan` mode before large/risky changes to get a reviewable plan first.

**Maintainability**
- Store project subagents/skills in version control (`.claude/agents/`, `.claude/skills/`) so the whole team benefits.
- Use plugins to package and distribute related config (skills + hooks + MCP) as a unit.

**Security**
- Use `permissions.deny` and managed settings for hard-enforced restrictions (secrets, protected paths) — these can't be bypassed by permission mode changes.
- Avoid `bypassPermissions` outside of sandboxed/CI environments.
- Restrict subagent tool access (`tools`/`disallowedTools`) to the minimum needed (least privilege).

---

## 6. Common Pitfalls

- **Treating CLAUDE.md as a security boundary.** It's context Claude *tries* to follow; it is not enforced. Use hooks/permissions for actual enforcement.
- **Expecting settings.json changes to require a restart.** Most settings (permissions, hooks) hot-reload; `model` and `outputStyle` are read once at session start.
- **Assuming local settings merge like permissions do.** Only permission rules merge across scopes; most scalar settings simply override by precedence.
- **Forgetting hooks run in parallel.** Multiple hooks on the same event all execute; for `PreToolUse`, the most restrictive decision wins (`deny` > `ask` > `allow`).
- **Not distinguishing Explore/Plan subagents from custom/general-purpose ones.** Explore and Plan skip CLAUDE.md and git status by design (fast, cheap research); other subagents load both.
- **Using a hook where a skill would suffice (or vice versa).** Hooks = deterministic/always; skills = LLM-invoked, judgment-based.

---

## 7. Comparison Tables

### CLAUDE.md vs. Hooks vs. Skills vs. Subagents
| Mechanism | Enforced? | Scope | Loaded | Best for |
|---|---|---|---|---|
| CLAUDE.md | No (context only) | Project/user/org | Every session (in full) | Standing conventions, architecture facts |
| Hooks | Yes (deterministic) | Any settings scope | Fires on lifecycle events | Must-always-happen rules, blocking, formatting |
| Skills | No (LLM decides to invoke) | Personal/project/plugin | On demand | Reusable occasional workflows |
| Subagents | N/A (isolation, not enforcement) | Personal/project/plugin | Fresh context per invocation | Isolating verbose work, tool restriction, parallelism |

### Settings Scopes
| Scope | Overridable by user? | Shared with team? | Typical use |
|---|---|---|---|
| Managed | No | Yes (IT) | Compliance, security policy |
| Project | Yes (by Local) | Yes (git) | Team standards, shared hooks/MCP |
| Local | N/A (highest user-controlled) | No | Personal overrides, testing |
| User | Yes (by Project/Local) | No | Personal prefs across all projects |

### Subagent vs. Fork
| | Subagent | Fork |
|---|---|---|
| Context | Fresh, isolated | Full parent history inherited |
| System prompt | Own definition | Same as main session |
| Model | Own `model` field (or inherit) | Same as main session |
| Use case | Focused, repeatable task with own rules | Side task needing full context, no re-explaining |

### Permission Modes
| Mode | Prompts? | Risk | Typical use |
|---|---|---|---|
| default | Yes, every risky action | Low | Standard interactive coding |
| acceptEdits | No, for edits/common FS ops | Medium | Fast iterative coding you trust |
| plan | N/A (read-only) | Very low | Safe exploration before big changes |
| auto | Classifier-based | Medium | Scaled automation w/ guardrails |
| dontAsk | Auto-deny unlisted | Low (restrictive) | Locked-down automation |
| bypassPermissions | Never | High | CI/sandbox only |

---

## 8. Real-World Scenarios

**1. Problem:** A team keeps re-explaining the same build/test commands every session.
**Approach:** Add them to a project `CLAUDE.md` via `/init`.
**Why:** Standing, always-needed context — ideal CLAUDE.md use case.

**2. Problem:** Compliance requires that Claude *never* edit `.env` or files under `secrets/`, regardless of what any developer configures locally.
**Approach:** Add a `permissions.deny` rule in **managed settings** (or a `PreToolUse` hook returning exit 2).
**Why:** Managed settings can't be overridden by user/project/local scopes; hooks are deterministic and fire even in `bypassPermissions` mode.

**3. Problem:** Running a full test suite produces thousands of lines of log output that would blow up the main context.
**Approach:** Delegate to a subagent: "run the test suite and report only failing tests."
**Why:** Subagents isolate verbose output in their own context and return only a summary.

**4. Problem:** A CI pipeline needs Claude Code to auto-review every PR without any interactive prompts.
**Approach:** Use headless mode (`claude -p`) with a `PreToolUse` hook for automated allow/deny decisions (not `PermissionRequest`, which doesn't fire headlessly).
**Why:** `PermissionRequest` hooks are interactive-only; automated pipelines need `PreToolUse`.

**5. Problem:** Multiple teams in a monorepo have conflicting CLAUDE.md files from other teams cluttering context.
**Approach:** Use `claudeMdExcludes` to skip irrelevant CLAUDE.md files/globs.
**Why:** Purpose-built setting for large monorepos with per-team memory files.

**6. Problem:** A specific migration procedure is used once every few months, not every session.
**Approach:** Package it as a **skill**, not CLAUDE.md content.
**Why:** Skills load on demand, saving context in the sessions that don't need it.

**7. Problem:** Leadership wants a repeatable, shareable "security review" capability (custom subagent + hook + MCP server) rolled out to every engineering team.
**Approach:** Package as a **plugin** and publish to an internal marketplace.
**Why:** Plugins are the distribution unit for bundling multiple extension types together.

**8. Problem:** A developer wants Prettier to run automatically after every file edit, with no exceptions.
**Approach:** `PostToolUse` hook matched on `Edit|Write` calling Prettier.
**Why:** Deterministic, always-on formatting — a textbook hook use case.

**9. Problem:** An architect wants to test a large refactor plan before any code changes are made.
**Approach:** Use **plan mode** (`/plan`) to research and present a plan for approval first.
**Why:** Plan mode is read-only until the plan is explicitly approved.

---

## 9. Certification Tips

⭐ **Frequently tested:** Settings precedence order; CLAUDE.md is *not* enforcement; hook exit codes (0 vs 2); PreToolUse hooks overriding bypassPermissions; subagent vs. fork context inheritance.

⭐ **Common distractors:** Options that suggest "just add it to CLAUDE.md" for a hard-enforcement requirement — this is almost always wrong when the scenario says "must always" or "regardless of permission mode."

⭐ **Trick questions:** Questions asking what happens when Managed and Local settings conflict (Managed always wins, except permission rules which merge with Managed still taking most-restrictive precedence). Also: PermissionRequest hooks not firing in headless/CI mode.

⭐ **Frequently confused topics:**
- Skills vs. Subagents (context: shared vs. isolated).
- CLAUDE.md vs. Auto Memory (who writes it).
- Hooks vs. Skills (deterministic vs. LLM-judgment).
- Plugins vs. Skills (packaging/distribution vs. a single reusable prompt).

---

## 10. Practice Questions

**Q1.** Which settings scope takes the highest precedence for most non-permission settings?
A) Project B) User C) Managed D) Local
**Answer: C.** Managed settings cannot be overridden by any other scope.

**Q2.** A CLAUDE.md instruction says "never commit directly to main," but a developer does so anyway with a raw git command. What is the most likely explanation?
A) CLAUDE.md is corrupted B) CLAUDE.md is context, not enforced configuration C) The developer disabled CLAUDE.md D) This is a bug
**Answer: B.** CLAUDE.md guides behavior but isn't a hard enforcement layer.

**Q3.** Which hook exit code blocks a tool call and feeds the reason back to Claude?
A) 0 B) 1 C) 2 D) 127
**Answer: C.**

**Q4.** True or False: A PreToolUse hook that returns `deny` can be bypassed by running the session in `bypassPermissions` mode.
A) True B) False
**Answer: B — False.** Hooks fire before the permission-mode check and can override even bypass mode.

**Q5.** Which built-in subagent is used automatically during Plan Mode's research phase?
A) Explore B) Plan C) general-purpose D) code-reviewer
**Answer: B.**

**Q6.** Which mechanism should you use to guarantee that Prettier runs after every file edit, with no exceptions?
A) CLAUDE.md instruction B) A skill C) A PostToolUse hook D) Auto memory
**Answer: C.**

**Q7.** What is the key difference between a subagent and a fork?
A) Forks use a different model B) Forks inherit the full parent conversation; subagents start fresh C) Subagents are always cheaper D) There is no difference
**Answer: B.**

**Q8.** Where should a personal, machine-specific setting that should NOT be shared with the team be placed?
A) `.claude/settings.json` B) `.claude/settings.local.json` C) Managed settings D) `CLAUDE.md`
**Answer: B.**

**Q9.** Why do the built-in Explore and Plan subagents skip loading CLAUDE.md and git status?
A) They are broken B) To keep research fast and inexpensive C) Because they lack permission D) Because CLAUDE.md doesn't apply to subagents
**Answer: B.**

**Q10.** In a CI pipeline running Claude Code headlessly, which hook type should be used to make automated permission decisions?
A) PermissionRequest B) PreToolUse C) Notification D) SessionStart
**Answer: B.** PermissionRequest hooks don't fire in non-interactive (`-p`) mode.

**Q11.** What is the primary purpose of a plugin in Claude Code?
A) A single reusable prompt B) A bundle of skills, agents, hooks, and MCP servers for shared distribution C) A permission mode D) A model alias
**Answer: B.**

**Q12.** Which file does Claude Code read for project instructions if a repo already has an `AGENTS.md`?
A) It reads AGENTS.md directly B) It ignores AGENTS.md entirely C) It reads CLAUDE.md, which can import AGENTS.md via `@AGENTS.md` D) It merges both automatically without configuration
**Answer: C.**

**Q13.** What happens to permission rules (allow/deny/ask) when defined at multiple settings scopes?
A) Only the highest-precedence scope applies B) They merge across scopes, most restrictive wins on conflict C) They are ignored if conflicting D) Only Local scope permission rules are honored
**Answer: B.**

**Q14.** Which output best distinguishes "Auto Memory" from "CLAUDE.md"?
A) Auto Memory is written by the user; CLAUDE.md by Claude B) Auto Memory is written by Claude; CLAUDE.md by the user C) They are identical D) CLAUDE.md is temporary; Auto Memory is permanent
**Answer: B.**

**Q15.** A team wants a subagent that can only run SELECT SQL queries, never write operations. What's the best approach?
A) Trust the system prompt alone B) A PreToolUse hook on the subagent that validates and blocks write SQL C) CLAUDE.md instructions D) Remove Bash entirely so it can't run any SQL
**Answer: B.** (Removing Bash entirely, D, would prevent it from running SELECT too — the hook approach allows reads while blocking writes.)

**Q16.** What is the default behavior when a matcher is omitted from a hook configuration?
A) The hook never fires B) The hook fires on every occurrence of that event C) The hook fires once D) An error is thrown
**Answer: B.**

**Q17.** Which command initializes a project with a starter CLAUDE.md?
A) `/memory` B) `/init` C) `/config` D) `/agents`
**Answer: B.**

**Q18.** What is a key context-cost benefit of skills over CLAUDE.md content?
A) Skills use less disk space B) Skills load on demand rather than every session C) Skills are faster to write D) Skills bypass permissions
**Answer: B.**

**Q19.** In a monorepo, what setting excludes irrelevant CLAUDE.md files from other teams?
A) `disableBundledSkills` B) `claudeMdExcludes` C) `autoMemoryEnabled` D) `allowedMcpServers`
**Answer: B.**

**Q20.** Which permission mode is appropriate ONLY for CI/sandboxed environments due to skipping virtually all prompts?
A) `default` B) `acceptEdits` C) `plan` D) `bypassPermissions`
**Answer: D.**

---

## 11. One-Page Revision Sheet

- **Precedence (non-permission settings):** Managed > CLI args > Local > Project > User.
- **Permission rules:** merge across scopes; most restrictive wins.
- **CLAUDE.md:** context, not enforcement; written by user; loaded every session (in full); >200 lines hurts adherence; project-root file survives `/compact`.
- **Auto Memory:** written by Claude; per-repo; only first 200 lines/25KB of `MEMORY.md` loads at session start.
- **Hooks:** deterministic; exit 0 = no objection, exit 2 = block + feedback; `PreToolUse` fires before permission-mode check (can override `bypassPermissions`); `PermissionRequest` doesn't fire in headless mode.
- **Permission modes:** default (prompt all) / acceptEdits (auto-accept edits) / plan (read-only) / auto (classifier) / dontAsk (auto-deny) / bypassPermissions (skip almost all — CI only).
- **Subagents:** fresh isolated context by default; Explore & Plan skip CLAUDE.md/git status; forks inherit full history.
- **Skills:** on-demand, LLM-invoked, run in main context; good for occasional workflows.
- **Plugins:** distributable bundles of skills + agents + hooks + MCP + more.
- **Output styles:** persistent system-prompt-level customization; read once at session start.
- **Headless mode (`claude -p`):** for CI/scripts; no interactive prompts; use `PreToolUse` hooks for automated decisions.
- **Decision rule:** "must always happen" → hook. "standing fact every session" → CLAUDE.md. "occasional reusable workflow" → skill. "isolate/parallelize/restrict" → subagent. "share as a package" → plugin.

---

## 12. Cheat Sheet

**Terminology**
- **CLAUDE.md** — user-written persistent instructions (context, unenforced).
- **Auto Memory** — Claude-written learnings, stored per-repo.
- **Hook** — deterministic shell/HTTP/prompt/agent command fired on lifecycle events.
- **Subagent** — isolated-context specialized assistant.
- **Fork** — subagent variant that inherits full conversation history.
- **Skill** — on-demand reusable prompt/workflow (SKILL.md + frontmatter).
- **Plugin** — distributable bundle of skills/agents/hooks/MCP/themes.
- **Output style** — persistent system-prompt-level behavior customization.
- **Permission mode** — session-wide approval policy (default/acceptEdits/plan/auto/dontAsk/bypassPermissions).

**Key settings files**
```
~/.claude/settings.json           # User scope
.claude/settings.json             # Project scope (git-shared)
.claude/settings.local.json       # Local scope (gitignored)
managed-settings.json / MDM       # Managed scope (org-enforced)
CLAUDE.md / .claude/CLAUDE.md     # Project memory
CLAUDE.local.md                   # Personal project memory (gitignored)
.claude/agents/                   # Project subagents
~/.claude/agents/                 # User subagents
.claude/rules/                    # Path-scoped instruction files
```

**Architecture summary (mental model)**
```
            ┌────────────────────────┐
            │   Managed Settings      │  (org enforced, top precedence)
            └───────────┬─────────────┘
                         │
            ┌────────────▼─────────────┐
            │ Project / User / Local    │  (settings.json layers)
            └────────────┬─────────────┘
                         │
     ┌───────────────────┼────────────────────┐
     ▼                    ▼                    ▼
 CLAUDE.md            Hooks                Permissions
 (context)        (deterministic)         (allow/ask/deny)
     │                    │                    │
     └──────────► Main Conversation ◄──────────┘
                         │
          ┌──────────────┼───────────────┐
          ▼              ▼               ▼
      Skills        Subagents         Plugins
   (on-demand,   (isolated context, (bundle: skills+
   main context)  tool-restricted)   agents+hooks+MCP)
```

**Memory tricks**
- "**M**anaged **M**ust win" — Managed settings always take top precedence.
- "**C**LAUDE.md = **C**ontext, not **C**ontrol" — never treat it as enforcement.
- "**H**ooks **H**appen no matter what" — deterministic, override even bypass mode.
- "**F**ork = **F**ull history" — the only subagent variant with inherited context.

**High-yield facts**
- Settings precedence: Managed > CLI args > Local > Project > User.
- Permission rules merge; everything else overrides by precedence.
- Hook exit codes: 0 = proceed, 2 = block (stderr → Claude).
- `PermissionRequest` hooks: interactive only, skipped in `-p` headless mode.
- Explore/Plan subagents: skip CLAUDE.md and git status by design.
- CLAUDE.md target size: under ~200 lines for best adherence.
- Auto Memory load limit: first 200 lines or 25KB of `MEMORY.md`.
