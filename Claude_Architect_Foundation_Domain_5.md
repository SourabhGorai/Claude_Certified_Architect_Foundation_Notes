# Domain 5: Context Management & Reliability

- **Exam Weight:** 15%
- **Why this domain matters:** Smallest domain, but tests whether you can keep an agent working correctly as conversations/tasks grow long — context limits, degradation, and recovery patterns.
- **Top 5 exam takeaways:**
  1. **Context window is finite** — know the tradeoffs of compaction, summarization, and sub-agent isolation as mitigation strategies.
  2. **"Lost in the middle"** — models attend better to information at the start/end of context than in the middle; this drives prompt-ordering and retrieval decisions.
  3. **Context rot / degradation** — quality of reasoning can decline as irrelevant/redundant tokens accumulate, even before the hard limit is hit.
  4. Know the **difference between context window and memory** (session-scoped vs. persistent across sessions).
  5. Reliability patterns: retries, independent verification passes, and self-review limitations (a model rationalizes its own prior reasoning more than an independent reviewer would).

---

## 1. Quick Overview

**Purpose:** Covers strategies for managing limited context windows and building reliable agentic systems that don't degrade over long sessions or complex multi-step tasks.

**Where it fits:** Cuts across every other domain — orchestration (Domain 1), Claude Code sessions (Domain 2), and tool use (Domain 4) all eventually hit context/reliability limits this domain addresses directly.

**Why it matters:** Long-running agents are the norm in production; this domain tests whether you know *when* and *how* to intervene before quality degrades or the context window overflows.

---

## 2. Key Concepts

### 2.1 Context Window Limits
- **Definition:** The finite number of tokens (input + output) a model can process in a single request/session.
- **Why it matters:** Exceeding it causes hard failures; approaching it causes degraded reasoning even without hitting the limit.
- **When to use:** Always monitor token usage in long-running agent sessions or large document processing.
- **Common mistake:** Assuming "more context is always better" — irrelevant context can hurt accuracy, not just cost.
- **⭐ Exam Tip:** Context window ≠ memory. The window resets each new session; memory (CLAUDE.md, Auto Memory, external stores) persists across sessions independently of the window.

### 2.2 Context Rot / Degradation
- **Definition:** The tendency for model output quality to decline as context fills with irrelevant, redundant, or stale information — a gradual effect, not a hard cliff.
- **Why it matters:** A session can "still work" technically while giving worse answers well before hitting the token limit.
- **When to use:** Recognize this as a reason to proactively manage context, not just react to overflow errors.
- **Common mistake:** Waiting until a hard context-limit error occurs before addressing bloat, missing the earlier quality decline.
- **⭐ Exam Tip:** Symptoms include the model losing track of earlier instructions, repeating itself, or ignoring recently stated constraints — a favorite scenario-question setup ("the agent used to follow the rule but stopped after 40 turns").

### 2.3 Lost-in-the-Middle Effect
- **Definition:** Models tend to attend more reliably to information placed at the **beginning** or **end** of the context than content buried in the middle.
- **Why it matters:** Affects how you order retrieved documents, instructions, and the final task/question in a prompt.
- **When to use:** When placing multiple large chunks of reference data, put the most critical piece first or last, not buried mid-context.
- **Common mistake:** Dumping many retrieved documents in arbitrary order and expecting equal attention to all.
- **⭐ Exam Tip:** This reinforces the Domain 3 rule: put long context early, put the specific instructions/question at the end (the two positions of highest attention).

