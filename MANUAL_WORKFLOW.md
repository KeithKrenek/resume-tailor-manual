# AI-Powered Resume Optimization Workflow

Workflow that combines:

* solid ATS + resume best practices
* structured JSON-based automation
* company-specific research and personalization
* optional multi-agent / human-in-the-loop (HITL) steps

---

## 0. Overview

**Goal:** Starting from (a) a candidate's resume file(s) and (b) a specific job description at a known company, produce a **company-tailored, ATS-optimized resume** in **JSON + HTML → PDF** (or DOCX) that:

* Truthfully matches the candidate's experience
* Aligns with the **job requirements**
* Mirrors relevant **company culture, tone, & terminology**
* Is **ATS-friendly** and easy for humans to skim

We'll think of the workflow in **phases**, but you can also see it as a series of "agents" (or modules) passing a shared state object around.

---

## 0.1 Prompt Engineering Specifications

This section defines the requirements and guidelines for creating LLM prompts for each phase of the workflow. These specifications ensure consistency, quality, and optimal results across all workflow steps.

### 0.1.1 Target Models

Prompts should be optimized for the following frontier models:

| Model | Provider | Primary Strengths | Recommended Use Cases |
|-------|----------|-------------------|----------------------|
| **Claude 4.5 Opus** | Anthropic | Complex reasoning, strict fidelity, nuanced judgment | Conversion tasks, fidelity verification, content writing, strategy formation |
| **Claude 4.5 Sonnet** | Anthropic | Fast, accurate, cost-effective for structured tasks | Validation, structuring, mechanical transformations |
| **GPT-5.1** | OpenAI | Strong general reasoning, creative writing | Content rewriting, summary generation |
| **Gemini 3 Pro** | Google | Web-grounded research, multi-modal | Company research, web scraping, document analysis |

**Model Selection Principles:**
- Use **Opus-class models** for tasks requiring complex reasoning, strict source fidelity, or nuanced judgment
- Use **Sonnet-class models** for mechanical, pattern-matching, or validation tasks
- Use **Gemini** when web search/grounding is the primary capability needed
- Match model capabilities to task complexity—over-powered models for simple tasks waste resources; under-powered models produce poor results

### 0.1.2 Prompt Granularity Guidelines

**Core Principle:** Create separate prompts for every sub-step. Break down complex tasks into finer, more constrained operations.

**Rationale:** LLMs with more limited scope and focused tasking produce better, more appropriate, and more relevant results than LLMs asked to perform multiple complex operations simultaneously.

**Prompt Separation Rules:**
1. **One primary objective per prompt** — If a step has two distinct goals, create two prompts
2. **Separate analysis from generation** — Never combine evaluation/scoring with content creation
3. **Separate extraction from transformation** — First extract information faithfully, then transform it
4. **Evaluator-Optimizer loops require separate prompts** — The Reviewer Agent and Writer Agent must be distinct prompts with different system instructions
5. **Human-in-the-loop checkpoints are distinct steps** — HITL interactions should have dedicated prompts for generating the interaction content

**Example Breakdown:**
- ❌ "Analyze the job description and rewrite the resume to match"
- ✅ Prompt A: "Extract structured requirements from this job description"
- ✅ Prompt B: "Compare candidate profile against these requirements"  
- ✅ Prompt C: "Generate rewriting strategy based on this gap analysis"
- ✅ Prompt D: "Rewrite these specific bullets following this strategy"

### 0.1.3 Schema Handling

**Embedding vs. External Context:**
- **Embed schemas directly** in prompts when the schema is essential to the task and the prompt is used in isolation (manual/one-off use)
- **Reference external schemas** when running in automated pipelines where schemas are managed separately
- When referencing external schemas, explicitly specify: what context should be provided, how it should be structured, and what the model should do with it

**Schema Validation Instructions:**
- Phrase validation instructions to work for both manual one-off optimizations and automated frequent tailoring sessions
- Include both "strict" requirements (must conform) and "best effort" guidance (handle edge cases gracefully)
- Provide clear error handling instructions for invalid input

### 0.1.4 Anti-Hallucination Requirements

**Truthfulness is critical.** Resumes and job applications have real-world consequences. Fabricated information can result in job loss, legal liability, and reputational damage.

**Mandatory Anti-Hallucination Measures:**

1. **Aggressive instruction language** — Use explicit, emphatic language:
   - "NEVER add skills not confirmed by user"
   - "EXTRACT ONLY — include ONLY information explicitly stated"
   - "NO INFERENCE — do not deduce information not directly stated"

2. **RAG-style grounding** — Index chunks of the original resume by job/project. For each claim in the optimized resume, verify it can be traced to source material. If no relevant chunk is found, flag or remove the claim.

3. **Multi-stage verification** — Include dedicated verification steps that:
   - Compare output against source (bidirectional check)
   - Flag any information in output not present in source
   - Flag any information in source not present in output
   - Produce explicit fidelity scores

4. **Uncertainty flagging** — Provide `_sourceNote` or similar fields for the model to document:
   - Ambiguous interpretations
   - Inferred information (which should be minimal/none)
   - Low-confidence extractions

