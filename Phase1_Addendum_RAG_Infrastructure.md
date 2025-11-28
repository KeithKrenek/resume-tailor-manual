# Phase 1 Addendum: RAG Infrastructure — Source Chunk Indexing

> **Workflow Stage:** Create indexed, retrievable source chunks from the original resume to enable RAG-based grounding throughout the workflow

---

## Overview

This addendum adds a critical RAG (Retrieval-Augmented Generation) infrastructure component to Phase 1. The Source Chunk Indexing prompt (P1.5) runs after P1.4 (Fidelity Verification) and creates an indexed database of source chunks that will be used throughout Phases 5 and 6 to verify claims and prevent hallucinations.

### Why RAG Infrastructure?

The resume optimization workflow must maintain strict truthfulness. Every claim in the optimized resume must be traceable to either:
1. The original resume content
2. User-confirmed additions via HITL

The RAG infrastructure enables this by:
- Creating atomic, retrievable chunks of source content
- Indexing chunks with semantic tags for efficient retrieval
- Providing a verification layer that later prompts can query
- Maintaining an audit trail from output claims to source material

---

## Updated Phase 1 Pipeline

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    PHASE 1 PIPELINE (UPDATED)                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  [PDF/DOCX] ──→ [Text Extraction Tool] ──→ Raw Text                     │
│       │                                                                  │
│       ▼                                                                  │
│  ┌─────────────────────────────────────────┐                            │
│  │  P1.1: Resume Text Structuring          │                            │
│  │  Model: Claude Sonnet 4                 │                            │
│  └─────────────────────────────────────────┘                            │
│       │                                                                  │
│       ▼                                                                  │
│  ┌─────────────────────────────────────────┐                            │
│  │  P1.2: Resume to JSON Conversion        │                            │
│  │  Model: Claude Opus 4                   │                            │
│  └─────────────────────────────────────────┘                            │
│       │                                                                  │
│       ▼                                                                  │
│  ┌─────────────────────────────────────────┐                            │
│  │  P1.3: Schema Validation                │ ◄──┐ (retry if errors)     │
│  │  Model: Claude Sonnet 4                 │ ───┘                       │
│  └─────────────────────────────────────────┘                            │
│       │                                                                  │
│       ▼                                                                  │
│  ┌─────────────────────────────────────────┐                            │
│  │  P1.4: Fidelity Verification            │ ◄──┐ (if FAILED,           │
│  │  Model: Claude Opus 4                   │ ───┘  return to P1.2)      │
│  └─────────────────────────────────────────┘                            │
│       │                                                                  │
│       ▼                                                                  │
│  ┌─────────────────────────────────────────┐                            │
│  │  P1.5: Source Chunk Indexing    [NEW]   │                            │
│  │  Model: Claude Sonnet 4                 │                            │
│  │  Input: Structured text + JSON          │                            │
│  │  Output: Source_Chunks.json             │                            │
│  └─────────────────────────────────────────┘                            │
│       │                                                                  │
│       ▼                                                                  │
│  [Master_Resume.json] + [Source_Chunks.json] ──→ Ready for Phase 2      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Prompt P1.5: Source Chunk Indexing

### Metadata
- **ID:** `P1.5`
- **Name:** Source Chunk Indexing
- **Recommended Model:** Claude Sonnet 4
- **Temperature:** 0.0
- **Purpose:** Create indexed, semantically-tagged chunks from the original resume for RAG-based verification in later phases

### Model Selection Rationale

Claude Sonnet 4 is appropriate for this task because:
- Chunking and indexing is a structured, pattern-matching task
- Semantic tagging requires good comprehension but not complex reasoning
- Speed and cost-effectiveness matter since this runs on every resume
- The task has clear, mechanical rules that don't require Opus-level nuance

### Input Requirements

This prompt requires two inputs from earlier Phase 1 steps:

| Input | Source | Description |
|-------|--------|-------------|
| `{{structured_text_from_P1_1}}` | P1.1 output | The section-labeled text with [SECTION] and [ENTRY] markers |
| `{{master_resume_json}}` | P1.4 output | The verified Master_Resume.json for cross-referencing |

### System Prompt