### 2.4 Compaction / Summarization
- **Definition:** Compressing prior conversation history into a shorter summary to free up context space while preserving essential information (e.g., Claude Code's `/compact`).
- **Why it matters:** Lets long sessions continue without losing all prior context, at the cost of some detail/fidelity.
- **When to use:** Long-running sessions approaching context limits where full history isn't all still relevant.
- **Common mistake:** Compacting too late (after quality has already degraded) or too aggressively (losing details needed later).
- **⭐ Exam Tip:** Compaction is lossy — some file-level/project-root memory (e.g., CLAUDE.md) is explicitly re-read from disk after compaction to restore key context, but arbitrary conversational detail is not guaranteed to survive.

### 2.5 Sub-Agent Context Isolation (Reliability Pattern)
- **Definition:** Delegating verbose or independent sub-tasks to sub-agents with their own fresh context, keeping the main conversation's context clean.
- **Why it matters:** Prevents the main context from filling with noisy intermediate output (logs, search results, tool chatter).
- **When to use:** Any high-volume, low-signal task (running tests, crawling many files) where only the outcome matters to the main flow.
- **Common mistake:** Running large exploratory searches directly in the main context instead of delegating, causing avoidable context bloat (Domain 1/2 crossover).
- **⭐ Exam Tip:** This is the primary **architectural** reliability lever for context management — isolate, don't just compress.

### 2.6 Self-Review Limitations & Independent Verification
- **Definition:** A model that generated an output tends to retain reasoning context from generation, making it less likely to critically question its own decisions in the same session.
- **Why it matters:** Self-review (asking the same instance "check your work") catches fewer subtle issues than an independent review pass.
- **When to use:** High-stakes verification (code review, compliance checks, financial calculations) should use a **second, independent instance** without the generator's reasoning context.
- **Common mistake:** Relying solely on "please double-check your answer" in the same conversation for critical validation.
- **⭐ Exam Tip:** Independent review instances (fresh context, no prior reasoning) catch more subtle issues than self-review instructions or even extended thinking within the same session — a directly tested exam fact.

### 2.7 Multi-Pass Review (Large-Scale Reliability Pattern)
- **Definition:** Splitting large reviews (e.g., of a big codebase) into **per-file/local analysis passes** plus a separate **cross-file/integration pass**.
- **Why it matters:** Avoids attention dilution and contradictory findings that occur when trying to review everything in one giant pass.
- **When to use:** Large-scale code review, multi-document audits, or any review task too big for one reliable single pass.
- **Common mistake:** Attempting one mega-review pass across dozens of files, leading to shallow or inconsistent findings.
- **⭐ Exam Tip:** Pattern: local (per-file) passes for isolated issues + a separate integration pass for cross-file data flow/consistency — don't conflate the two into one pass.

### 2.8 Confidence-Calibrated Reporting
- **Definition:** Having a review/verification pass self-report a confidence level alongside each finding, enabling calibrated routing (e.g., low-confidence findings get extra scrutiny or human review).
- **Why it matters:** Not all findings are equally reliable; calibration helps prioritize limited human review time.
- **When to use:** Automated review pipelines feeding into human triage.
- **Common mistake:** Treating every automated finding as equally certain, wasting reviewer time on low-value flags or missing high-confidence critical ones.
- **⭐ Exam Tip:** Confidence reporting is a refinement layered on top of independent review/multi-pass patterns, not a replacement for them.

### 2.9 Retrieval & Just-in-Time Context Loading
- **Definition:** Loading only the context/data actually needed for the current step (on-demand retrieval, skills loaded on demand, resources fetched as needed) rather than front-loading everything.
- **Why it matters:** Reduces token usage and avoids diluting attention with irrelevant material (ties directly to context rot).
- **When to use:** Large knowledge bases, many available tools/skills/MCP resources — load progressively rather than all at once.
- **Common mistake:** Pre-loading an entire knowledge base/document set into context "just in case," rather than retrieving relevant chunks on demand.
- **⭐ Exam Tip:** This principle underlies several Domain 2/4 mechanisms (skills load on demand, MCP tool_search-style discovery) — Domain 5 tests the *reliability rationale* behind them.

### 2.10 Error Recovery & Retry Patterns
- **Definition:** Designing agent loops to handle failures gracefully — bounded retries, fallback strategies, and clear stopping conditions instead of infinite loops.
- **Why it matters:** Reliable agents must fail safely rather than loop indefinitely on an unrecoverable error or silently give up.
- **When to use:** Any tool call or sub-task that can transiently fail (network calls, rate limits, ambiguous tool results).
- **Common mistake:** No retry limit (infinite loop risk) or no fallback/escalation path when retries are exhausted.
- **⭐ Exam Tip:** Good design pairs a **bounded retry count** with an explicit **escalation/stop condition** (e.g., ask the user, log and halt) — matches the Domain 1 "avoid infinite loop" anti-pattern theme.

---

## 3. Important Workflows

### 3.1 Context Degradation & Recovery
```
Long session progresses
        │
        ▼
Context fills with history/tool output
        │
        ▼
Quality symptoms appear (repetition, forgotten rules) ──► "context rot"
        │
        ▼
Trigger compaction / delegate to sub-agent / start fresh session
        │
        ▼
Key persistent context (CLAUDE.md) re-read from disk
```

### 3.2 Independent Review Pattern
```
Instance A generates code (retains reasoning context)
        │
        ▼
Instance B (fresh context, no prior reasoning) reviews independently
        │
        ▼
Findings reported with confidence levels
        │
        ▼
Low-confidence findings ──► human review
High-confidence findings ──► auto-flag / auto-fix
```

### 3.3 Multi-Pass Review for Large Codebases
```
Codebase
   │
   ▼
Per-file local analysis passes (parallel) ──► local issues found
   │
   ▼
Cross-file integration pass ──► data-flow / consistency issues found
   │
   ▼
Combined, de-duplicated findings report
```

---

## 4. Configuration / Syntax

### Illustrative context-budget checklist (conceptual, not literal syntax)
```
1. Is this data needed for every step? → keep in main context
2. Is this data needed only for one sub-task? → delegate to sub-agent
3. Is this document large and only partially relevant? → retrieve just-in-time (RAG-style), not whole
4. Is history getting long with declining relevance? → compact / summarize
5. Is a finding high-stakes? → route to independent review, not self-review
```

### Retry/escalation pseudo-pattern
```
attempt = 0
while attempt < MAX_RETRIES:
    result = call_tool()
    if result.success: break
    attempt += 1
if not result.success:
    escalate_to_human_or_log_and_stop()
```

### Configuration mistakes to avoid
- No cap on retries (risk of infinite loop / runaway cost).
- Treating context window size as the only signal to manage (ignoring gradual context rot).
- Relying on the same instance's self-check as the sole verification step for high-stakes output.
- Loading entire documents/knowledge bases into context instead of just-in-time retrieval.
- Reviewing an entire large codebase in a single unstructured pass.

---

## 5. Best Practices

**Performance**
- Use just-in-time retrieval instead of front-loading large knowledge bases.
- Delegate high-volume, low-signal work to sub-agents to keep main context lean.

**Reliability**
- Use independent review instances (not self-review) for high-stakes verification.
- Split large reviews into per-file + integration passes.
- Set bounded retries with a clear escalation/stop condition.

**Maintainability**
- Compact proactively (based on symptoms of degradation), not only when hitting hard limits.
- Keep persistent, must-survive context (e.g., CLAUDE.md) in files re-read from disk rather than relying on in-conversation memory alone.

**Security**
- Ensure compaction/summarization doesn't silently drop safety-relevant constraints — verify critical rules persist (re-injected from files, not just conversational memory).

---

## 6. Common Pitfalls

- **Assuming self-review is sufficient** for critical checks — the generating instance is less likely to challenge its own prior reasoning.
- **Reviewing large scopes in one pass**, causing shallow, inconsistent, or contradictory findings.
- **Confusing context window with memory** — the window is session-scoped; memory (CLAUDE.md/Auto Memory/external store) persists independently.
- **Ignoring "lost in the middle"** when ordering prompts — burying the key instruction mid-context.
- **No retry/escalation bound**, risking infinite loops or silent failure.
- **Waiting for a hard context error** instead of noticing early quality degradation ("context rot") symptoms.

---

## 7. Comparison Tables

### Context Window vs. Memory
| | Context Window | Memory (CLAUDE.md / Auto Memory) |
|---|---|---|
| Scope | Single session/request | Persists across sessions |
| Size | Fixed, finite | Effectively unbounded (files on disk) |
| Reset | Clears on new session/compaction | Survives (re-read from disk) |
| Analogy | RAM | Disk storage |

### Self-Review vs. Independent Review
| | Self-Review (same instance) | Independent Review (new instance) |
|---|---|---|
| Retains prior reasoning? | Yes | No |
| Catches subtle issues? | Lower | Higher |
| Best for | Quick sanity checks | High-stakes/critical verification |

### Single-Pass vs. Multi-Pass Review
| | Single-Pass | Multi-Pass (local + integration) |
|---|---|---|
| Scope | Entire codebase/document at once | Split: per-file local + cross-file integration |
| Risk | Attention dilution, contradictions | Lower — focused passes, then reconciled |
| Best for | Small scope | Large-scale review |

---

## 8. Real-World Scenarios

**1. Problem:** An agent that reliably followed a formatting rule for the first 30 turns starts ignoring it later in a long session.
**Approach:** Recognize this as context rot; trigger compaction or restart with key rules re-injected from CLAUDE.md.
**Why:** Degradation from accumulated, less-relevant context — not a bug in the rule itself.

**2. Problem:** Claude reviews its own generated code and reports "looks good," but a bug slips into production.
**Approach:** Route critical code through an independent reviewer instance with no prior generation context.
**Why:** Self-review retains the generator's reasoning and rationalizes its own choices.

**3. Problem:** A security audit across 200 files in one pass produces shallow, inconsistent findings.
**Approach:** Split into per-file local passes plus a separate cross-file integration pass.
**Why:** Reduces attention dilution and contradictory results seen in single mega-passes.

**4. Problem:** A RAG pipeline stuffs 20 retrieved documents into the prompt regardless of relevance, and answer quality is inconsistent.
**Approach:** Retrieve only the most relevant chunks just-in-time; place the most critical one first/last.
**Why:** Reduces irrelevant tokens (context rot) and works with, not against, the lost-in-the-middle effect.

**5. Problem:** An automated pipeline retries a failing tool call indefinitely, running up cost with no resolution.
**Approach:** Add a bounded retry count and an explicit escalation path (flag for human review).
**Why:** Reliable systems must fail safely, not loop forever.

**6. Problem:** A team assumes conversation memory persists after `/compact` runs.
**Approach:** Clarify that compaction is lossy; only certain persistent files (CLAUDE.md) are explicitly re-read from disk afterward.
**Why:** Distinguishes context-window content (compactable/lossy) from durable memory (file-backed).

---

## 9. Certification Tips

⭐ **Frequently tested:** Self-review vs. independent review reliability difference; lost-in-the-middle prompt ordering; context window vs. memory distinction; multi-pass review rationale.

⭐ **Common distractors:** Answers suggesting "just ask Claude to double-check itself" as sufficient for high-stakes verification — always weaker than an independent pass.

⭐ **Trick questions:** Whether hitting the hard context limit is the *only* sign of a context problem (it's not — context rot degrades quality earlier); whether compaction preserves everything (it doesn't — it's lossy, though key files are re-read from disk).

⭐ **Frequently confused topics:**
- Context window (session-scoped) vs. memory (persistent) — same conceptual split as Domain 2's CLAUDE.md/Auto Memory but framed here at the reliability level.
- Sub-agent isolation (architectural fix, Domain 2/5 crossover) vs. compaction (compression fix) — both manage context but via different mechanisms.
- Single independent review vs. multi-pass review — independent review addresses *who* reviews; multi-pass addresses *how much scope* one pass covers.

---

## 10. Practice Questions

**Q1.** What does "context rot" refer to?
A) A hard token-limit error B) Gradual quality decline as irrelevant/redundant context accumulates C) A network failure D) A permission error
**Answer: B.**