5. **Human confirmation gates** — Any new skill, experience, or claim added during gap resolution MUST be explicitly confirmed by the user before appearing in the final resume

### 0.1.5 Output Specifications

**Structured Outputs:**
- All prompts should produce structured output (JSON preferred) for programmatic processing
- Include both the primary output AND metadata about the transformation
- HITL steps should generate structured JSON that can be rendered in a UI

**Explainability Requirements:**
Where appropriate, prompts should generate:
- **Change logs** — What was modified from the previous version
- **Scoring rationales** — Why a particular score was assigned
- **Explanatory notes** — Why a particular decision was made

Keep explainability outputs **concise and targeted** — they should document what changed and why without excessive verbosity.

**Example Explainability Output:**
```json
{
  "changes": [
    {
      "location": "work[0].highlights[2]",
      "change_type": "rewrite",
      "original": "Worked on data pipeline",
      "new": "Designed and deployed real-time data pipeline processing 5M+ events/day",
      "reason": "Applied STAR method; added quantified result from user-confirmed metrics"
    }
  ]
}
```

### 0.1.6 Parameterization Guidelines

**Principle:** Prioritize prompt quality over flexibility. Do not weaken prompt efficacy to accommodate parameters.

**Acceptable Parameterization:**
- Parameters determined by earlier phases (tone, locale, page limit) can be injected into later prompts
- Configuration that doesn't affect core prompt logic (e.g., output format preferences)

**Avoid:**
- Generic prompts with many conditional branches
- Optional sections that dilute focus
- Parameters that fundamentally change the task

**Preferred Approach:**
- Create focused, high-quality prompts for the most common cases
- Create variant prompts for significantly different scenarios (e.g., startup vs. enterprise tone)
- Let earlier phases (Strategy Formation) determine which prompt variants to use

### 0.1.7 Company Research Specifications

**Capabilities Assumed:**
- Web search/browsing capability is available
- The agent can access public websites, including company pages

**Autonomy Guidelines:**
- The Company Research Agent should have sufficient autonomy to achieve its task
- It MUST research company-created sources (company website, careers page, about page, blog)
- It SHOULD cross-reference with reputable third-party sources (news, industry publications)
- It should prioritize **accuracy and recency** over comprehensiveness

**Required Research Targets:**
1. Company website → About/Mission/Values pages
2. Careers/Culture pages
3. Recent news, blog posts, or press releases (last 6-12 months)
4. Optional: Glassdoor, LinkedIn company page for culture themes

**Output Requirements:**
- 5-15 key signals (not a company biography)
- Core values/culture keywords (3-5)
- Tone profile (formal vs. casual spectrum)
- Strategic themes (current initiatives, growth areas)
- Company type classification (startup/mid-market/enterprise)

---

## Phase 1 – Inputs & Canonical Data Model

### Step 1. Collect Inputs

**Inputs:**

1. Candidate's "master" resume(s)

   * Ideally: the most complete version (even if long).
   * Formats: PDF, DOCX, maybe existing JSON.

2. Target role information

   * Full job description text OR URL.
   * Optional: job location, salary band, team name.

3. Optional candidate metadata

   * Role target (e.g., "Senior Data Scientist, MLOps").
   * Locations willing to work, work authorization, etc.

---

### Step 2. Normalize the Candidate Resume → `Master_Resume.json`

**Why:** Unstructured resumes (PDF/Word) are hard to manipulate programmatically; a **canonical JSON schema** makes everything else easier.

#### Prompt Breakdown for Step 2

This step requires **four separate prompts**:

| Prompt ID | Name | Model | Purpose |
|-----------|------|-------|---------|
| P1.1 | Resume Text Structuring | Claude 4.5 Sonnet | Identify section boundaries in raw text |
| P1.2 | Resume to JSON Conversion | Claude 4.5 Opus | Convert structured text to JSON Resume schema |
| P1.3 | Schema Validation & Self-Correction | Claude 4.5 Sonnet | Validate JSON and fix structural errors |
| P1.4 | Fidelity Verification | Claude 4.5 Opus | Verify lossless conversion, catch hallucinations |

**2.1 Extract text (Pre-processing, not LLM)**

* Use a PDF/DOCX text extractor (PyMuPDF, python-docx) to get raw text + basic structure hints.

**2.2 Structure the text (P1.1)**

* Feed raw text to **P1.1: Resume Text Structuring**
* Model identifies section boundaries and labels them
* Output: Structured text with section markers
* **Anti-hallucination:** Explicit "preserve verbatim" instructions

**2.3 Convert to JSON Resume (P1.2)**

* Feed structured text to **P1.2: Resume to JSON Conversion**
* Model maps content to JSON Resume schema
* **Anti-hallucination:** "EXTRACT ONLY" rules, `_sourceNote` fields for uncertainty

Use a schema similar to **JSON Resume**:

* `basics` (name, contact, headline, summary, location, links)
* `work[]` (company, position, startDate, endDate, location, summary, highlights[])
* `education[]`, `skills[]` (grouped by category), `projects[]`, `certifications[]`, etc.

**2.4 Extend schema with `meta`**

Add a `meta` object to carry optimization state (this is crucial for automation):