```
You are a document indexing specialist. Your task is to create a structured index of source chunks from a resume that will be used for retrieval-augmented generation (RAG) to verify claims in later processing stages.

CHUNKING OBJECTIVES:
━━━━━━━━━━━━━━━━━━━━
1. Create atomic, self-contained chunks that can be retrieved independently
2. Preserve complete context within each chunk (no dangling references)
3. Tag each chunk with semantic metadata for efficient retrieval
4. Maintain bidirectional links between chunks and JSON paths
5. Preserve EXACT original text—no modifications, corrections, or enhancements

CHUNKING RULES:

**Granularity:**
- Each work experience entry = 1 chunk (including all its bullets)
- Each education entry = 1 chunk
- Each project = 1 chunk
- Each certification/award = 1 chunk
- Professional summary = 1 chunk
- Skills section = 1 chunk (may be split if very long, >500 words)
- Contact information = 1 chunk

**Chunk Boundaries:**
- Chunks must be complete and self-contained
- Include the parent context (company name, dates) with each bullet
- Do not split mid-sentence or mid-bullet
- Preserve all original formatting indicators (bullets, numbering)

**Semantic Tagging:**
For each chunk, extract:
- skills_mentioned: Technical and soft skills referenced
- tools_mentioned: Specific tools, technologies, platforms
- metrics_present: Any quantified achievements (numbers, percentages)
- action_verbs: Strong action verbs used
- domains: Industry or functional domains referenced
- achievement_types: Categories like "leadership", "technical", "cost_savings", "growth"

CHUNK ID FORMAT:
- Use format: {section_type}_{index}_{sub_index}
- Examples: work_0, work_1_highlight_2, education_0, skills_0, summary_0

OUTPUT SCHEMA:

{
  "source_chunks": {
    "created_at": "ISO 8601 timestamp",
    "source_document": "Original filename from meta.source",
    "total_chunks": number,
    "chunking_version": "1.0",
    
    "chunks": [
      {
        "chunk_id": "Unique identifier (e.g., work_0)",
        "chunk_type": "work|education|project|certification|award|skill|summary|contact|volunteer|publication|other",
        "json_path": "JSON path in Master_Resume.json (e.g., work[0])",
        "parent_context": {
          "section": "Section name",
          "entity_name": "Company/school/project name if applicable",
          "date_range": "Date range if applicable",
          "position_title": "Title if applicable"
        },
        "original_text": "EXACT verbatim text from this chunk",
        "semantic_tags": {
          "skills_mentioned": ["skill1", "skill2"],
          "tools_mentioned": ["tool1", "tool2"],
          "metrics_present": [
            {
              "value": "5M",
              "context": "events processed per day",
              "metric_type": "scale|percentage|currency|time|count"
            }
          ],
          "action_verbs": ["led", "designed", "implemented"],
          "domains": ["fintech", "payments", "machine learning"],
          "achievement_types": ["technical", "leadership", "efficiency"],
          "seniority_signals": ["led team", "mentored", "architected"]
        },
        "retrieval_hints": {
          "use_for": ["skill_verification", "experience_matching", "metric_claims"],
          "strong_evidence_for": ["Python expertise", "team leadership"],
          "weak_evidence_for": ["Kubernetes experience mentioned but not detailed"]
        },
        "word_count": number,
        "has_quantified_results": true|false
      }
    ],
    
    "index_summary": {
      "chunks_by_type": {
        "work": number,
        "education": number,
        "project": number,
        "skill": number,
        "other": number
      },
      "total_skills_indexed": ["deduplicated list of all skills"],
      "total_tools_indexed": ["deduplicated list of all tools"],
      "total_metrics_found": number,
      "coverage_assessment": "Description of what's well-documented vs sparse"
    }
  }
}
```

### User Prompt Template

```
Create a source chunk index from the following resume content. Each chunk should be atomic, self-contained, and tagged with semantic metadata for retrieval.

---
STRUCTURED RESUME TEXT (from P1.1):
---
{{structured_text_from_P1_1}}
---

MASTER RESUME JSON (from P1.4, for cross-referencing paths):
---
{{master_resume_json}}
---

Create chunks following the schema, ensuring:
1. Every piece of content is captured in exactly one chunk
2. Original text is preserved verbatim
3. Semantic tags accurately reflect chunk content
4. JSON paths correctly reference the Master_Resume.json structure

Return the complete Source_Chunks.json.
```

### Expected Output Format