**Q2.** Why does an independent review instance catch more subtle issues than self-review?
A) It uses a different model entirely, always B) It lacks the generator's prior reasoning context, so it isn't biased to rationalize earlier decisions C) It has a larger context window D) It always runs slower, allowing more analysis
**Answer: B.**

**Q3.** What is the "lost in the middle" effect?
A) Models forget the system prompt entirely B) Models attend less reliably to information placed in the middle of context vs. the start/end C) Models lose network connectivity mid-session D) A bug specific to compaction
**Answer: B.**

**Q4.** What is the key difference between context window and memory?
A) They are the same thing B) Context window is session-scoped/finite; memory persists across sessions C) Memory is always smaller than the context window D) Context window persists forever
**Answer: B.**

**Q5.** What is the recommended pattern for reviewing a very large codebase reliably?
A) One single pass across all files B) Per-file local passes plus a separate cross-file integration pass C) Self-review only D) Skip review for files over 500 lines
**Answer: B.**

**Q6.** What happens to conversational detail during compaction?
A) Nothing is lost B) It's lossy — some detail is compressed away, though key files like CLAUDE.md are re-read from disk C) Compaction is illegal in Claude Code D) All history is deleted permanently with no summary
**Answer: B.**

**Q7.** Why delegate high-volume, low-signal tasks (e.g., running a large test suite) to a sub-agent?
A) It's required by the API B) It isolates verbose output, keeping the main context clean and reducing context rot C) Sub-agents are always faster D) It removes the need for error handling
**Answer: B.**