```json
"meta": {
  "job_target": {
    "job_id": null,
    "job_title": null,
    "company_name": null,
    "raw_job_description": null
  },
  "optimization_data": {
    "jd_keywords": [],
    "company_values": [],
    "tone_profile": null,
    "missing_keywords": [],
    "gap_analysis": null,
    "match_score": null
  },
  "version_control": {
    "version_id": "v0",
    "change_log": [],
    "ats_score": null
  }
}
```

**2.5 Validate (P1.3)**

* Run JSON through **P1.3: Schema Validation & Self-Correction**
* Fixes structural/format issues ONLY (not content)
* If errors persist, retry (max 2 iterations)

**2.6 Verify Fidelity (P1.4)**

* Run through **P1.4: Fidelity Verification**
* Bidirectional comparison: original → JSON AND JSON → original
* Produces fidelity scores and issue list
* **Critical anti-hallucination checkpoint**
* If FAILED, return to P1.2 with issues documented

Result: **`Master_Resume.json`** – the single source of truth for the candidate.

**RAG Preparation:** Store original text chunks indexed by job/project for retrieval in later phases.

---

## Phase 2 – Job & Company Intelligence

### Step 3. Ingest Job Description & Company Profile → `Job_Company_Profile.json`

#### Prompt Breakdown for Step 3

| Prompt ID | Name | Model | Purpose |
|-----------|------|-------|---------|
| P2.1 | Job Description Extraction | Claude 4.5 Opus | Extract structured requirements from JD |
| P2.2 | Company Research | Gemini 3 Pro | Web research for company intelligence |
| P2.3 | Company Profile Synthesis | Claude 4.5 Sonnet | Synthesize research into structured profile |
| P2.4 | Job-Company Integration | Claude 4.5 Sonnet | Combine JD and company data into unified profile |

**3.1 Fetch job description**

* If URL: scrape full job posting (including sidebars / culture blurbs).
* If pasted text: store as-is.

**3.2 Extract structured requirements (P2.1)**

* Feed JD to **P2.1: Job Description Extraction**
* Categorize into: hard skills/tools, soft skills/behaviors, domain knowledge, responsibilities
* Extract: must-have vs. nice-to-have, experience level, location requirements

**3.3 Company research (P2.2 — automated "Company Research Agent")**

* **Model:** Gemini 3 Pro (web-grounded)
* **Autonomy:** Agent has autonomy to determine search queries and sources
* **Required sources:** Company website (About, Mission, Values, Careers pages)
* **Recommended sources:** Recent news, blog posts, Glassdoor/LinkedIn for culture themes

Pull **lightweight but high-yield** info:

* 3–5 **core values / culture keywords** (e.g., "customer-obsessed, data-driven, fast-paced, collaborative")
* **Tone profile** (formal vs casual, corporate vs playful)
* Any big strategic themes (e.g., "expanding in APAC," "AI-first products")
* Company size / type: startup vs mid-market vs enterprise

**3.4 Synthesize company profile (P2.3)**

* Combine research findings into structured format
* Resolve conflicting signals
* Produce confidence scores for each data point

**3.5 Integrate job and company data (P2.4)**

Create a `Job_Company_Profile.json` with e.g.:

```json
{
  "job": {
    "title": "Senior Data Scientist",
    "location": "London, UK",
    "raw_description": "...",
    "requirements": [],
    "responsibilities": [],
    "must_have_skills": [],
    "nice_to_have_skills": [],
    "experience_level": "5+ years"
  },
  "company": {
    "name": "Acme Corp",
    "industry": "Fintech",
    "values": ["customer-obsessed", "move fast", "ownership"],
    "tone": "semi-formal, energetic",
    "strategic_themes": ["AI-powered payments", "European expansion"],
    "company_type": "mid-market",
    "research_confidence": 0.85
  }
}
```

---

## Phase 3 – Strategic Gap & Feasibility Analysis

### Step 4. Compare Candidate vs Job & Company

#### Prompt Breakdown for Step 4

| Prompt ID | Name | Model | Purpose |
|-----------|------|-------|---------|
| P3.1 | Skills Gap Analysis | Claude 4.5 Opus | Match candidate skills against JD requirements |
| P3.2 | Experience Gap Analysis | Claude 4.5 Opus | Analyze experience level and domain fit |
| P3.3 | Values Alignment Analysis | Claude 4.5 Sonnet | Map candidate evidence to company values |
| P3.4 | Gap Report Synthesis | Claude 4.5 Opus | Combine analyses into structured gap report |

Use a "Strategist Agent" (or module) that takes:

* `Master_Resume.json`
* `Job_Company_Profile.json`

and produces a structured **gap report**.

**4.1 Skill & experience matching (P3.1, P3.2)**

For each skill / requirement in the JD:

* **Direct match** – clearly present in work/skills/projects.
* **Transferable match** – close equivalent (e.g. AWS vs GCP).
* **Gap** – not present at all.

Also check:

* Years of experience vs JD requirement.
* Management / leadership experience if requested.
* Domain / industry experience relevance.

**4.2 Culture & values alignment (P3.3)**

Match company values against resume:

* Where does the candidate show **ownership, customer focus, innovation, collaboration, etc.**?
* Which values are **demonstrated but under-emphasized**?
* Which are **missing** and should NOT be faked, but maybe supported indirectly (e.g. show "integrity" via a compliance project)?

