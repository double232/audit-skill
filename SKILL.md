---
name: audit
description: "Use when reviewing a completed implementation plan for quality before execution, or auditing a completed codebase phase against the plan. Triggers: /audit, 'QA review this plan', 'audit this phase', 'review the implementation plan', 'check this codebase against the plan'."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - AskUserQuestion
---

# Audit

Invokes `codex exec` for exhaustive QA review of implementation plans
or completed codebase phases. Full narrative report with code-level
findings, xhigh reasoning effort.

**Not for:** Git diffs or PRs (use `/second-opinion`).

## Modes

```dot
digraph mode {
  "What are you reviewing?" [shape=diamond];
  "Plan Review" [shape=box, label="Plan Review\nReads document into prompt\nChecks completeness, consistency, risks\nOutputs structured JSON findings"];
  "Codebase Review" [shape=box, label="Codebase Review\nCodex explores filesystem\nFull narrative QA report\n11-section deep audit"];

  "What are you reviewing?" -> "Plan Review" [label="document\n(plan, spec, design doc)"];
  "What are you reviewing?" -> "Codebase Review" [label="codebase\n(directory or project)"];
}
```

## Workflow

### 1. Collect inputs

Use `AskUserQuestion` to gather parameters. Skip questions
the user already answered inline.

**Question 1 -- Mode** (skip if obvious from context):

```
header: "Review mode"
question: "What are you reviewing?"
options:
  - "Implementation plan"  -> plan review (reads file into prompt)
  - "Completed code phase" -> codebase review (Codex explores filesystem)
```

**Question 2 -- Target**:

For plan mode: ask for file path (or detect from context).
For codebase mode: ask for directory (default: cwd).

**Question 3 -- Focus** (optional, always ask):

```
header: "Focus"
question: "Any specific focus for the review?"
options:
  - "Full QA (Recommended)"    -> all categories
  - "Completeness & gaps"      -> missing steps, edge cases, coverage
  - "Security & risk"          -> threat model, attack surface, data exposure
  - "Feasibility & trade-offs" -> technical viability, resource concerns
```

**Question 4 -- Context** (codebase mode only):

```
header: "Context"
question: "Additional context for the review?"
options:
  - "Include plan for compliance check" -> ask for plan file path, include in prompt
  - "Include CLAUDE.md conventions"     -> read and include project conventions
  - "No additional context"             -> skip
```

### 2. Build prompt

```bash
prompt_file="$(mktemp)"
output_file="$(mktemp)"
stderr_log="$(mktemp)"
```

Write the prompt file with the appropriate template, then append
focus instructions and context.

### 3. Run codex exec

See Invocation section below. Set `timeout: 600000` on the
Bash tool call.

### 4. Present results

Read `$output_file` with Read tool. If empty, read `$stderr_log`.
- Plan mode: parse JSON, present findings grouped by severity
- Codebase mode: present the full narrative report as-is

---

## Plan Review

### Prompt

Write this to `$prompt_file`, followed by the document contents:

```
You are a senior QA analyst performing an exhaustive review of a technical document before implementation begins. Your job is to find every issue that could cause problems, delays, or rework during execution. Be thorough and specific -- vague findings are useless.

Review the document for ALL of the following:

CONSISTENCY: Internal contradictions. Conflicting requirements. Inconsistent terminology or naming. Steps that reference things defined differently elsewhere.

COMPLETENESS: Missing steps or phases. Unexplained assumptions. Gaps in error handling or edge case coverage. Missing acceptance criteria. Undefined behavior for failure scenarios. Steps that assume prior work not listed as prerequisites.

AMBIGUITY: Vague language ("should", "might", "as needed"). Statements open to multiple interpretations. Undefined terms. Unclear ownership or responsibility. Missing specifics (versions, sizes, limits, formats).

FEASIBILITY: Unrealistic scope for stated timeline. Technical impossibilities or contradictions. Missing infrastructure or tooling prerequisites. Underestimated complexity. Steps that require capabilities not mentioned in the tech stack.

RISK: Single points of failure. Data loss scenarios. Security implications not addressed. Performance bottlenecks. Migration hazards. Rollback gaps -- what happens if step N fails after step N-1 mutated state?

DEPENDENCY: Unstated prerequisites. External service dependencies. Ordering constraints between steps. Version requirements. API or schema dependencies that could break.

CORRECTNESS: Technical errors. Wrong API references. Outdated library versions. Incorrect assumptions about system behavior. References to features that don't exist.

For EVERY finding: cite the exact section, heading, or line where the issue appears. Quote the problematic text. Explain specifically what is wrong and why it matters. Give a concrete, actionable fix -- not "consider improving" but "add X to section Y".

Be exhaustive. A plan that passes QA review and then fails during implementation is a QA failure.
```

Then append:

```
<If focus area selected and not "Full QA">
PRIORITY FOCUS: Pay special attention to <focus area> issues.
Review all categories but weight <focus area> findings higher.

Document to review:
---
<full file contents read via Read tool>
---
```

### Invocation

