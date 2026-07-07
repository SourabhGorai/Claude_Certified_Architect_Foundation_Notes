# Domain 3: Prompt Engineering & Structured Output

- **Exam Weight:** 20%
- **Why this domain matters:** The exam assumes you can already write a basic prompt. What it actually tests is whether you can design **reliable, production-grade prompts and structured outputs** — schemas, error handling, and where structure guarantees stop.
- **Top 5 exam takeaways:**
  1. **`tool_use` with a JSON schema guarantees syntax, not semantics.** A response can be perfectly valid JSON and still be factually/logically wrong.
  2. Mark a schema field `required` **only if the data is always present** — a required field with no source data pushes Claude to fabricate.
  3. Use `type: ["string", "null"]` for fields that may legitimately be absent.
  4. Know prompt structure order and **why XML tags outperform prose** for separating instructions/context/examples.
  5. System prompt vs. user prompt: system = role/rules/persistent; user = task/data/turn-specific. Don't confuse with CLAUDE.md (Domain 2).

---

## 1. Quick Overview

**Purpose:** Covers how to write prompts and design structured outputs that behave reliably at scale — not one-off chat responses.

**Where it fits:** Sits directly beneath Agentic Architecture (Domain 1) — good orchestration is worthless if the underlying prompts/schemas are unreliable.

**Why it matters:** Production systems need machine-parseable, predictable output. This domain tests the gap between "looks right" and "is correct."

---

## 2. Key Concepts

### 2.1 Prompt Structure & Ordering
- **Definition:** Effective prompts separate role, context/reference data, instructions, examples, and the actual task — often with clear delimiters.
- **Why it matters:** Poorly structured prompts cause instruction-following failures, especially with long context.
- **When to use:** Any production prompt, especially with retrieved documents or multi-step instructions.
- **Common mistake:** Burying the actual task/question at the top before the reference data — long context is best placed **before** final instructions.
- **⭐ Exam Tip:** Recommended order: long-form data/context → detailed instructions/examples → the specific question/task at the end (recency helps the model attend to the ask).

### 2.2 XML Tags for Structuring
- **Definition:** Using tags like `<document>`, `<instructions>`, `<example>` to delimit distinct parts of a prompt.
- **Why it matters:** Prevents Claude from confusing instructions with data, and makes multi-part prompts easier to parse and reference.
- **When to use:** Any prompt combining instructions + reference material + examples.
- **Common mistake:** Mixing instructions and data in the same unstructured block, causing the model to treat instructions as content or vice versa.
- **⭐ Exam Tip:** No fixed "canonical" tag set is required — consistency within a prompt matters more than the exact tag names chosen.

### 2.3 System Prompt vs. User Prompt
- **Definition:** System prompt sets role, persistent rules, and behavior; user prompt (turns) carries the task, data, and conversation.
- **Why it matters:** Confusing the two leads to instructions being ignored (put in the wrong slot) or unnecessarily repeated every turn.
- **When to use:** Persistent identity/rules/tone → system prompt. Task-specific/turn-specific content → user turn.
- **Common mistake:** Treating CLAUDE.md as a system prompt — it is injected as **context in a user message**, not as the system prompt (Domain 2 crossover — common trick).
- **⭐ Exam Tip:** System prompts are a good place for **role assignment** ("You are a...") since it anchors tone/expertise for the whole session.

### 2.4 Chain-of-Thought / Extended Thinking
- **Definition:** Prompting Claude to reason step-by-step before answering, or using the model's extended thinking capability for harder problems.
- **Why it matters:** Improves accuracy on multi-step/logical tasks; lets you audit reasoning.
- **When to use:** Complex analysis, math, multi-step decisions — not for simple lookups (adds latency/cost with no benefit).
- **Common mistake:** Requesting chain-of-thought AND strict structured-output-only in the same response without separating the two (reasoning contaminates the parseable output).
- **⭐ Exam Tip:** For tool use/structured output, keep reasoning **outside** the final structured payload — e.g. thinking block separate from the `tool_use` block, or an explicit "reasoning" field that isn't the one your pipeline parses for the answer.