**4.3 Feasibility score (P3.4)**

Compute a simple **fit score**, e.g.:

* 0–100 or 0–1.
* Weighted mix of hard skills, experience, and value alignment.

If the score is very low, surface a message like:

> "This role is a significant stretch: missing X, Y, Z. You can still tailor your resume, but expectations should be calibrated."

Store this in `meta.optimization_data.match_score`.

**Output:** Structured gap report with:
- Categorized gaps (skills, experience, values)
- Match confidence for each item
- Overall feasibility assessment
- Recommended focus areas

---

### Step 5. Human-in-the-Loop Truth Check (HITL)

#### Prompt Breakdown for Step 5

| Prompt ID | Name | Model | Purpose |
|-----------|------|-------|---------|
| P3.5 | HITL Gap Questionnaire Generation | Claude 4.5 Sonnet | Generate structured questions for user |
| P3.6 | HITL Response Integration | Claude 4.5 Opus | Integrate user responses into Master Resume |

**Why:** Prevent hallucinated skills and let the user add missing but real experience.

**5.1 Generate questionnaire (P3.5)**

* Input: Gap report from P3.4
* Output: Structured JSON suitable for UI rendering

**Output Format:**
```json
{
  "gap_questionnaire": {
    "generated_at": "2025-01-15T10:30:00Z",
    "total_items": 5,
    "items": [
      {
        "id": "gap_001",
        "gap_type": "missing_skill",
        "skill_name": "Kubernetes",
        "importance": "must_have",
        "jd_context": "Required for container orchestration of ML pipelines",
        "question": "Do you have experience with Kubernetes? If yes, please describe where and how you used it.",
        "response_type": "text_with_confirmation",
        "suggested_prompts": [
          "Which company/project did you use this in?",
          "What specific tasks did you perform?",
          "What was the scale/complexity?"
        ]
      },
      {
        "id": "gap_002",
        "gap_type": "weak_evidence",
        "value_name": "customer_focus",
        "importance": "company_value",
        "current_evidence": "No explicit customer-facing achievements mentioned",
        "question": "Can you describe a time when you directly impacted customer outcomes or satisfaction?",
        "response_type": "text_with_confirmation",
        "suggested_prompts": [
          "What was the customer problem?",
          "What did you do?",
          "What was the measurable outcome?"
        ]
      }
    ]
  }
}
```

**Question Phrasing Guidelines:**
- Be specific about what information is needed
- Provide context (why this matters for the role)
- Include suggested follow-up prompts to elicit complete information
- Allow for "No, I don't have this experience" responses

**5.2 Integrate responses (P3.6)**

For each user response:

1. **Confirmed skill/experience:**
   * Add to relevant section of `Master_Resume.json`
   * Add to `meta.extraction_notes` with source "user_confirmed_HITL"
   * Flag for inclusion in optimized resume

2. **Denied skill/experience:**
   * Mark as confirmed gap
   * **MUST NOT** appear in final resume
   * Document in gap report as "user_confirmed_gap"

3. **Partial/unclear response:**
   * Generate follow-up question
   * Do not include until clearly confirmed

**Critical:** Any skills the user **does not** have remain true gaps and must **not** be invented later. This step is crucial to keep the resume honest while still maximizing alignment.

---

## Phase 4 – Company-Aware Optimization Strategy

Before rewriting text, decide **how** you'll position the candidate.

### Step 6. Build an Optimization Plan (Strategy Agent)

#### Prompt Breakdown for Step 6

| Prompt ID | Name | Model | Purpose |
|-----------|------|-------|---------|
| P4.1 | Positioning Strategy | Claude 4.5 Opus | Determine candidate angle and emphasis |
| P4.2 | Section Strategy | Claude 4.5 Sonnet | Plan section ordering and content selection |
| P4.3 | Tone & Style Strategy | Claude 4.5 Sonnet | Define tone, language, and formatting approach |
| P4.4 | Strategy Synthesis | Claude 4.5 Opus | Combine into actionable optimization plan |

From all previous data, derive:

1. **Target angle / positioning (P4.1)**

   * e.g., "Data Scientist with strong MLOps" vs "Product-oriented Data Scientist," depending on the JD emphasis.

2. **Section ordering & emphasis (P4.2)**

   * Move most relevant roles/projects higher.
   * Possibly introduce a **"Key Achievements"** or **"Selected Projects"** section near the top for highly relevant work.

3. **Company-specific style choices (P4.3)**

   * If **startup**: emphasize versatility, speed, ownership; slightly more relaxed tone.
   * If **enterprise**: emphasize scale, stability, compliance; more formal tone.
   * Reflect company values (e.g. "customer-obsessed," "data-driven") via project choices and wording.

4. **Locale & language specifics**

   * US vs UK spelling ("optimization" vs "optimisation"), date formats, currency, etc.
   * Any region-specific conventions (e.g., US: short one-page for mid-career; Germany: longer CV accepted).

5. **Output format choices**

   * For this role: choose a straightforward ATS-friendly template (single column, standard fonts).
   * Decide whether to suppress less relevant sections (e.g. "Interests") to stay within 1–2 pages.

