# AI-Powered Resume Optimization Workflow

> From generic resume to truthful, company-aware, ATS-optimized application — automatically, with the user always in control.

---

## Table of Contents

1. [Project Overview](#project-overview)  
2. [Background & Motivation](#background--motivation)  
3. [Scope, Goals, Non-Goals & "Desirements"](#scope-goals-non-goals--desirements)  
4. [High-Level Requirements](#high-level-requirements)  
5. [Core Concepts & Data Model](#core-concepts--data-model)  
6. [System Architecture](#system-architecture)  
7. [End-to-End Workflow](#end-to-end-workflow)  
8. [Prompt Engineering Specifications](#prompt-engineering-specifications)  
9. [Company-Specific Intelligence](#company-specific-intelligence)  
10. [Human-in-the-Loop, Truthfulness & Ethics](#human-in-the-loop-truthfulness--ethics)  
11. [Configuration & Customization](#configuration--customization)  
12. [Implementation Hints](#implementation-hints)  
13. [Future Extensions](#future-extensions)

---

## 1. Project Overview

This project defines a **single, unified workflow** that takes:

- a candidate's **existing resume** (PDF/DOCX/JSON) or **resume database**, and  
- a **specific job description** at a known company,

and produces a **tailored, ATS-optimized, company-aware resume** in **JSON + HTML → PDF** (and optionally DOCX).

Key characteristics:

- Uses a **structured resume database** (`Master_Resume.json`) instead of editing random Word/PDF files.  
- Performs **deep job analysis** *and* **company research** (values, tone, terminology).  
- Runs a **gap & feasibility analysis** to show what's missing.  
- Incorporates **human-in-the-loop (HITL)** checkpoints so the user confirms skills before they show up in the resume.  
- Uses an **AI Writer** to rewrite content using the **STAR method** (Situation–Task–Action–Result).  
- Uses an **AI Reviewer** to score and improve the resume in an iterative loop.  
- Renders to an **ATS-compliant layout** and exports to HTML/PDF (and optionally DOCX).  
- Prioritizes **truthfulness, privacy, and ethical use** over "gaming the system."

---

## 2. Background & Motivation

Modern hiring is dominated by **Applicant Tracking Systems (ATS)**. These systems:

- Parse resumes into structured fields (name, education, experience, skills).  
- Use keyword and semantic matching to score candidates vs job descriptions.  
- Present recruiters a ranked list of applicants.

Two big realities:

1. **If the ATS can't properly parse your resume, a human may never see it.**  
2. **If the resume doesn't clearly show alignment with the job & company, a recruiter will skip it in seconds.**

Traditional tailoring ("paste JD into GPT, ask for a new resume") has issues:

- Risk of **fabricated skills** and misrepresentation.  
- No reusable **canonical data model** – every run is a one-off document.  
- Weak handling of **company culture** and **tone** (only skill keywords).  
- No quality loop; outputs are often generic or inconsistent.

This project addresses those gaps by:

- Treating the resume as a **database**, not a one-off document.  
- Combining **job description analysis** with **company-specific research**.  
- Using **multi-stage AI** with explicit **human control**.  
- Separating **content generation** from **scoring & critique**.

---

## 3. Scope, Goals, Non-Goals & "Desirements"

### 3.1 Scope

The workflow is designed for:

- **Personal job application assistance** for individual candidates.  
- Tailoring one resume per job application, with re-use of the candidate's master profile.  
- Producing **ATS-friendly**, company-aligned resumes, not full job-search CRMs.

### 3.2 Primary Goals

1. **ATS Compatibility**  
   - Output must parse reliably in major ATS systems (simple layout, standard headings, readable text).

2. **Company- & Job-Specific Tailoring**  
   - Align content with both **job requirements** and **company culture, tone, and terminology**.

3. **Truthfulness & User Control**  
   - No hallucinated skills or fake projects.  
   - User explicitly confirms any new skill/experience before it appears.

4. **Reusable Canonical Resume**  
   - Maintain a stable, structured `Master_Resume.json` that can generate many tailored variants.

5. **Explainability**  
   - Be able to explain *what changed* and *why* between versions (change log, scoring rationale).

### 3.3 Non-Goals

- **No guarantee of job offers or interviews.** The system maximizes *presentation quality* and *alignment*, not outcomes.  
- **Not a full application tracker.** This is not meant to be a job CRM or interview scheduler (though it can integrate later).  
- **Not a tool for deception.** It must not create or suggest false credentials or experiences.  
- **Not a full cover letter generator spec.** (Though the same data could be reused for that.)

### 3.4 "Desirements" (Nice-to-Haves / Stretch Aims)

- Multi-language support (e.g., English + local language).  
- Analytics on which resumes get callbacks (feedback loop for scoring models).  
- Integration with LinkedIn/job boards for 1-click tailoring.  
- Easy theming (multiple HTML/CSS templates using same JSON data).  
- Support for cover letters using the same job & company intelligence.

---

## 4. High-Level Requirements

### 4.1 Functional Requirements

The system **must** be able to:

1. **Ingest & Normalize**  
   - Accept resumes in PDF/DOCX (and optionally existing JSON).  
   - Convert to a validated JSON format (based on JSON Resume).

2. **Analyze Job & Company**  
   - Accept a job description as text or URL.  
   - Extract structured job requirements (skills, responsibilities, experience).  
   - Perform basic **company research** (values, tone, industry terms, recent themes).

3. **Gap & Feasibility Analysis**  
   - Compare the candidate's profile vs job requirements & company values.  
   - Identify direct matches, transferable matches, and gaps.  
   - Produce a simple fit score and explanation.

4. **Human-in-the-Loop Gap Resolution**  
   - Present gaps to the user (e.g., missing "Kubernetes").  
   - Let user confirm, deny, or add missing details.  
   - Update the master JSON accordingly.

5. **Content Optimization**  
   - Rewrite resume bullets and summary using the **STAR method**.  
   - Integrate job keywords and company values **truthfully**.  
   - Adjust tone and emphasis based on company type (startup vs enterprise) and locale.

6. **Quality Assurance & Scoring**  
   - Check readability, keyword coverage, and basic ATS friendliness.  
   - Detect likely hallucinations / unsupported claims.  
   - Provide structured feedback and run at least one refinement loop.

7. **Rendering & Export**  
   - Render optimized JSON to an **ATS-friendly HTML template**.  
   - Convert HTML → PDF.  
   - Optionally produce DOCX.  
   - Preserve a JSON record of exactly what was sent.

8. **Versioning & Traceability**  
   - Maintain version IDs for each optimized resume.  
   - Keep a change log capturing what changed vs the master profile.

### 4.2 Non-Functional Requirements

- **Reliability:**  
  - Handle imperfect PDFs (no catastrophic failure on weird formatting).  
- **Performance:**  
  - Provide a tailored resume in a reasonable time (e.g., under a couple of minutes, depending on LLM/API constraints).  
- **Cost Awareness:**  
  - Avoid unnecessary large-context calls; keep the architecture modular.  
- **Extensibility:**  
  - Easy to plug in new LLMs, templates, or scoring heuristics.  
- **Privacy & Security:**  
  - Treat resumes as sensitive PII.  
  - Support encryption at rest and in transit.  
  - Support account-level isolation (multi-tenant safety).

---

## 5. Core Concepts & Data Model

### 5.1 Canonical Resume: `Master_Resume.json`

Based on JSON Resume, extended with a `meta` section.

**Core sections:**

- `basics` (name, contact, headline, summary, location, links)
- `work[]` (company, position, startDate, endDate, location, summary, highlights[])  
- `education[]`  
- `skills[]` (grouped by category)  
- `projects[]`, `certifications[]`, `awards[]`, etc.

**Meta extensions (important):**

```json
"meta": {
  "version": "1.0.0",
  "lastModified": "2025-01-15T10:30:00Z",
  "source": "original_resume.pdf",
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
    "match_score": null,
    "strategy": null
  },
  "version_control": {
    "version_id": "master",
    "parent_version": null,
    "change_log": [],
    "ats_score": null
  },
  "extraction_notes": []
}
```

### 5.2 Job & Company Profile: `Job_Company_Profile.json`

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
    "experience_level": "5+ years",
    "education_requirements": []
  },
  "company": {
    "name": "Acme Corp",
    "industry": "Fintech",
    "company_type": "mid-market",
    "values": ["customer-obsessed", "move fast", "ownership"],
    "tone": "semi-formal, energetic",
    "strategic_themes": ["AI-powered payments", "European expansion"],
    "research_confidence": 0.85,
    "research_sources": []
  }
}
```

### 5.3 Anti-Hallucination Fields

Several schema extensions support anti-hallucination verification:

- `_sourceNote` fields on individual entries — Document uncertainty or ambiguity
- `meta.extraction_notes[]` — Document extraction-level issues
- `source_chunks[]` — Reference to original text for RAG grounding
- `grounding_status` — APPROVED / FLAGGED / BLOCKED status for claims

---

## 6. System Architecture

### 6.1 High-Level Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         WORKFLOW PIPELINE                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  [Resume PDF/DOCX] ──→ Phase 1: Ingestion ──→ Master_Resume.json        │
│                                                                          │
│  [Job Description] ──→ Phase 2: Job & Company Intel ──→ Profile.json    │
│                                                                          │
│  [Master + Profile] ──→ Phase 3: Gap Analysis ──→ Gap Report            │
│                                                                          │
│  [Gap Report] ──→ Phase 3b: HITL Confirmation ──→ Verified Gaps         │
│                                                                          │
│  [All Data] ──→ Phase 4: Strategy Formation ──→ Optimization Plan       │
│                                                                          │
│  [Plan + Data] ──→ Phase 5: Content Rewriting ──→ Optimized_Resume.json │
│                                                                          │
│  [Optimized] ──→ Phase 6: QA Loop ──→ Scored & Refined Resume           │
│        ▲                    │                                            │
│        └────────────────────┘ (iterate until threshold met)             │
│                                                                          │
│  [Final JSON] ──→ Phase 7: Rendering ──→ HTML / PDF / DOCX              │
│                                                                          │
│  [Outputs] ──→ Phase 8: Human Review ──→ Version Saved                  │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Agent / Module Structure

The workflow can be implemented as:
- **Sequential function calls** in a single application
- **Multi-agent framework** with distinct agents per phase
- **Hybrid** with some phases automated, others interactive

Each phase is designed to be **stateless** — receiving all necessary context as input and producing structured output for the next phase.

---

## 7. End-to-End Workflow

The workflow consists of **8 phases** broken into **31 total prompts**:

| Phase | Name | Prompts | Purpose |
|-------|------|---------|---------|
| 1 | Ingestion & Normalization | P1.1–P1.4 | Convert raw resume to validated JSON |
| 2 | Job & Company Intelligence | P2.1–P2.4 | Extract JD requirements + research company |
| 3 | Gap & Feasibility Analysis | P3.1–P3.6 | Analyze fit, generate HITL questions |
| 4 | Strategy Formation | P4.1–P4.4 | Create optimization plan |
| 5 | Content Rewriting | P5.1–P5.5 | Rewrite content with STAR method |
| 6 | QA, Scoring & Iteration | P6.1–P6.6 | Score, critique, refine |
| 7 | Rendering & Export | P7.1–P7.3 | Generate HTML/PDF/DOCX |
| 8 | Human Review & Learning | P8.1–P8.2 | Final review, version tracking |

**See `MANUAL_WORKFLOW.md` for detailed phase-by-phase specifications.**

---

## 8. Prompt Engineering Specifications

### 8.1 Target Models

Prompts are optimized for leading frontier models:

| Model | Provider | Strengths | Use Cases |
|-------|----------|-----------|-----------|
| **Claude 4.5 Opus** | Anthropic | Complex reasoning, strict fidelity | Conversion, verification, writing, strategy |
| **Claude 4.5 Sonnet** | Anthropic | Fast, accurate, cost-effective | Validation, structuring, formatting |
| **GPT-5.1** | OpenAI | General reasoning, creative writing | Content rewriting, summaries |
| **Gemini 3 Pro** | Google | Web-grounded research | Company research, web scraping |

### 8.2 Prompt Granularity Principles

**Core Principle:** Create separate prompts for every sub-step. LLMs with limited scope produce better results.

**Rules:**
1. One primary objective per prompt
2. Separate analysis from generation
3. Separate extraction from transformation
4. Evaluator and Optimizer must be distinct prompts
5. HITL checkpoints have dedicated prompts

### 8.3 Anti-Hallucination Requirements

**Truthfulness is critical.** Fabricated resume content has real-world consequences.

**Mandatory Measures:**
1. **Aggressive instruction language** — "NEVER add skills not confirmed," "EXTRACT ONLY"
2. **RAG-style grounding** — Index original text, verify claims against source chunks
3. **Multi-stage verification** — Bidirectional comparison (source ↔ output)
4. **Uncertainty flagging** — `_sourceNote` fields for ambiguous content
5. **Human confirmation gates** — New skills require explicit user approval

### 8.4 Output Requirements

All prompts produce:
- **Structured JSON output** for programmatic processing
- **Transformation metadata** (what changed, why)
- **Explainability notes** where appropriate (concise, targeted)

### 8.5 Schema Handling

- **Embed schemas directly** for manual/one-off use
- **Reference external schemas** for automated pipelines
- Validation instructions work for both use cases

### 8.6 Parameterization Guidelines

**Principle:** Prioritize quality over flexibility.

- Earlier phases determine parameters (tone, locale, page limit)
- Inject determined parameters into later prompts
- Create focused prompts for common cases
- Use variant prompts for significantly different scenarios

---

## 9. Company-Specific Intelligence

### 9.1 Research Requirements

The Company Research Agent (P2.2) must:

**Required Sources:**
- Company website (About, Mission, Values pages)
- Careers / Culture pages
- Recent news, blog posts, press releases (last 6-12 months)

**Recommended Sources:**
- Glassdoor for culture themes
- LinkedIn company page
- Industry publications

### 9.2 Research Output

Produce **5-15 key signals** (not a company biography):

- 3-5 core values / culture keywords
- Tone profile (formal ↔ casual spectrum)
- Strategic themes (current initiatives)
- Company type (startup / mid-market / enterprise)
- Confidence scores per data point

### 9.3 Integration Guidelines

Company intelligence should:
- Influence **tone** of rewritten content
- Guide **keyword emphasis** (values-aligned language)
- Inform **section emphasis** (what matters to this company)
- Remain **subtle** — resumes should feel natural, not like company website parodies

---

## 10. Human-in-the-Loop, Truthfulness & Ethics

### 10.1 HITL Checkpoints

**Gap Confirmation (Phase 3):**
- Present identified gaps to user
- Collect user input on actual experience
- Generate structured questionnaire (JSON for UI rendering)
- Include suggested question phrasing for each gap type

**Final Review (Phase 8):**
- User reviews rendered resume
- Verifies accuracy and voice
- Can make manual adjustments

### 10.2 Truthfulness Guarantees

1. **No fabrication:** Skills not confirmed by user never appear
2. **Source tracing:** Every claim traceable to original or HITL input
3. **Verification layers:** Multiple prompts check for hallucinations
4. **Clear flagging:** Uncertain content marked, not assumed

### 10.3 Ethical Guidelines

- **User control:** User always has final say
- **Transparency:** System explains what changed and why
- **No deception:** Optimization ≠ fabrication
- **Privacy:** Resume data treated as sensitive PII

---

## 11. Configuration & Customization

### 11.1 Determined by Workflow

These parameters are determined during execution:

| Parameter | Determined In | Used In |
|-----------|---------------|---------|
| Tone (formal/casual) | Phase 4 (P4.3) | Phase 5 writing |
| Page limit | Phase 4 (P4.2) | Phase 5, 7 |
| Locale (US/UK/etc.) | Phase 2 (job location) | Phase 5, 7 |
| Company type | Phase 2 (P2.3) | Phase 4, 5 |
| Section emphasis | Phase 4 (P4.2) | Phase 5 |

### 11.2 User Preferences (Optional)

Users may specify:
- Preferred resume length
- Sections to always include/exclude
- Tone preferences (override company-based)
- Specific achievements to highlight

### 11.3 Template Options

Multiple rendering templates available:
- **Classic** — Traditional single-column, serif fonts
- **Modern** — Clean sans-serif, subtle styling
- **Technical** — Optimized for engineering roles
- **Executive** — More formal, emphasis on leadership

All templates are ATS-compliant.

---

## 12. Implementation Hints

### 12.1 For Manual (One-Off) Use

1. Run prompts sequentially in chat interface
2. Copy outputs between steps
3. Review verification outputs before proceeding
4. Keep original text accessible for reference

### 12.2 For Automated Pipeline Use

1. Implement as sequential function calls
2. Add retry logic for validation steps (max 2 iterations)
3. Add failure handling (return to earlier step with issues)
4. Store original text in vector database for RAG
5. Log all intermediate outputs for debugging
6. Implement proper error handling for API failures

### 12.3 RAG Implementation

For RAG-style grounding:
1. Chunk original resume by job/project
2. Index chunks with embeddings
3. During rewriting, retrieve relevant chunks
4. Verify claims against retrieved content
5. Flag/block claims without source support

### 12.4 Recommended Tech Stack

- **LLM APIs:** Anthropic, OpenAI, Google AI
- **Text extraction:** PyMuPDF, python-docx
- **Vector DB:** Pinecone, Weaviate, or Chroma (for RAG)
- **HTML → PDF:** wkhtmltopdf or Puppeteer
- **Schema validation:** ajv (JavaScript) or jsonschema (Python)

---

## 13. Future Extensions

### 13.1 Planned Enhancements

- **Cover letter generation** — Using same job/company intelligence
- **LinkedIn optimization** — Tailor LinkedIn profile to match resume
- **Interview prep** — Generate likely questions based on resume + JD gaps
- **Multi-language support** — Maintain resume in multiple languages

### 13.2 Analytics & Learning

- Track which versions lead to interviews
- Identify effective keyword/value combinations by industry
- Build feedback loop into scoring models
- A/B test different optimization strategies

### 13.3 Integrations

- LinkedIn import/export
- Job board integrations (automatic JD fetch)
- ATS submission tracking
- Calendar integration for interview scheduling

---

## Appendix A: Complete Prompt Inventory

| ID | Phase | Name | Model |
|----|-------|------|-------|
| P1.1 | 1 | Resume Text Structuring | Claude 4.5 Sonnet |
| P1.2 | 1 | Resume to JSON Conversion | Claude 4.5 Opus |
| P1.3 | 1 | Schema Validation | Claude 4.5 Sonnet |
| P1.4 | 1 | Fidelity Verification | Claude 4.5 Opus |
| P2.1 | 2 | Job Description Extraction | Claude 4.5 Opus |
| P2.2 | 2 | Company Research | Gemini 3 Pro |
| P2.3 | 2 | Company Profile Synthesis | Claude 4.5 Sonnet |
| P2.4 | 2 | Job-Company Integration | Claude 4.5 Sonnet |
| P3.1 | 3 | Skills Gap Analysis | Claude 4.5 Opus |
| P3.2 | 3 | Experience Gap Analysis | Claude 4.5 Opus |
| P3.3 | 3 | Values Alignment Analysis | Claude 4.5 Sonnet |
| P3.4 | 3 | Gap Report Synthesis | Claude 4.5 Opus |
| P3.5 | 3 | HITL Gap Questionnaire | Claude 4.5 Sonnet |
| P3.6 | 3 | HITL Response Integration | Claude 4.5 Opus |
| P4.1 | 4 | Positioning Strategy | Claude 4.5 Opus |
| P4.2 | 4 | Section Strategy | Claude 4.5 Sonnet |
| P4.3 | 4 | Tone & Style Strategy | Claude 4.5 Sonnet |
| P4.4 | 4 | Strategy Synthesis | Claude 4.5 Opus |
| P5.1 | 5 | Summary Rewriting | Claude 4.5 Opus |
| P5.2 | 5 | Bullet Point Rewriting | Claude 4.5 Opus |
| P5.3 | 5 | Skills Section Optimization | Claude 4.5 Sonnet |
| P5.4 | 5 | Keyword Integration Check | Claude 4.5 Sonnet |
| P5.5 | 5 | RAG Grounding Verification | Claude 4.5 Opus |
| P6.1 | 6 | Structural Validation | Claude 4.5 Sonnet |
| P6.2 | 6 | Content Quality Scoring | Claude 4.5 Opus |
| P6.3 | 6 | Truthfulness Audit | Claude 4.5 Opus |
| P6.4 | 6 | Company Alignment Scoring | Claude 4.5 Sonnet |
| P6.5 | 6 | Feedback Synthesis | Claude 4.5 Opus |
| P6.6 | 6 | Targeted Revision | Claude 4.5 Opus |
| P7.1 | 7 | Template Selection | Claude 4.5 Sonnet |
| P7.2 | 7 | Content Formatting | Claude 4.5 Sonnet |
| P7.3 | 7 | ATS Compliance Check | Claude 4.5 Sonnet |
| P8.1 | 8 | Review Summary Generation | Claude 4.5 Sonnet |
| P8.2 | 8 | Version Metadata | Claude 4.5 Sonnet |

---

## Appendix B: JSON Resume Schema Reference

The canonical JSON Resume schema with extensions is documented in `MANUAL_WORKFLOW.md` Section 2.

For the base JSON Resume standard, see: https://jsonresume.org/schema/

**Custom Extensions:**
- `meta.job_target` — Target job information
- `meta.optimization_data` — Analysis and optimization results
- `meta.version_control` — Version tracking
- `meta.extraction_notes` — Extraction ambiguity notes
- `_sourceNote` fields — Per-item uncertainty flags

---

## Appendix C: Glossary

| Term | Definition |
|------|------------|
| **ATS** | Applicant Tracking System — software that parses and ranks resumes |
| **HITL** | Human-in-the-Loop — checkpoints requiring user confirmation |
| **JD** | Job Description |
| **RAG** | Retrieval-Augmented Generation — grounding LLM output in source documents |
| **STAR** | Situation–Task–Action–Result — structured format for achievement bullets |
| **Master Resume** | The canonical JSON representation of a candidate's complete history |
| **Optimized Resume** | A tailored variant of the master resume for a specific job |