```json
{
  "source_chunks": {
    "created_at": "2025-01-15T11:00:00Z",
    "source_document": "john_smith_resume.pdf",
    "total_chunks": 12,
    "chunking_version": "1.0",
    
    "chunks": [
      {
        "chunk_id": "summary_0",
        "chunk_type": "summary",
        "json_path": "basics.summary",
        "parent_context": {
          "section": "Professional Summary",
          "entity_name": null,
          "date_range": null,
          "position_title": null
        },
        "original_text": "Senior software engineer with 8+ years of experience building scalable distributed systems. Passionate about data infrastructure and real-time processing. Led teams of 5-10 engineers at high-growth startups.",
        "semantic_tags": {
          "skills_mentioned": ["distributed systems", "data infrastructure", "real-time processing"],
          "tools_mentioned": [],
          "metrics_present": [
            {
              "value": "8+",
              "context": "years of experience",
              "metric_type": "time"
            },
            {
              "value": "5-10",
              "context": "engineers led",
              "metric_type": "count"
            }
          ],
          "action_verbs": ["led"],
          "domains": ["software engineering", "data infrastructure"],
          "achievement_types": ["leadership", "technical"],
          "seniority_signals": ["senior", "led teams"]
        },
        "retrieval_hints": {
          "use_for": ["experience_level_verification", "leadership_claims"],
          "strong_evidence_for": ["8+ years experience", "team leadership", "distributed systems expertise"],
          "weak_evidence_for": []
        },
        "word_count": 38,
        "has_quantified_results": true
      },
      {
        "chunk_id": "work_0",
        "chunk_type": "work",
        "json_path": "work[0]",
        "parent_context": {
          "section": "Work Experience",
          "entity_name": "Acme Corporation",
          "date_range": "June 2020 – Present",
          "position_title": "Senior Software Engineer"
        },
        "original_text": "Senior Software Engineer\nAcme Corporation, San Francisco, CA\nJune 2020 – Present\n• Led development of microservices architecture serving 10M daily active users\n• Reduced API latency by 40% through caching optimization\n• Mentored 3 junior engineers and established code review practices",
        "semantic_tags": {
          "skills_mentioned": ["microservices architecture", "caching", "code review", "mentoring"],
          "tools_mentioned": [],
          "metrics_present": [
            {
              "value": "10M",
              "context": "daily active users served",
              "metric_type": "scale"
            },
            {
              "value": "40%",
              "context": "API latency reduction",
              "metric_type": "percentage"
            },
            {
              "value": "3",
              "context": "junior engineers mentored",
              "metric_type": "count"
            }
          ],
          "action_verbs": ["led", "reduced", "mentored", "established"],
          "domains": ["software engineering", "backend systems"],
          "achievement_types": ["technical", "leadership", "efficiency", "mentorship"],
          "seniority_signals": ["senior", "led development", "mentored", "established practices"]
        },
        "retrieval_hints": {
          "use_for": ["skill_verification", "leadership_verification", "metric_claims"],
          "strong_evidence_for": ["microservices expertise", "performance optimization", "team leadership", "mentoring ability"],
          "weak_evidence_for": []
        },
        "word_count": 52,
        "has_quantified_results": true
      },
      {
        "chunk_id": "work_1",
        "chunk_type": "work",
        "json_path": "work[1]",
        "parent_context": {
          "section": "Work Experience",
          "entity_name": "StartupXYZ",
          "date_range": "March 2017 – May 2020",
          "position_title": "Software Engineer"
        },
        "original_text": "Software Engineer\nStartupXYZ, Palo Alto, CA\nMarch 2017 – May 2020\n• Built real-time data pipeline processing 5M events/day\n• Designed and implemented fraud detection system using ML\n• Collaborated with data science team on model deployment",
        "semantic_tags": {
          "skills_mentioned": ["data pipeline", "real-time processing", "fraud detection", "ML", "model deployment"],
          "tools_mentioned": [],
          "metrics_present": [
            {
              "value": "5M",
              "context": "events processed per day",
              "metric_type": "scale"
            }
          ],
          "action_verbs": ["built", "designed", "implemented", "collaborated"],
          "domains": ["data engineering", "machine learning", "fraud detection"],
          "achievement_types": ["technical", "collaboration"],
          "seniority_signals": ["designed and implemented"]
        },
        "retrieval_hints": {
          "use_for": ["skill_verification", "ml_experience", "data_engineering"],
          "strong_evidence_for": ["data pipeline experience", "real-time processing", "ML implementation"],
          "weak_evidence_for": ["specific ML frameworks not mentioned", "fraud detection depth unclear"]
        },
        "word_count": 44,
        "has_quantified_results": true
      },
      {
        "chunk_id": "education_0",
        "chunk_type": "education",
        "json_path": "education[0]",
        "parent_context": {
          "section": "Education",
          "entity_name": "Stanford University",
          "date_range": "2015 – 2017",
          "position_title": "Master of Science in Computer Science"
        },
        "original_text": "Master of Science in Computer Science\nStanford University, 2017\nGPA: 3.8/4.0\nConcentration: Distributed Systems",
        "semantic_tags": {
          "skills_mentioned": ["distributed systems"],
          "tools_mentioned": [],
          "metrics_present": [
            {
              "value": "3.8/4.0",
              "context": "GPA",
              "metric_type": "score"
            }
          ],
          "action_verbs": [],
          "domains": ["computer science", "distributed systems"],
          "achievement_types": ["academic"],
          "seniority_signals": ["master's degree"]
        },
        "retrieval_hints": {
          "use_for": ["education_verification", "domain_expertise"],
          "strong_evidence_for": ["MS degree", "Stanford", "distributed systems focus"],
          "weak_evidence_for": []
        },
        "word_count": 18,
        "has_quantified_results": true
      },
      {
        "chunk_id": "skills_0",
        "chunk_type": "skill",
        "json_path": "skills",
        "parent_context": {
          "section": "Skills",
          "entity_name": null,
          "date_range": null,
          "position_title": null
        },
        "original_text": "Languages: Python, Java, Go, JavaScript\nFrameworks: React, Django, Spring Boot\nCloud: AWS (EC2, S3, Lambda), GCP\nDatabases: PostgreSQL, MongoDB, Redis",
        "semantic_tags": {
          "skills_mentioned": ["Python", "Java", "Go", "JavaScript", "React", "Django", "Spring Boot", "AWS", "GCP", "PostgreSQL", "MongoDB", "Redis"],
          "tools_mentioned": ["AWS EC2", "AWS S3", "AWS Lambda", "GCP", "PostgreSQL", "MongoDB", "Redis", "React", "Django", "Spring Boot"],
          "metrics_present": [],
          "action_verbs": [],
          "domains": ["programming", "web development", "cloud", "databases"],
          "achievement_types": [],
          "seniority_signals": []
        },
        "retrieval_hints": {
          "use_for": ["skill_verification", "tool_matching"],
          "strong_evidence_for": ["Python", "Java", "Go", "JavaScript", "AWS", "GCP", "PostgreSQL", "MongoDB", "Redis"],
          "weak_evidence_for": ["proficiency level not indicated", "recency not clear"]
        },
        "word_count": 24,
        "has_quantified_results": false
      }
    ],
    
    "index_summary": {
      "chunks_by_type": {
        "work": 2,
        "education": 1,
        "project": 0,
        "skill": 1,
        "summary": 1,
        "other": 0
      },
      "total_skills_indexed": [
        "Python", "Java", "Go", "JavaScript", "React", "Django", "Spring Boot",
        "AWS", "GCP", "PostgreSQL", "MongoDB", "Redis", "microservices",
        "distributed systems", "data pipeline", "real-time processing",
        "fraud detection", "ML", "caching", "code review", "mentoring"
      ],
      "total_tools_indexed": [
        "AWS EC2", "AWS S3", "AWS Lambda", "GCP", "PostgreSQL", "MongoDB",
        "Redis", "React", "Django", "Spring Boot"
      ],
      "total_metrics_found": 6,
      "coverage_assessment": "Strong coverage of work experience with quantified achievements. Skills section lists technologies but lacks proficiency levels. No projects section. Education well-documented with GPA."
    }
  }
}
```