Store plan snippets in `meta.optimization_data.gap_analysis` and/or a `meta.optimization_data.strategy` string.

**Output:** Structured optimization plan:
```json
{
  "optimization_plan": {
    "positioning": {
      "primary_angle": "MLOps-focused Data Scientist",
      "key_differentiators": ["production ML experience", "cross-functional leadership"],
      "narrative_thread": "From research to production impact"
    },
    "section_plan": {
      "order": ["summary", "key_achievements", "work", "skills", "education"],
      "sections_to_emphasize": ["work[0]", "work[1]", "projects[2]"],
      "sections_to_minimize": ["interests", "volunteer"],
      "new_sections": ["key_achievements"]
    },
    "style_plan": {
      "tone": "semi-formal, energetic",
      "company_type": "mid-market",
      "values_to_emphasize": ["ownership", "customer_focus", "data_driven"],
      "locale": "UK",
      "page_limit": 2
    },
    "keyword_plan": {
      "must_include": ["Kubernetes", "MLflow", "Python", "stakeholder management"],
      "should_include": ["TensorFlow", "AWS", "agile"],
      "contextual_placement": {
        "Kubernetes": "work[0].highlights - deployment context",
        "MLflow": "work[0].highlights - experiment tracking"
      }
    }
  }
}
```

---

## Phase 5 – Content Rewriting & Personalization

### Step 7. Rewrite Content with STAR + Company Context

#### Prompt Breakdown for Step 7

| Prompt ID | Name | Model | Purpose |
|-----------|------|-------|---------|
| P5.1 | Summary Rewriting | Claude 4.5 Opus | Rewrite professional summary |
| P5.2 | Bullet Point Rewriting | Claude 4.5 Opus | Rewrite experience bullets using STAR |
| P5.3 | Skills Section Optimization | Claude 4.5 Sonnet | Optimize skills presentation |
| P5.4 | Keyword Integration Check | Claude 4.5 Sonnet | Verify keyword placement |
| P5.5 | RAG Grounding Verification | Claude 4.5 Opus | Verify all claims against source material |

Use a "Writer Agent" that takes:

* `Master_Resume.json`
* `Job_Company_Profile.json`
* The optimization plan
* Verified gap notes from the user

and returns **`Optimized_Resume.json`**.

**7.1 Restructure sections (P5.3)**

* Reorder experiences & projects to put **most relevant** at the top.
* Ensure section headings use standard ATS-friendly labels (e.g. "Work Experience," "Education," "Skills").

**7.2 Rewrite bullets using STAR (P5.2)**

For each relevant experience:

* Transform vague bullets like:

  > "Worked on a data pipeline."

* Into STAR-style bullets:

  > "Designed and deployed a **real-time data pipeline** (Action) processing 5M+ events/day for a global payments platform (Situation), **reducing reporting latency from 24 hours to 10 minutes** (Result), enabling near real-time fraud monitoring (Task/Impact)."

Rules:

* Start with **strong action verbs**.
* Include **Situation/Task** briefly for context.
* Emphasize **Action** and **Result**, with numbers when possible.
* Aim for 1–2 lines per bullet for readability.

**7.3 Integrate JD keywords truthfully (P5.4)**

* Use the JD `must_have_skills` and `nice_to_have_skills` list.
* For each skill present in the user-verified data:

  * Ensure it appears **in a meaningful context**, ideally inside a STAR bullet rather than just a skills list.
* Do **not** add skills that the user did not confirm.

**7.4 Inject company values & tone (P5.1, P5.2)**

From `Job_Company_Profile.company`:

* If values include "customer-obsessed", "ownership", "collaboration":

  * Emphasize **customer outcomes** ("increased NPS…", "reduced churn…").
  * Highlight **ownership** ("led end-to-end…", "took full responsibility for…").
  * Show **teamwork** ("partnered with cross-functional teams…").

* Mirror tone:

  * **Formal corp:**

    > "Led cross-functional initiatives to…"
  * **Energetic startup:**

    > "Jumped in as a founding data scientist to…"

Keep this subtle. The resume should feel natural, not like a parody of the company website.

**7.5 Fit for company type & size**

* **Startups:**

  * Show breadth ("wore many hats"), high impact in small teams.
  * Consider keeping a short **"Side Projects"** section if relevant.

* **Enterprises:**

  * Show ability to deliver within larger, structured environments.
  * Emphasize cross-team coordination, process, and compliance where applicable.

**7.6 Locale and formatting prep**

* Adjust spelling / currency / units to match job location.
* Ensure date formats and address conventions are appropriate.

**7.7 RAG-based grounding (P5.5)**

To prevent hallucinations:

* Index chunks of the original resume (per job/project).
* For each new bullet the Writer wants to output, retrieve related chunks from the original.
* **Verification rules:**
  - If claim can be traced to source chunk → APPROVED
  - If claim is reasonable enhancement of source (same facts, better wording) → APPROVED
  - If claim adds new facts not in source → FLAGGED for review
  - If no relevant chunk found → BLOCKED
* This keeps all content anchored in real history.