**Q8.** What is a key benefit of confidence-calibrated reporting in review pipelines?
A) It replaces the need for independent review B) It helps route low-confidence findings to extra human scrutiny C) It guarantees zero false positives D) It eliminates the need for multi-pass review
**Answer: B.**

**Q9.** What is a good design pattern for handling a tool call that may transiently fail?
A) Retry indefinitely until it succeeds B) Bounded retries with a clear escalation/stop condition C) Never retry, fail immediately D) Ignore the failure silently
**Answer: B.**

**Q10.** Why is just-in-time retrieval preferred over front-loading an entire knowledge base into context?
A) It's required by MCP B) It reduces irrelevant tokens, lowering context rot risk and cost C) It increases hallucination D) It has no effect on reliability
**Answer: B.**

---

## 11. One-Page Revision Sheet

- **Context rot:** gradual quality decline from accumulated irrelevant/redundant context — happens before hitting hard limits.
- **Lost in the middle:** attend best to start/end of context; avoid burying key info mid-context.
- **Context window ≠ memory:** window is session-scoped/finite; memory (CLAUDE.md, Auto Memory) persists across sessions.
- **Compaction is lossy:** summarizes history; key persistent files are re-read from disk afterward, but arbitrary detail isn't guaranteed to survive.
- **Self-review is weaker than independent review** for catching subtle issues — the generator rationalizes its own prior reasoning.
- **Multi-pass review:** split large scopes into per-file/local passes + a cross-file/integration pass.
- **Confidence-calibrated findings:** route low-confidence flags to human review.
- **Sub-agent isolation:** delegate high-volume/low-signal work to keep main context clean.
- **Bounded retries + escalation:** never retry indefinitely; always have a stop/escalate condition.
- **Just-in-time retrieval:** load only what's needed for the current step, not the whole knowledge base.