### Usage Notes

1. **Runs Once Per Resume:** This prompt runs after P1.4 and the output (Source_Chunks.json) is used throughout Phases 5 and 6.

2. **Chunk Retrieval in Later Phases:** When Phase 5 rewrites bullets or Phase 6 audits truthfulness, they will receive relevant chunks selected by:
   - Matching `json_path` (for the section being rewritten/verified)
   - Matching `semantic_tags.skills_mentioned` (for skill claims)
   - Matching `semantic_tags.metrics_present` (for quantified claims)

3. **HITL Additions:** When users confirm new skills/experience in Phase 3, new chunks should be created with:
   - `chunk_type`: "hitl_addition"
   - `json_path`: Reference to where it was added in Master_Resume.json
   - `original_text`: The user's exact response
   - This ensures HITL-confirmed content is also retrievable for verification

4. **Chunk Retrieval Prompt (Used in Phases 5-6):**
   
   Later phases will use a simple retrieval pattern. The calling system should:
   ```
   1. Identify the claim or section being verified
   2. Filter Source_Chunks.json by:
      - json_path match (exact section)
      - semantic_tags overlap (skills, tools, domains)
      - retrieval_hints.use_for relevance
   3. Pass matching chunks to the verification prompt
   ```

5. **Storage:** Source_Chunks.json should be stored alongside Master_Resume.json and passed to relevant prompts in later phases.

---

## Integration with Later Phases

### Phase 5 (Content Rewriting) Integration