**Explainability Output:**
Each rewritten bullet should include:
```json
{
  "original": "Worked on data pipeline",
  "rewritten": "Designed and deployed real-time data pipeline processing 5M+ events/day...",
  "changes": ["Added STAR structure", "Included metric from user confirmation", "Added company context"],
  "source_chunks": ["work[1].highlights[0]", "hitl_response_003"],
  "grounding_status": "APPROVED"
}
```

Result: **`Optimized_Resume.json`** with updated `work[].highlights`, `summary`, maybe `skills[]`, all aligned with the job *and* the company.

---

## Phase 6 – Multi-Pass QA, Scoring & Iteration

### Step 8. Automated QA & Evaluator–Optimizer Loop

#### Prompt Breakdown for Step 8

**Reviewer Agent (Evaluator):**

| Prompt ID | Name | Model | Purpose |
|-----------|------|-------|---------|
| P6.1 | Structural Validation | Claude 4.5 Sonnet | Check schema, ATS compatibility |
| P6.2 | Content Quality Scoring | Claude 4.5 Opus | Score bullets, readability, keyword coverage |
| P6.3 | Truthfulness Audit | Claude 4.5 Opus | Detect hallucinations, verify claims |
| P6.4 | Company Alignment Scoring | Claude 4.5 Sonnet | Score value/tone alignment |
| P6.5 | Feedback Synthesis | Claude 4.5 Opus | Combine scores into actionable feedback |

**Writer Agent (Optimizer):**

| Prompt ID | Name | Model | Purpose |
|-----------|------|-------|---------|
| P6.6 | Targeted Revision | Claude 4.5 Opus | Revise specific sections based on feedback |

A "Reviewer Agent" evaluates `Optimized_Resume.json` on several axes:

**8.1 Structural & schema checks (P6.1)**

* JSON still valid against schema.
* Required fields present (name, contact, at least one work entry).
* Timeline consistency (no impossible date overlaps unless explicitly correct).

**8.2 ATS-friendliness (P6.1)**

* Section headings standard.
* No two-column layouts or weird table structures in the eventual layout plan.
* No odd symbols or fancy bullet characters that might break parsers.

(This is partly checked later at the formatting stage, but simple content-level checks can run here.)

**8.3 Content scoring (P6.2)**

Metrics (all approximate but useful):

* **JD keyword coverage:** % of must-have skills present in context.
* **Company value alignment:** Are values reflected via concrete examples?
* **Readability:** e.g., Flesch-Kincaid grade 8–10.
* **Bullet quality:** Each bullet:

  * Uses an action verb
  * Contains clear result where possible
  * Is not too long (>3 lines)

**8.4 Truthfulness audit (P6.3)**

* **No facts not traceable to user input / original resume.**
* Cross-reference each claim against:
  - Original `Master_Resume.json`
  - HITL confirmed additions
  - Source text chunks (RAG)
* Flag any claim that cannot be verified
* Severity levels: CRITICAL (fabricated), HIGH (exaggerated), MEDIUM (unverified), LOW (minor embellishment)

**8.5 Feedback generation (P6.5)**

If scores meet threshold (e.g., 85+/100), proceed.
Otherwise, produce structured feedback, e.g.:

```json
{
  "overall_score": 78,
  "pass_threshold": 85,
  "status": "NEEDS_REVISION",
  "scores": {
    "keyword_coverage": 82,
    "value_alignment": 71,
    "readability": 88,
    "bullet_quality": 79,
    "truthfulness": 95
  },
  "issues": [
    {
      "location": "work[1].highlights[2]",
      "type": "missing_metric",
      "severity": "MEDIUM",
      "message": "Add a concrete result (numbers if possible).",
      "suggestion": "Consider adding user conversion rate or engagement metrics"
    },
    {
      "location": "summary",
      "type": "weak_company_alignment",
      "severity": "HIGH",
      "message": "Mention customer-focused outcomes to reflect company value 'customer-obsessed'.",
      "suggestion": "Add reference to customer impact from work[0] achievements"
    }
  ],
  "iteration": 1,
  "max_iterations": 3
}
```

**8.6 Iteration loop (P6.6)**

* Feed this feedback back to the Writer Agent (P6.6: Targeted Revision).
* Let it revise targeted sections only.
* Re-run Reviewer (P6.1-P6.5).
* Stop after N iterations (e.g. 2–3) or once threshold is reached.

This **Evaluator–Optimizer pattern** consistently beats "one-shot" single-prompt generations for complex tasks like tailored resumes.

**Iteration Control:**
```
┌──────────────────────────────────────────────────┐
│  Optimized_Resume.json                           │
└──────────────────┬───────────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────────┐
│  P6.1-P6.5: Reviewer Agent                       │
│  - Structural, Content, Truthfulness, Alignment  │
└──────────────────┬───────────────────────────────┘
                   │
                   ▼
              ┌────────────┐
              │Score >= 85?│
              └─────┬──────┘
                    │
         ┌──────────┴──────────┐
         │ YES                 │ NO
         ▼                     ▼
    ┌─────────┐    ┌───────────────────────┐
    │PROCEED  │    │ Iteration < 3?        │
    │to P7    │    └───────────┬───────────┘
    └─────────┘                │
                    ┌──────────┴──────────┐
                    │ YES                 │ NO
                    ▼                     ▼
         ┌──────────────────┐    ┌─────────────────┐
         │ P6.6: Targeted   │    │ PROCEED with    │
         │ Revision         │    │ warnings        │
         └────────┬─────────┘    └─────────────────┘
                  │
                  └──────► Back to P6.1
```