### 2.5 Few-Shot Examples
- **Definition:** Providing example input/output pairs in the prompt to demonstrate the desired format/behavior.
- **Why it matters:** More reliable than describing a format in prose alone, especially for edge cases and tone.
- **When to use:** Ambiguous formatting requirements, edge-case handling, tone-matching tasks.
- **Common mistake:** Providing only "happy path" examples — the model won't know how to handle edge cases not demonstrated.
- **⭐ Exam Tip:** Include at least one edge-case example (e.g., missing data, ambiguous input) when reliability under imperfect input matters.

### 2.6 Structured Output via Tool Use / JSON Schema
- **Definition:** Defining an input schema (JSON Schema) for a "tool" purely to force Claude's response into that schema shape via `tool_use`, even when no real tool is executed.
- **Why it matters:** Eliminates syntax errors (malformed JSON, missing braces/quotes) — the model is constrained to emit valid JSON matching the schema.
- **When to use:** Any pipeline that parses Claude's output programmatically (extraction, classification, form-filling).
- **Common mistake:** Assuming schema validity = correctness. A `stated_total` field can still mathematically not match the sum of `line_items` even though the JSON is perfectly valid.
- **⭐ Exam Tip:** **Schemas guarantee structure, not truth.** This is the single most heavily tested distinction in this domain — expect multiple scenario questions built around it.

### 2.7 Schema Design Best Practices
- **Definition:** Careful choices about `required` vs. optional fields, types, and null-handling in your output schema.
- **Why it matters:** A required field with no available source data forces the model to invent a value to satisfy the schema — a direct cause of hallucination in structured pipelines.
- **When to use:** Whenever field presence isn't guaranteed by the input data.
- **Common mistake:** Marking every field `required` "to be safe" — this backfires and increases fabrication risk.
- **⭐ Exam Tip:** Use `type: ["string", "null"]` (or omit from `required`) for optional fields; only mark fields `required` when the source data is **always** present.

### 2.8 Prompt Chaining & Decomposition
- **Definition:** Breaking a complex task into a sequence of smaller prompts, each handling one sub-task, with outputs feeding into the next step.
- **Why it matters:** Improves reliability over a single mega-prompt; makes failures easier to isolate and debug.
- **When to use:** Multi-stage transformations (e.g., extract → validate → summarize) or when a single prompt's instructions become too complex to reliably follow.
- **Common mistake:** Chaining steps that don't need isolation, adding latency/cost without a reliability benefit.
- **⭐ Exam Tip:** Prefer chaining when a single prompt would need to hold too many simultaneous instructions/roles — the "one prompt, one job" principle.

### 2.9 Prefilling & Format Control
- **Definition:** Starting Claude's response with partial text (a "prefill") to force a specific starting format (e.g., pre-filling `{` to force JSON, or a fixed opening phrase).
- **Why it matters:** A strong, cheap lever for output-format control without complex prompting.
- **When to use:** Enforcing an output must start a certain way (e.g., skip preambles, start directly with JSON/XML).
- **Common mistake:** Forgetting prefilled text isn't repeated back — the prefill is not regenerated, only continued.
- **⭐ Exam Tip:** Prefilling is unavailable/ignored in extended-thinking mode for the final answer — thinking blocks must come first uncontaminated.

### 2.10 Validation & Semantic Error Handling
- **Definition:** Additional logic (code or a second Claude call) that checks structured output for semantic correctness (cross-field consistency, business rules) beyond schema validity.
- **Why it matters:** Since schemas can't guarantee semantics, production systems need a validation layer.
- **When to use:** High-stakes structured extraction (financial totals, medical data, compliance fields).
- **Common mistake:** Treating "it parsed successfully" as "it's correct" and skipping semantic validation entirely.
- **⭐ Exam Tip:** A common pattern: independent second-pass validation (parse → validate business rules → flag/re-prompt on mismatch) rather than trusting the first structured response outright.