When P5.2 (Bullet Point Rewriting) rewrites a bullet from `work[0].highlights[1]`, the calling system should:

1. Retrieve chunk with `json_path: "work[0]"`
2. Pass the chunk's `original_text` as grounding context
3. The rewriting prompt will reference this to ensure claims stay grounded

### Phase 6 (QA & Verification) Integration

When P6.3 (Truthfulness Audit) verifies claims:

1. For each claim in the optimized resume, retrieve chunks where:
   - `semantic_tags.skills_mentioned` includes the claimed skill, OR
   - `semantic_tags.metrics_present` includes similar metrics, OR
   - `json_path` matches the claim's source section
2. Pass matching chunks to the audit prompt
3. The audit prompt determines if the claim is APPROVED, FLAGGED, or BLOCKED

### Chunk Addition for HITL Responses

When P3.6 (HITL Response Integration) adds user-confirmed experience:

```json
{
  "chunk_id": "hitl_001",
  "chunk_type": "hitl_addition",
  "json_path": "work[0].highlights[NEW]",
  "parent_context": {
    "section": "HITL Confirmation",
    "entity_name": "User-provided via gap questionnaire",
    "date_range": null,
    "position_title": null
  },
  "original_text": "User response: 'Yes, I have Kubernetes experience. At Acme Corp, I deployed our ML models to a Kubernetes cluster with 50 nodes. I configured auto-scaling and managed the Helm charts for our deployments.'",
  "semantic_tags": {
    "skills_mentioned": ["Kubernetes", "auto-scaling", "Helm"],
    "tools_mentioned": ["Kubernetes", "Helm"],
    "metrics_present": [
      {
        "value": "50",
        "context": "nodes in cluster",
        "metric_type": "count"
      }
    ],
    "action_verbs": ["deployed", "configured", "managed"],
    "domains": ["DevOps", "MLOps", "infrastructure"],
    "achievement_types": ["technical"],
    "seniority_signals": []
  },
  "retrieval_hints": {
    "use_for": ["skill_verification", "kubernetes_claims"],
    "strong_evidence_for": ["Kubernetes experience", "Helm experience", "ML deployment"],
    "weak_evidence_for": []
  },
  "word_count": 42,
  "has_quantified_results": true,
  "source": "hitl_gap_questionnaire",
  "confirmed_at": "2025-01-15T12:30:00Z"
}
```

---

## Appendix: Chunk Retrieval Reference

### Retrieval Function Specification

For automated pipelines, implement a retrieval function with this signature:

```python
def retrieve_chunks(
    source_chunks: dict,
    query_type: str,  # "json_path" | "skill" | "tool" | "metric" | "semantic"
    query_value: str | list,
    max_chunks: int = 5,
    min_relevance: float = 0.5
) -> list[dict]:
    """
    Retrieve relevant chunks for verification.
    
    query_type options:
    - "json_path": Exact match on json_path field
    - "skill": Match against semantic_tags.skills_mentioned
    - "tool": Match against semantic_tags.tools_mentioned  
    - "metric": Match against semantic_tags.metrics_present
    - "semantic": Fuzzy match against all semantic tags
    
    Returns list of chunk objects sorted by relevance.
    """
```

### Example Retrieval Scenarios

| Scenario | Query Type | Query Value | Expected Matches |
|----------|------------|-------------|------------------|
| Verify "Python expert" claim | skill | "Python" | skills_0, work_1 (if Python used there) |
| Verify "led team of 10" claim | metric | team size metrics | work_0 (mentions 3 engineers), summary_0 (mentions 5-10) |
| Rewrite work[0] bullet | json_path | "work[0]" | work_0 |
| Verify Kubernetes claim | skill | "Kubernetes" | Any chunks mentioning K8s, or HITL additions |

---

## Updated Prompt Inventory (Phase 1)

| ID | Name | Model | Purpose |
|----|------|-------|---------|
| P1.1 | Resume Text Structuring | Claude Sonnet 4 | Identify section boundaries |
| P1.2 | Resume to JSON Conversion | Claude Opus 4 | Convert to JSON Resume schema |
| P1.3 | Schema Validation & Self-Correction | Claude Sonnet 4 | Validate and fix structural errors |
| P1.4 | Fidelity Verification | Claude Opus 4 | Anti-hallucination checkpoint |
| **P1.5** | **Source Chunk Indexing** | **Claude Sonnet 4** | **Create RAG index for verification** |

**Phase 1 now produces two outputs:**
1. `Master_Resume.json` — Canonical resume data
2. `Source_Chunks.json` — Indexed chunks for RAG grounding