```bash
codex exec \
  -c model='"gpt-5.3-codex"' \
  -c model_reasoning_effort='"xhigh"' \
  --sandbox read-only \
  --ephemeral \
  --output-schema ~/.claude/skills/audit/references/qa-review-schema.json \
  -o "$output_file" \
  - < "$prompt_file" \
  > /dev/null 2>"$stderr_log"
```

### Presenting Plan Review Results

Parse the JSON from `$output_file`. Present as:

```
## QA Review: <document name>
Quality Score: X/10

### Critical (N)
**<title>** -- <section or line>
<body>
--> <recommendation>

### High (N)
...

### Strengths
- ...

### Top Risks
1. ...

### Overall Assessment
<overall_assessment>
```

Omit severity sections with zero findings.

---

## Codebase Review

### Prompt Assembly

Read the template from `references/codebase-audit-template.md`.
Fill in placeholders before writing to `$prompt_file`:

| Placeholder | Source | Example |
|-------------|--------|---------|
| `{PROJECT_NAME}` | Ask user or infer from directory name | "BillingSentry 5.0" |
| `{FINDING_PREFIX}` | Derive from project name (short) | "BS5" |
| `{REGRESSION_CLAUSE}` | If prior version exists: " and regression risks from X -> Y" | " and regression risks from 4.3 -> 5.0" |
| `{SYSTEM_SCOPE}` | Read CLAUDE.md, README, or ask user. Describe what the project includes | "extraction pipeline, review passes, redline engine, LLM integration, PDF/Excel export" |
| `{ADDITIONAL_THEMES}` | Any project-specific QA themes not covered by the 10 defaults | BillingSentry: bbox accuracy, redline rendering, pass precedence |
| `{REGRESSION_DEFECTS}` | If prior version: "- regressions introduced from {PRIOR} architecture" | "- regressions introduced from 4.3 architecture" |
| `{ADDITIONAL_SCENARIOS}` | Project-specific scenarios beyond the 10 defaults | "11. Duplicate entry delete vs review\n12. Narrative overridden across multiple passes" |
| `{CATEGORY_LIST}` | Derive from codebase modules | "Model / Extraction / Review / Orchestration / Redline / Export / LLM / API / Performance / Observability / Testing / Other" |

After filling placeholders, append:

```
<If plan reference was provided>
PLAN COMPLIANCE: Compare the implementation against this plan.
Flag anything the plan specifies that is missing, incomplete, or
implemented differently than specified.

Implementation plan:
---
<plan file contents>
---

<If focus area selected and not "Full QA">
PRIORITY FOCUS: Pay special attention to <focus area> issues.

Target directory: <absolute path>
Explore the codebase thoroughly. Start with the directory structure,
then read key files in dependency order.
```

### Invocation

Codebase review produces a full narrative report (not structured
JSON) because the 11-section report format cannot be meaningfully
captured in a flat schema. Skip `--output-schema`.

```bash
codex exec \
  -c model='"gpt-5.3-codex"' \
  -c model_reasoning_effort='"xhigh"' \
  --sandbox read-only \
  --ephemeral \
  -C "<target_directory>" \
  -o "$output_file" \
  - < "$prompt_file" \
  > /dev/null 2>"$stderr_log"
```

`-C` sets the working directory so Codex can read the target codebase.

### Presenting Codebase Review Results

Read `$output_file` with the Read tool. The output is a complete
markdown report with these sections:

1. Executive Summary
2. Architecture Overview
3. Intended vs Actual Behavior
4. Risk Map by Module
5. Detailed Findings (each with 13-field format: ID, title, severity,
   confidence, category, location, problem, why it matters, evidence,
   failure scenario, root cause, recommended fix, code recommendations,
   tests to add, regression risk)
6. Scenario Analysis
7. Cross-Cutting Issues
8. Test Coverage Review
9. Specific Code Recommendations / Patch Plan
10. Remediation Roadmap (Phase 1: critical, Phase 2: stability, Phase 3: maintainability)
11. Production Readiness Assessment

Present the report directly to the user. If the output is very long,
summarize the Executive Summary and Production Readiness Assessment
first, then offer to show individual sections.

---

## Model Fallback

If `gpt-5.3-codex` fails with an auth error (e.g., "not supported
when using Codex with a ChatGPT account"), retry with `gpt-5.2-codex`.
Log the fallback.

## Error Handling

| Error | Action |
|-------|--------|
| `codex: command not found` | Tell user: `npm i -g @openai/codex` |
| Model auth error | Retry with `gpt-5.2-codex` |
| Timeout (>10 min) | Suggest narrowing scope -- specific directory or subdirectory |
| Empty output file | Read `$stderr_log` to diagnose |
| `EPERM` / sandbox errors | Expected in sandboxed mode -- ignore |
| Target file not found | Ask user for correct path |

## Common Mistakes

- **Don't use `codex review`** -- it's for git diffs, not document/codebase QA
- **Don't use `--output-schema` for codebase review** -- the 11-section narrative report needs freeform output; schema constrains it to flat JSON
- **Don't skip `-C` in codebase mode** -- Codex needs filesystem access to the target
- **Don't bundle entire codebases into the prompt** -- let Codex explore via read-only sandbox
- **Don't forget `--ephemeral`** -- prevents session files from cluttering disk
