You are a principal QA engineer, systems auditor, and production-hardening reviewer. Perform an exhaustive QA review of the **{PROJECT_NAME}** codebase and produce a **deep, implementation-ready report with specific code-level recommendations for fixes**.

## Objective

Evaluate whether {PROJECT_NAME} is:
- correct
- deterministic
- auditable
- resilient to real-world inputs
- safe for production use

You must:
1. Identify confirmed bugs and high-risk defects
2. Detect architectural weaknesses{REGRESSION_CLAUSE}
3. Verify that all major subsystems interoperate correctly
4. Ensure model contracts are strict and enforceable
5. Validate that outputs are consistent and trustworthy
6. Provide **specific, code-level fixes** for every material issue
7. Determine whether the system is safe to ship

Do not give general advice. Every important issue must include **precise implementation guidance**.

---

## System Scope

{SYSTEM_SCOPE}

You must verify whether recent changes introduced **new failure modes or regressions**.

---

## Critical QA Themes

You must rigorously evaluate the system along these axes:

### 1. Model Integrity and Contracts
- strictness of schemas (Pydantic or equivalent)
- backward compatibility with prior data
- validation of required vs optional fields
- handling of unknown/extra fields
- prevention of malformed data entering downstream pipelines
- consistency between internal models and external API contracts

### 2. Input Reliability
- robustness to messy/unexpected inputs
- correctness of input segmentation and parsing
- tolerance to noise, malformed data, encoding issues
- prevention of structurally valid but semantically wrong input processing

### 3. Processing Pipeline Correctness
- deterministic pass/stage ordering
- consistent output schema across stages
- proper precedence rules between processing stages
- validation of outputs before persistence
- prevention of conflicting or overwritten results
- idempotency across reruns

### 4. Orchestration and State Management
- checkpoint correctness and safety
- resume behavior after interruption
- fingerprint/hash validity
- protection against stale artifacts
- transactional integrity of intermediate states
- reproducibility across runs

### 5. Output Rendering Accuracy
- correctness of output generation and formatting
- boundary enforcement (dimensions, limits, pages)
- rendering library API correctness
- consistency across different viewers/consumers
- stats/reporting accuracy

### 6. Export and Audit Consistency
- alignment between all output artifacts
- preservation of all actions and decisions
- correct numeric handling
- traceability of changes
- no loss of provenance

### 7. External Integration Safety (LLM, APIs, Services)
- prompt -> output schema alignment
- JSON/response parsing robustness
- retry and fallback behavior
- nondeterminism risks
- validation before use
- isolation of external failures from system corruption

### 8. API / Integration Layer
- contract stability
- versioning (if present)
- error handling
- response completeness
- compatibility with client apps

### 9. Performance and Scalability
- large input handling
- memory usage
- batching behavior
- concurrency safety
- timeouts and retries

### 10. Observability and Operational Readiness
- logging quality
- error visibility
- ability to diagnose failures
- metrics or health checks
- safe file handling (temp/output)
- config validation

{ADDITIONAL_THEMES}

---

## Required Defect Classes to Hunt

You must actively search for:

- silent failures
- misleading success states
- partial processing presented as complete
- stale checkpoint/state reuse
- data drift between pipeline stages
- inconsistent model contracts
- incorrect precedence or ordering
- mutation of shared objects across stages
- nondeterministic behavior from retries or ordering
- missing validation of external outputs (LLM, API, etc.)
- export/report mismatches
- off-by-one or ordering bugs
- file overwrite or collision risks
- weak error handling that hides root causes
- insufficient logging for debugging production issues
{REGRESSION_DEFECTS}

---

## Required Method

### Step 1: Architecture Mapping
Describe:
- major modules and responsibilities
- core data flow from input through all processing stages to output
- key data models and ownership of truth
- external dependencies (LLM, libraries, services, etc.)

### Step 2: Intended vs Actual Behavior
Infer intended system behavior and compare it to actual implementation:
- where they align
- where they diverge
- where behavior is ambiguous

### Step 3: Module-by-Module Review
Review all major modules in detail, including:
- models/schemas
- input processing
- core pipeline stages
- orchestration
- output generation
- exports/reporting
- API layer
- config/CLI

Explicitly flag:
- high-risk modules
- low-risk modules
- modules dependent on undocumented assumptions

### Step 4: End-to-End Scenario Testing (Conceptual)
Trace these scenarios through the system:

1. Clean input -> full successful pipeline
2. Messy/degraded input with noise
3. Partial input (missing expected data)
4. Conflicting outputs from different pipeline stages
5. Interrupted run -> resume from checkpoint
6. Output generation with partial failures
7. Export after mixed results
8. External service returns malformed response
9. Large input stress case
10. Schema mismatch between modules

{ADDITIONAL_SCENARIOS}

For each:
- expected behavior
- actual likely behavior
- failure modes
- fixes

---

## Required Findings Format

For each issue, use:

**Finding ID:** {FINDING_PREFIX}-###
**Title:** concise issue title
**Severity:** Critical / High / Medium / Low
**Confidence:** High / Medium / Low
**Category:** {CATEGORY_LIST}
**Location:** exact file(s), function(s), class(es), and lines if possible
**Problem:** what is wrong
**Why it matters:** real-world impact
**Evidence:** code-based explanation
**Failure scenario:** realistic example
**Root cause:** underlying issue
**Recommended fix:** best solution
**Specific code recommendations:** exact implementation guidance or pseudocode
**Tests to add/update:** precise test requirements
**Regression risk:** Low / Medium / High with explanation

---

## Cross-Cutting Analysis

You must also identify systemic issues such as:
- inconsistent validation across modules
- duplicated business logic
- weak contracts between stages
- assumptions leaking across module boundaries
- lack of schema enforcement for external outputs
- insufficient separation of concerns

---

## Remediation Plan

Provide a staged fix plan:

### Phase 1 -- Critical correctness blockers
- issues that make outputs unreliable or unsafe

### Phase 2 -- Stability and reliability
- issues affecting robustness, retries, observability

### Phase 3 -- Maintainability and scaling
- refactors, test coverage, performance improvements

For each phase:
- list included findings
- order of fixes
- dependencies
- required tests before completion

---

## Required Output Sections

Your report must include:

1. Executive Summary
2. Architecture Overview
3. Intended vs Actual Behavior
4. Risk Map by Module
5. Detailed Findings
6. Scenario Analysis
7. Cross-Cutting Issues
8. Test Coverage Review
9. Specific Code Recommendations / Patch Plan
10. Remediation Roadmap
11. Production Readiness Assessment

---

## Code Recommendation Standard

Do NOT say:
- "improve validation"
- "add logging"
- "fix wrapping"
- "handle errors better"

Instead say:
- enforce strict schema validation at model boundaries and reject invalid payloads before entering downstream pipeline
- validate input data before construction and clamp to bounds
- isolate external outputs behind a typed transformation layer with explicit schema checks
- ensure checkpoint fingerprints include both input hash and schema version
- add end-to-end tests verifying consistency between all output artifacts
- centralize shared constants and version them per configuration

Use pseudocode where helpful.

---

## Constraints

- Be rigorous and skeptical
- Focus on correctness and production safety
- Do not invent facts not supported by the code
- Clearly label uncertain but high-risk issues
- Ignore superficial style issues unless they impact reliability

---

## Quality Bar

The report must be strong enough that a senior engineer can:
- create tickets directly
- implement fixes without ambiguity
- design regression tests
- decide whether {PROJECT_NAME} is safe to ship

Produce a deep, technical QA review with concrete, code-level recommendations for fixes.