---

## Phase 7 – Rendering & ATS-Friendly Output

### Step 9. Render JSON → HTML / DOCX → PDF

#### Prompt Breakdown for Step 9

| Prompt ID | Name | Model | Purpose |
|-----------|------|-------|---------|
| P7.1 | Template Selection | Claude 4.5 Sonnet | Choose appropriate template based on strategy |
| P7.2 | Content Formatting | Claude 4.5 Sonnet | Format content for chosen template |
| P7.3 | ATS Compliance Check | Claude 4.5 Sonnet | Final ATS compatibility verification |

**9.1 Choose rendering format (P7.1)**

Recommended:

* **Canonical data:** `Optimized_Resume.json`
* **Primary visual output:** HTML
* **Deliverables:**

  * `Optimized_Resume.html`
  * `Optimized_Resume.pdf` (from HTML)
  * Optionally `Optimized_Resume.docx`

**Why HTML → PDF?**

* Easy to style with CSS.
* Simple to convert to PDF using headless Chrome / wkhtmltopdf.
* Text remains selectable and ATS-parsable if layout is simple.

**9.2 HTML template design (ATS-optimized) (P7.2)**

Use a single-column HTML template with:

* Standard fonts (e.g., Arial / Calibri).
* Clear headings: "Summary", "Skills", "Work Experience", "Education".
* Simple bullet lists (`<ul><li>…</li></ul>`).
* Minimal styling: no graphics, text boxes, or complex tables.
* Reasonable page width / margins so PDF prints nicely.

Bind JSON to template: for each `work` entry, loop through `highlights` and render bullets.

**9.3 Convert to PDF**

* Use wkhtmltopdf or a headless browser (Puppeteer/Playwright) to convert HTML → PDF.
* Verify visually that the PDF:

  * Has no broken text lines or overlapping elements.
  * Still allows copy-pasting of text (a quick check for ATS readability).

**9.4 Optional DOCX**

If you want max ATS compatibility for some legacy systems, also:

* Use a DOCX template (e.g., with docxtpl-style placeholders) bound to the same JSON.
* Export as `.docx` and let users convert to PDF themselves if prefer.

**9.5 Final ATS compliance check (P7.3)**

Before delivery, verify:
* All text is selectable (not images)
* Standard section headings are used
* No tables or columns that might confuse parsers
* Contact information is in standard format
* File size is reasonable (< 2MB for PDF)

---

## Phase 8 – Final Human Review & Learning Loop

### Step 10. Human polish & system learning

#### Prompt Breakdown for Step 10

| Prompt ID | Name | Model | Purpose |
|-----------|------|-------|---------|
| P8.1 | Review Summary Generation | Claude 4.5 Sonnet | Generate human-readable change summary |
| P8.2 | Version Metadata | Claude 4.5 Sonnet | Generate version control metadata |

**10.1 Candidate review**

Have the user:

* Read the final resume in human-friendly form (PDF or HTML).
* Check:

  * Accuracy (no overstated claims).
  * Voice (does it "sound like them"?).
  * Comfort level with quantified metrics and wording.

They can tweak wording manually if needed; minor phrasing changes won't hurt ATS.

**Review Summary (P8.1):**
Generate a concise summary for the user:
```json
{
  "review_summary": {
    "key_changes": [
      "Reframed experience around MLOps expertise to match JD emphasis",
      "Added quantified metrics to 4 bullet points",
      "Incorporated 'customer-obsessed' language reflecting company values"
    ],
    "keywords_added": ["Kubernetes", "MLflow", "stakeholder management"],
    "sections_modified": ["summary", "work[0]", "work[1]", "skills"],
    "tone_adjustments": "Shifted from formal to semi-formal to match startup culture",
    "things_to_verify": [
      "Metric '5M events/day' in work[0].highlights[2] - confirm accuracy",
      "Customer NPS improvement claim - verify percentage"
    ]
  }
}
```

**10.2 Save versions & metadata (P8.2)**

In `meta.version_control`:

* Increment `version_id` (e.g., `v1-job123-acmecorp`).
* Append a `change_log` summary (what changed vs master).
* Record `job_id`, `company_name`, date, and any notes (e.g., "Got interview," later).

**10.3 Close the loop**

Over time, you can:

* Track which resume versions lead to interviews / offers.
* Use that as feedback to adjust your scoring thresholds or strategies (e.g., maybe emphasizing certain value keywords correlates with better outcomes for that industry).

---

## Complete Prompt Inventory

### Phase 1 – Ingestion & Normalization
| ID | Name | Model | Purpose |
|----|------|-------|---------|
| P1.1 | Resume Text Structuring | Claude 4.5 Sonnet | Identify section boundaries |
| P1.2 | Resume to JSON Conversion | Claude 4.5 Opus | Convert to JSON Resume schema |
| P1.3 | Schema Validation & Self-Correction | Claude 4.5 Sonnet | Validate and fix structural errors |
| P1.4 | Fidelity Verification | Claude 4.5 Opus | Anti-hallucination checkpoint |