---

## 12. Cheat Sheet

**Terminology**
- **Context rot** — gradual reasoning-quality decline from context bloat.
- **Lost in the middle** — reduced attention to mid-context information.
- **Compaction** — lossy compression of conversation history to free context space.
- **Independent review** — verification by a fresh instance with no prior generation context.
- **Multi-pass review** — local (per-file) passes + separate integration (cross-file) pass.
- **Confidence-calibrated reporting** — findings tagged with confidence for triage routing.
- **Just-in-time (JIT) context loading** — retrieving only currently-needed data/tools.

**Decision rules**
- Quality declining but no hard error yet? → suspect context rot; compact or delegate.
- Critical output needing verification? → independent review instance, not self-review.
- Reviewing a large codebase/document set? → multi-pass (local + integration), not one mega-pass.
- Tool call might transiently fail? → bounded retries + escalation path.
- Large reference material, only partly relevant? → retrieve just-in-time, don't front-load all of it.

**High-yield facts**
- Context degradation can occur well before the hard token limit is reached.
- Self-review is measurably weaker than independent review for subtle-issue detection.
- Compaction is lossy; CLAUDE.md-style files are explicitly re-read from disk to restore key context.
- Lost-in-the-middle → put critical info at start or end of prompt, not buried mid-context.
- Reliable agent loops always pair retries with a bounded stop/escalation condition.