---

## 3. Important Workflows

### 3.1 Reliable Structured Extraction Pipeline
```
Input document
     │
     ▼
Prompt + JSON Schema (tool_use)
     │
     ▼
Claude returns tool_use block ──► Guaranteed valid JSON (syntax)
     │
     ▼
Post-hoc Validation Layer ──► Checks semantics (totals, required logic)
     │
     ▼
  Pass? ──No──► Flag / re-prompt with error context
     │ Yes
     ▼
Downstream system consumes data
```

### 3.2 Prompt Chaining
```
Raw Input
   │
   ▼
Prompt 1: Extract entities
   │
   ▼
Prompt 2: Validate/cross-check entities
   │
   ▼
Prompt 3: Summarize/format final output
   │
   ▼
Final Structured Result
```

---

## 4. Configuration / Syntax

### Minimal structured-output tool definition
```json
{
  "name": "extract_invoice",
  "description": "Extract invoice fields",
  "input_schema": {
    "type": "object",
    "properties": {
      "invoice_number": { "type": "string" },
      "due_date": { "type": ["string", "null"] },
      "line_items": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "description": { "type": "string" },
            "amount": { "type": "number" }
          },
          "required": ["description", "amount"]
        }
      },
      "stated_total": { "type": "number" }
    },
    "required": ["invoice_number", "line_items", "stated_total"]
  }
}
```
Forcing structured output: set `tool_choice` to force use of this specific tool (rather than letting Claude choose freely).

### Prompt skeleton with XML tags
```
<role>You are a financial data extraction assistant.</role>

<document>
{{document_text}}
</document>

<instructions>
Extract only fields explicitly present in the document.
Do not infer or calculate missing values.
</instructions>

<example>
Input: ...
Output: {"invoice_number": "INV-001", "due_date": null, ...}
</example>

Now extract the data from the document above.
```

### Configuration mistakes to avoid
- Marking optional business fields as `required` — forces fabrication.
- Mixing "reasoning" text into the same field your code parses as the final answer.
- Omitting an edge-case example when the input data is often messy/incomplete.
- Relying on prose format instructions ("respond in JSON") instead of `tool_use`/schema enforcement for anything parsed downstream.

---

## 5. Best Practices

**Performance**
- Use `tool_choice` to force a specific tool when you always want structured output (avoids Claude "explaining" instead of returning data).
- Keep schemas minimal — only fields you'll actually use downstream.

**Reliability**
- Separate reasoning from final structured answer (thinking block vs. tool_use block).
- Add a semantic validation layer after schema-valid parsing.
- Use `null`-able types for optional fields.

**Maintainability**
- Version your schemas; document why each field is required/optional.
- Keep few-shot examples up to date with real edge cases from production.

**Security**
- Never let untrusted document content override your `<instructions>` block — treat retrieved/user content as data, not instructions (prompt injection risk).

---

## 6. Common Pitfalls