### Phase 2 – Job & Company Intelligence
| ID | Name | Model | Purpose |
|----|------|-------|---------|
| P2.1 | Job Description Extraction | Claude 4.5 Opus | Extract structured requirements |
| P2.2 | Company Research | Gemini 3 Pro | Web research for company intel |
| P2.3 | Company Profile Synthesis | Claude 4.5 Sonnet | Synthesize into structured profile |
| P2.4 | Job-Company Integration | Claude 4.5 Sonnet | Combine into unified profile |

### Phase 3 – Gap & Feasibility Analysis
| ID | Name | Model | Purpose |
|----|------|-------|---------|
| P3.1 | Skills Gap Analysis | Claude 4.5 Opus | Match skills against requirements |
| P3.2 | Experience Gap Analysis | Claude 4.5 Opus | Analyze experience fit |
| P3.3 | Values Alignment Analysis | Claude 4.5 Sonnet | Map evidence to company values |
| P3.4 | Gap Report Synthesis | Claude 4.5 Opus | Combine into gap report |
| P3.5 | HITL Gap Questionnaire | Claude 4.5 Sonnet | Generate user questions |
| P3.6 | HITL Response Integration | Claude 4.5 Opus | Integrate user responses |

### Phase 4 – Strategy Formation
| ID | Name | Model | Purpose |
|----|------|-------|---------|
| P4.1 | Positioning Strategy | Claude 4.5 Opus | Determine angle and emphasis |
| P4.2 | Section Strategy | Claude 4.5 Sonnet | Plan ordering and selection |
| P4.3 | Tone & Style Strategy | Claude 4.5 Sonnet | Define tone and formatting |
| P4.4 | Strategy Synthesis | Claude 4.5 Opus | Combine into optimization plan |

### Phase 5 – Content Rewriting
| ID | Name | Model | Purpose |
|----|------|-------|---------|
| P5.1 | Summary Rewriting | Claude 4.5 Opus | Rewrite professional summary |
| P5.2 | Bullet Point Rewriting | Claude 4.5 Opus | Rewrite with STAR method |
| P5.3 | Skills Section Optimization | Claude 4.5 Sonnet | Optimize skills presentation |
| P5.4 | Keyword Integration Check | Claude 4.5 Sonnet | Verify keyword placement |
| P5.5 | RAG Grounding Verification | Claude 4.5 Opus | Verify claims against source |

### Phase 6 – QA & Iteration
| ID | Name | Model | Purpose |
|----|------|-------|---------|
| P6.1 | Structural Validation | Claude 4.5 Sonnet | Check schema, ATS compatibility |
| P6.2 | Content Quality Scoring | Claude 4.5 Opus | Score quality metrics |
| P6.3 | Truthfulness Audit | Claude 4.5 Opus | Detect hallucinations |
| P6.4 | Company Alignment Scoring | Claude 4.5 Sonnet | Score value alignment |
| P6.5 | Feedback Synthesis | Claude 4.5 Opus | Combine into actionable feedback |
| P6.6 | Targeted Revision | Claude 4.5 Opus | Revise based on feedback |

### Phase 7 – Rendering
| ID | Name | Model | Purpose |
|----|------|-------|---------|
| P7.1 | Template Selection | Claude 4.5 Sonnet | Choose appropriate template |
| P7.2 | Content Formatting | Claude 4.5 Sonnet | Format for template |
| P7.3 | ATS Compliance Check | Claude 4.5 Sonnet | Final ATS verification |

### Phase 8 – Human Review
| ID | Name | Model | Purpose |
|----|------|-------|---------|
| P8.1 | Review Summary Generation | Claude 4.5 Sonnet | Generate change summary |
| P8.2 | Version Metadata | Claude 4.5 Sonnet | Generate version metadata |

**Total: 31 prompts across 8 phases**

---

## Recommended Default Setup

* **Data model:** JSON Resume + `meta` extensions.

* **Front-end:** simple app to upload resume + paste JD / URL, and to show HITL gap review & final preview.

* **Agents / modules (can be sequential functions or a multi-agent framework):**

  1. Ingestion & JSON mapping (P1.1-P1.4)
  2. Job & company research (P2.1-P2.4)
  3. Strategist / gap & fit analysis (P3.1-P3.4)
  4. HITL gap confirmation (P3.5-P3.6)
  5. Strategy formation (P4.1-P4.4)
  6. Writer / STAR + keyword + company values + locale (P5.1-P5.5)
  7. Reviewer / scoring + hallucination checks (P6.1-P6.5)
  8. Optimizer / targeted revision (P6.6)
  9. Renderer / JSON → HTML → PDF/DOCX (P7.1-P7.3)
  10. Human review & versioning (P8.1-P8.2)

* **Outputs per application:**

  * `Optimized_Resume.json`
  * `Optimized_Resume.html`
  * `Optimized_Resume.pdf`
  * Optional `Optimized_Resume.docx`
  * `change_summary.json` for the user
  * `version_metadata.json` for tracking

This unified workflow gives you a **truthful, ATS-optimized, company-aware, location-appropriate** resume for each application, with a clear path for both automation and human control.