- **Confusing schema validity with correctness** — the top-tested pitfall in this domain.
- **Over-requiring fields**, causing fabricated values when data is genuinely missing.
- **Blending reasoning and final answer** in one field, making downstream parsing pick up chain-of-thought text by accident.
- **No edge-case examples**, so the model has no signal for how to handle incomplete/ambiguous input.
- **Treating CLAUDE.md/persistent config as prompt engineering** — this domain is about crafting request-level prompts and schemas, not project memory (that's Domain 2).

---

## 7. Comparison Tables

### JSON (tool_use) vs. Prose-Instructed Output
| | Tool_use + JSON Schema | Prose ("respond in JSON") |
|---|---|---|
| Syntax guarantee | Yes | No |
| Semantic guarantee | No | No |
| Parsing reliability | High | Low–medium |
| Best for | Any programmatic consumption | Quick, low-stakes, human-read output |

### System Prompt vs. User Prompt
| | System Prompt | User Prompt |
|---|---|---|
| Purpose | Role, persistent rules, tone | Task, data, turn-specific ask |
| Frequency | Set once per session | Repeats each turn |
| Analogy | "Who you are" | "What to do right now" |

### Required vs. Optional Schema Fields
| | Required | Optional (`["type","null"]`) |
|---|---|---|
| Use when | Data always present | Data sometimes missing |
| Risk if misused | Fabrication (if marked required but absent) | Downstream null-handling needed |

---

## 8. Real-World Scenarios

**1. Problem:** An invoice-extraction pipeline occasionally returns a `stated_total` that doesn't match the sum of line items.
**Approach:** Add a semantic validation step after parsing; don't assume schema-valid output is correct.
**Why:** Schemas can't check cross-field math — that requires explicit validation logic.

**2. Problem:** A required `discount_percent` field is often absent in source documents, and Claude keeps inventing a value.
**Approach:** Make the field optional (`["number", "null"]`) instead of required.
**Why:** Required fields with no source data push the model toward fabrication.

**3. Problem:** A support-ticket classifier needs both explainable reasoning and a clean machine-parseable category.
**Approach:** Use extended thinking (or a reasoning field) separate from the `tool_use` category field.
**Why:** Keeps reasoning out of the parsed answer, preventing contamination.

**4. Problem:** A prompt combining a long reference PDF and short instructions performs worse than expected.
**Approach:** Reorder so the long document comes first, instructions/question last; wrap sections in XML tags.
**Why:** Improves attention to the final task and reduces instruction/data confusion.

**5. Problem:** A single "do everything" prompt (extract, validate, summarize) is unreliable.
**Approach:** Break into a prompt chain: extract → validate → summarize.
**Why:** Smaller, focused prompts are more reliable than one overloaded prompt.

**6. Problem:** Output sometimes includes a conversational preamble before the JSON, breaking a strict parser.
**Approach:** Use `tool_choice` to force the tool call, or prefill the response start.
**Why:** Forces the model directly into structured output without commentary.

---

## 9. Certification Tips

⭐ **Frequently tested:** "Schema guarantees syntax, not semantics" scenarios; required-vs-optional field design; system vs. user prompt placement; XML-tag structuring rationale.

⭐ **Common distractors:** Answers implying that structured output/tool_use eliminates *all* errors — always false; semantic checks are always a separate layer.

⭐ **Trick questions:** Mixing up CLAUDE.md (Domain 2, project memory) with "system prompt" (Domain 3, request-level) — they are different mechanisms at different layers.

⭐ **Frequently confused topics:**
- Required fields (schema design) vs. required tools (`tool_choice`).
- Chain-of-thought/extended thinking vs. prompt chaining (multi-call decomposition) — different concepts, similar names.
- Few-shot examples vs. system prompt role definition.

---

## 10. Practice Questions

**Q1.** What does `tool_use` with a JSON schema guarantee?
A) Factual correctness B) Valid JSON syntax matching the schema C) Business-rule compliance D) No hallucination
**Answer: B.**

**Q2.** A schema marks `tax_id` as required, but 30% of source documents lack it. What is the likely result?
A) The pipeline errors cleanly B) Claude fabricates a value to satisfy the schema C) The field is silently dropped D) No effect
**Answer: B.**

**Q3.** How should genuinely optional fields be typed in a JSON Schema for Claude?
A) Always required B) `type: ["string","null"]` and excluded from `required` C) Omitted from the schema entirely D) String only
**Answer: B.**

**Q4.** Why keep reasoning separate from the final structured answer field?
A) It's faster B) It prevents the parser from picking up reasoning text as the answer C) Extended thinking is banned in production D) It reduces token cost only
**Answer: B.**

**Q5.** Where should persistent role/tone instructions generally go?
A) User prompt, repeated each turn B) System prompt C) A tool schema D) CLAUDE.md
**Answer: B.**

**Q6.** What is CLAUDE.md's relationship to the system prompt?
A) It IS the system prompt B) It's injected as context in a user message, not the system prompt C) It replaces the system prompt when present D) They are identical mechanisms
**Answer: B.**

**Q7.** Why include an edge-case example in a few-shot prompt?
A) Style only B) So the model has a template for handling messy/incomplete input, not just the happy path C) Required by the API D) Reduces latency
**Answer: B.**

**Q8.** What's a key benefit of XML tags in prompts?
A) Faster inference B) Clear separation of instructions, data, and examples, reducing confusion C) Required by Claude's API D) Reduces token count
**Answer: B.**

**Q9.** Why might you decompose one large prompt into a chain of smaller prompts?
A) It's always cheaper B) Improves reliability by giving each step a single, focused job C) Required for tool_use D) Reduces context window usage to zero
**Answer: B.**

**Q10.** What does prefilling the response (e.g., with `{`) achieve?
A) Guarantees factual accuracy B) Forces the response to start in a specific format, skipping preamble C) Disables tool_use D) Increases hallucination
**Answer: B.**

**Q11.** A structured output pipeline validates JSON syntax but not cross-field math. What's missing?
A) A bigger schema B) A semantic validation layer C) More few-shot examples D) A system prompt
**Answer: B.**

**Q12.** Best practice for recommended prompt ordering with a long reference document?
A) Question first, then document B) Document/context first, instructions and question last C) Order doesn't matter D) Instructions must always be first
**Answer: B.**

**Q13.** What does `tool_choice` forcing a specific tool primarily prevent?
A) Hallucinated field values B) Claude responding with prose instead of the structured tool call C) Schema validation errors D) Prompt injection
**Answer: B.**

**Q14.** Why is marking every field `required` "to be safe" a bad practice?
A) It slows down the API B) It increases fabrication risk when data is genuinely absent C) It's not allowed by JSON Schema D) It has no downside
**Answer: B.**

**Q15.** What is the main difference between prompt chaining and chain-of-thought?
A) They are identical B) Chaining splits work across multiple prompts/calls; CoT is reasoning within a single response C) CoT requires XML tags D) Chaining is only for images
**Answer: B.**

---

## 11. One-Page Revision Sheet

- **Golden rule:** Schema validity ≠ correctness. Always assume a second, semantic check is needed for high-stakes fields.
- **Required fields:** only if data is *always* present; otherwise use nullable optional fields.
- **Prompt order:** long context/data → instructions/examples → final task/question.
- **XML tags:** separate instructions from data/examples to avoid confusion.
- **System prompt:** role/persistent rules. **User prompt:** task/data, per-turn.
- **CLAUDE.md ≠ system prompt** — it's injected context (Domain 2 concept, don't confuse).
- **Reasoning vs. answer:** keep separate (thinking block vs. tool_use/answer field).
- **Few-shot examples:** include edge cases, not just happy path.
- **tool_choice:** force structured output when a prompt must never return free prose.
- **Prompt chaining:** break complex multi-role tasks into focused single-job steps.

---

## 12. Cheat Sheet

**Terminology**
- **Structured output** — machine-parseable response (usually via `tool_use` + JSON Schema).
- **`tool_choice`** — API parameter forcing use of a specific tool (guarantees structured call).
- **Prefill** — pre-supplied partial response text that forces the output's starting format.
- **Few-shot prompting** — providing example input/output pairs.
- **Prompt chaining** — splitting a task across sequential prompts/calls.
- **Semantic validation** — post-hoc check of business-rule correctness beyond schema validity.

**Decision rules**
- Need guaranteed valid JSON? → `tool_use` + `tool_choice`.
- Field sometimes missing in source data? → nullable, not required.
- Task has multiple distinct jobs? → chain prompts, don't overload one.
- Need explainability + clean parsing? → separate reasoning from final field.
- Confusing input with instructions? → wrap each in its own XML tag.

**High-yield facts**
- `tool_use` + schema = syntax guarantee only, never a semantic/factual guarantee.
- Required + no source data = common fabrication root cause.
- System prompt = role/rules; user prompt = task/data; CLAUDE.md = project context (different layer).
- Best prompt order: data first, task/question last.
- Always include at least one edge-case few-shot example for reliability.
