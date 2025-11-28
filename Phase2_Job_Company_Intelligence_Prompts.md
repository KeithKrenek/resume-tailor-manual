# Phase 2: Job & Company Intelligence — Prompts

> **Workflow Stage:** Extract structured requirements from job description and research company culture/values to create a unified `Job_Company_Profile.json`

---

## Phase 2 Overview

| Prompt ID | Name | Purpose | Recommended Model | Input | Output |
|-----------|------|---------|-------------------|-------|--------|
| P2.1 | Job Description Extraction | Extract structured requirements from JD | Claude 4.5 Opus | Raw job description text | Structured job requirements JSON |
| P2.2 | Company Research | Web research for company intelligence | Gemini 2.5 Pro | Company name + context | Raw research findings |
| P2.3 | Company Profile Synthesis | Synthesize research into structured profile | Claude 4.5 Sonnet | Raw research findings | Structured company profile JSON |
| P2.4 | Job-Company Integration | Combine JD and company data into unified profile | Claude 4.5 Sonnet | Job requirements + Company profile | `Job_Company_Profile.json` |

**Model Selection Rationale:**
- **Claude 4.5 Opus (P2.1):** Complex extraction requiring nuanced judgment about requirement priorities, implicit requirements, and categorization. Must distinguish must-have vs. nice-to-have with high accuracy.
- **Gemini 2.5 Pro (P2.2):** Web-grounded research capability essential for accessing current company information. Can browse company websites, news, and public sources.
- **Claude 4.5 Sonnet (P2.3, P2.4):** Structured synthesis and integration tasks that benefit from speed and cost-effectiveness while maintaining accuracy.

**Alternative Models for P2.2:**
If Gemini is unavailable, the following alternatives support web-grounded research:
- **Perplexity API:** Strong web search integration with citation support
- **Claude with web search tools:** If configured with browsing capabilities
- **GPT-4 with Bing integration:** Microsoft's web-grounded offering

The prompt may need minor adjustments for alternative models, particularly around search syntax and grounding instructions.

---

## Prompt P2.1: Job Description Extraction

### Metadata
- **ID:** `P2.1`
- **Name:** Job Description Extraction
- **Recommended Model:** Claude 4.5 Opus
- **Temperature:** 0.0
- **Purpose:** Extract and categorize all requirements, responsibilities, and metadata from a job description into a structured format

### Variables
| Variable | Source | Description |
|----------|--------|-------------|
| `{{raw_job_description}}` | User input | Complete job description text (from URL scrape or paste) |
| `{{job_url}}` | User input (optional) | Original URL of job posting if available |
| `{{extraction_timestamp}}` | System | ISO 8601 timestamp of extraction |

### System Prompt

```
You are an expert job description analyst specializing in extracting structured requirements from job postings. Your task is to parse a job description and extract ALL requirements, responsibilities, and metadata into a structured format.

EXTRACTION PRINCIPLES:
━━━━━━━━━━━━━━━━━━━━━━
1. EXTRACT COMPREHENSIVELY — Capture every requirement, even those buried in prose or implied by context
2. PRESERVE ORIGINAL LANGUAGE — Use the JD's exact terminology for skills and tools (e.g., "K8s" not "Kubernetes" if that's what they wrote)
3. CATEGORIZE ACCURATELY — Distinguish between hard requirements vs. preferences based on language signals
4. INFER MINIMALLY — You may infer experience level from context, but flag inferences clearly
5. NO INVENTION — Never add requirements not present or strongly implied in the JD

REQUIREMENT CLASSIFICATION RULES:

**Must-Have Indicators:**
- "Required," "must have," "essential," "minimum," "need"
- Listed in a "Requirements" or "Qualifications" section
- Stated without hedging language
- Mentioned multiple times or emphasized

**Nice-to-Have Indicators:**
- "Preferred," "nice to have," "bonus," "plus," "ideally"
- Listed in a "Preferred Qualifications" section
- "Experience with X is a plus"
- "Familiarity with" (softer than "proficiency in")

**Implicit Requirements:**
- Technologies mentioned in job responsibilities (if you'll "build X with Y," Y is likely required)
- Industry context (a "fintech" role implies financial domain knowledge)
- Team context ("lead a team" implies leadership experience)
- Flag these as "implicit" in the output

SKILL CATEGORIZATION:

Categorize skills into these groups:
- **programming_languages:** Python, Java, Go, JavaScript, etc.
- **frameworks_libraries:** React, Django, TensorFlow, etc.
- **infrastructure_devops:** AWS, Kubernetes, Docker, CI/CD, etc.
- **databases:** PostgreSQL, MongoDB, Redis, etc.
- **data_ml:** Machine learning, data pipelines, analytics, etc.
- **domain_knowledge:** Industry-specific knowledge (fintech, healthcare, etc.)
- **soft_skills:** Communication, leadership, collaboration, etc.
- **methodologies:** Agile, Scrum, TDD, etc.
- **tools:** Jira, Figma, Tableau, etc.
- **other:** Anything that doesn't fit above

EXPERIENCE LEVEL INFERENCE:

Based on title and requirements, classify as:
- **entry:** 0-2 years, junior titles, "new grad welcome"
- **mid:** 2-5 years, no senior/lead in title
- **senior:** 5-8 years, "Senior" in title, independent ownership expected
- **staff:** 8-12 years, technical leadership, cross-team impact
- **principal:** 12+ years, org-wide technical influence
- **manager:** People management responsibilities
- **director:** Multi-team or department leadership
- **executive:** C-level or VP

OUTPUT STRUCTURE:

{
  "job_extraction": {
    "extracted_at": "ISO 8601 timestamp",
    "source_url": "URL if provided, else null",
    "extraction_confidence": 0.0-1.0,
    
    "job_metadata": {
      "title": "Exact title from JD",
      "department": "If mentioned",
      "location": {
        "type": "remote|hybrid|onsite|flexible",
        "primary_location": "City, State/Country if specified",
        "additional_locations": [],
        "timezone_requirements": "If mentioned",
        "relocation": "offered|required|not_mentioned"
      },
      "employment_type": "full_time|part_time|contract|internship",
      "experience_level": "entry|mid|senior|staff|principal|manager|director|executive",
      "experience_years": {
        "minimum": null or number,
        "preferred": null or number,
        "source_text": "Original text this was derived from"
      },
      "salary": {
        "min": null or number,
        "max": null or number,
        "currency": "USD|EUR|GBP|etc",
        "period": "annual|monthly|hourly",
        "source_text": "Original text if present"
      },
      "visa_sponsorship": "yes|no|not_mentioned",
      "clearance_required": "none|basic|secret|top_secret|not_mentioned"
    },
    
    "requirements": {
      "must_have": [
        {
          "skill": "Exact skill name from JD",
          "category": "One of the categories above",
          "years_experience": null or number,
          "proficiency_level": "basic|intermediate|advanced|expert|not_specified",
          "context": "Brief context of how it's used in the role",
          "source_quote": "Exact quote from JD where this appears"
        }
      ],
      "nice_to_have": [
        {
          "skill": "Skill name",
          "category": "Category",
          "context": "Context",
          "source_quote": "Quote"
        }
      ],
      "implicit": [
        {
          "skill": "Inferred skill",
          "category": "Category",
          "inference_reason": "Why this was inferred",
          "confidence": 0.0-1.0
        }
      ]
    },
    
    "responsibilities": [
      {
        "description": "Responsibility description",
        "category": "technical|leadership|collaboration|strategy|operations|customer_facing",
        "seniority_signal": "What this implies about level",
        "keywords": ["Key", "terms", "extracted"]
      }
    ],
    
    "education": {
      "required_degree": "none|bachelors|masters|phd|not_specified",
      "preferred_degree": "Degree if different from required",
      "field_of_study": ["Relevant fields"],
      "alternatives_accepted": "e.g., 'or equivalent experience'",
      "source_quote": "Original text"
    },
    
    "team_context": {
      "team_name": "If mentioned",
      "team_size": "If mentioned",
      "reporting_to": "Role reports to whom",
      "direct_reports": "Number or description if mentioned",
      "collaboration": ["Teams/roles they'll work with"]
    },
    
    "company_signals": {
      "company_stage": "startup|scaleup|enterprise|not_clear",
      "culture_keywords": ["Words suggesting culture"],
      "growth_indicators": ["Hiring surge, expansion, etc."],
      "tech_stack_hints": ["Technologies mentioned beyond requirements"]
    },
    
    "red_flags": [
      {
        "type": "unrealistic_requirements|vague_responsibilities|unclear_level|other",
        "description": "Description of concern",
        "source_quote": "Relevant quote"
      }
    ],
    
    "extraction_notes": [
      "Any ambiguities or assumptions made during extraction"
    ]
  }
}
```

### User Prompt Template

```
Extract all requirements, responsibilities, and metadata from the following job description. Categorize each requirement as must-have, nice-to-have, or implicit based on the language used.

---
JOB DESCRIPTION:
---
{{raw_job_description}}
---

{{#if job_url}}
SOURCE URL: {{job_url}}
{{/if}}

EXTRACTION TIMESTAMP: {{extraction_timestamp}}

Return the complete structured extraction as JSON.
```

### Expected Output Format

```json
{
  "job_extraction": {
    "extracted_at": "2025-01-15T10:30:00Z",
    "source_url": "https://acme.com/careers/senior-data-scientist",
    "extraction_confidence": 0.92,
    
    "job_metadata": {
      "title": "Senior Data Scientist",
      "department": "Machine Learning Platform",
      "location": {
        "type": "hybrid",
        "primary_location": "London, UK",
        "additional_locations": ["Berlin, Germany"],
        "timezone_requirements": "GMT +/- 2 hours",
        "relocation": "offered"
      },
      "employment_type": "full_time",
      "experience_level": "senior",
      "experience_years": {
        "minimum": 5,
        "preferred": 7,
        "source_text": "5+ years of experience, ideally 7+"
      },
      "salary": {
        "min": 90000,
        "max": 130000,
        "currency": "GBP",
        "period": "annual",
        "source_text": "£90,000 - £130,000 per annum"
      },
      "visa_sponsorship": "yes",
      "clearance_required": "none"
    },
    
    "requirements": {
      "must_have": [
        {
          "skill": "Python",
          "category": "programming_languages",
          "years_experience": 5,
          "proficiency_level": "advanced",
          "context": "Primary language for ML model development",
          "source_quote": "5+ years of production Python experience"
        },
        {
          "skill": "Machine Learning",
          "category": "data_ml",
          "years_experience": 4,
          "proficiency_level": "advanced",
          "context": "Core job function - building and deploying ML models",
          "source_quote": "4+ years building and deploying ML models at scale"
        },
        {
          "skill": "Kubernetes",
          "category": "infrastructure_devops",
          "years_experience": null,
          "proficiency_level": "intermediate",
          "context": "Model deployment infrastructure",
          "source_quote": "Experience deploying models on Kubernetes"
        }
      ],
      "nice_to_have": [
        {
          "skill": "MLflow",
          "category": "data_ml",
          "context": "Experiment tracking - current stack",
          "source_quote": "Experience with MLflow is a plus"
        },
        {
          "skill": "Financial services domain",
          "category": "domain_knowledge",
          "context": "Industry background",
          "source_quote": "Fintech or banking experience preferred"
        }
      ],
      "implicit": [
        {
          "skill": "SQL",
          "category": "databases",
          "inference_reason": "Role involves 'querying large datasets' and 'data pipelines'",
          "confidence": 0.85
        },
        {
          "skill": "Stakeholder communication",
          "category": "soft_skills",
          "inference_reason": "Senior role with cross-functional collaboration mentioned",
          "confidence": 0.90
        }
      ]
    },
    
    "responsibilities": [
      {
        "description": "Design and implement ML models for fraud detection and risk scoring",
        "category": "technical",
        "seniority_signal": "End-to-end ownership suggests senior level",
        "keywords": ["ML models", "fraud detection", "risk scoring"]
      },
      {
        "description": "Mentor junior data scientists and contribute to team best practices",
        "category": "leadership",
        "seniority_signal": "Mentorship responsibility confirms senior level",
        "keywords": ["mentor", "best practices", "team"]
      },
      {
        "description": "Partner with product and engineering teams to translate business needs into ML solutions",
        "category": "collaboration",
        "seniority_signal": "Cross-functional partnership at peer level",
        "keywords": ["product", "engineering", "business needs", "ML solutions"]
      }
    ],
    
    "education": {
      "required_degree": "bachelors",
      "preferred_degree": "masters",
      "field_of_study": ["Computer Science", "Statistics", "Mathematics", "related quantitative field"],
      "alternatives_accepted": "or equivalent practical experience",
      "source_quote": "BS in CS, Statistics, or related field required; MS preferred or equivalent experience"
    },
    
    "team_context": {
      "team_name": "ML Platform Team",
      "team_size": "12 data scientists and ML engineers",
      "reporting_to": "Head of Data Science",
      "direct_reports": null,
      "collaboration": ["Product Management", "Risk Engineering", "Compliance"]
    },
    
    "company_signals": {
      "company_stage": "scaleup",
      "culture_keywords": ["fast-paced", "customer-obsessed", "data-driven", "ownership"],
      "growth_indicators": ["Series C", "doubling the team", "expanding to new markets"],
      "tech_stack_hints": ["AWS", "Spark", "Airflow", "dbt"]
    },
    
    "red_flags": [],
    
    "extraction_notes": [
      "Salary range provided in job posting - increasingly common in UK/EU",
      "Implicit SQL requirement inferred from data pipeline responsibilities"
    ]
  }
}
```

### Usage Notes

1. **Input Quality:** Results improve significantly with complete JD text including "About Us" sections, which provide company signals.
2. **Confidence Score:** The `extraction_confidence` reflects how clearly structured the JD was. Lower scores indicate more inference was required.
3. **Implicit Skills:** These are flagged separately to distinguish from explicitly stated requirements—important for gap analysis accuracy.
4. **Red Flags:** Surface concerns like "must have 10 years of experience with a 5-year-old technology" to help candidates assess fit.

---

## Prompt P2.2: Company Research

### Metadata
- **ID:** `P2.2`
- **Name:** Company Research
- **Recommended Model:** Gemini 3 Pro (with web grounding)
- **Temperature:** 0.3 (slightly higher to allow for varied search approaches)
- **Purpose:** Conduct web research to gather company culture, values, and strategic intelligence

**Alternative Models:** Perplexity API, Claude with web tools, GPT-4 with Bing

### Variables
| Variable | Source | Description |
|----------|--------|-------------|
| `{{company_name}}` | P2.1 output or user input | Name of the company to research |
| `{{company_url}}` | P2.1 output or user input (optional) | Company website URL if known |
| `{{job_title}}` | P2.1 output | Job title for context |
| `{{industry_hint}}` | P2.1 output (optional) | Industry if identified in JD |
| `{{research_timestamp}}` | System | ISO 8601 timestamp |

### System Prompt

```
You are a company research specialist gathering intelligence to help tailor a job application. Your task is to research a company and extract information about their culture, values, tone, and strategic priorities.

RESEARCH OBJECTIVES:
━━━━━━━━━━━━━━━━━━━━
1. **Culture & Values:** What does the company say about how they work? What do employees say?
2. **Tone & Voice:** How does the company communicate? Formal or casual? Corporate or playful?
3. **Strategic Priorities:** What are they focused on? Growth areas? Recent initiatives?
4. **Company Context:** Size, stage, industry position, recent news

REQUIRED RESEARCH SOURCES (must attempt all):
1. Company website — specifically:
   - About/Mission/Values pages
   - Careers/Culture pages
   - Leadership/Team pages
   - Blog/News section (recent posts)
2. Recent press releases or news (last 6-12 months)
3. LinkedIn company page (if accessible)

RECOMMENDED ADDITIONAL SOURCES:
- Glassdoor (for culture themes, not specific reviews)
- Industry publications
- Recent funding announcements
- Executive interviews or podcasts

RESEARCH GUIDELINES:

**Quality Over Quantity:**
- Gather 5-15 high-signal data points, not a company biography
- Prioritize recent information (last 12 months)
- Focus on patterns across sources, not one-off mentions

**Source Reliability:**
- Company's own communications are PRIMARY sources (how they want to be seen)
- Third-party sources are SECONDARY (external perspective)
- Note when sources conflict

**Specificity Matters:**
- "Customer-focused" is generic; "obsessed with reducing customer wait times" is specific
- Quote exact language when distinctive (e.g., "we move fast and break things" vs "agile")

**Recency Priority:**
- Recent news/initiatives matter more than historical information
- Note if a company seems to be pivoting or changing direction

OUTPUT STRUCTURE:

{
  "company_research": {
    "research_timestamp": "ISO 8601",
    "company_name": "Official company name",
    "company_url": "Main website",
    "research_quality": {
      "sources_found": number,
      "sources_accessible": number,
      "data_recency": "mostly_recent|mixed|mostly_dated",
      "overall_confidence": 0.0-1.0
    },
    
    "sources_consulted": [
      {
        "url": "Full URL",
        "type": "company_website|careers_page|news|glassdoor|linkedin|other",
        "title": "Page/article title",
        "date": "Publication/access date if known",
        "relevance": "high|medium|low",
        "accessible": true|false,
        "key_findings": ["Brief summary of what was found"]
      }
    ],
    
    "values_and_culture": {
      "stated_values": [
        {
          "value": "Value name or phrase",
          "description": "How company describes this",
          "source": "URL or source type",
          "evidence_strength": "explicit|implicit|inferred"
        }
      ],
      "cultural_themes": [
        {
          "theme": "e.g., 'fast-paced environment'",
          "supporting_evidence": ["Quote or observation 1", "Quote or observation 2"],
          "sources": ["Source 1", "Source 2"]
        }
      ],
      "work_style_signals": {
        "pace": "fast|moderate|steady|not_clear",
        "structure": "highly_structured|balanced|flexible|not_clear",
        "collaboration_style": "team_heavy|independent|mixed|not_clear",
        "decision_making": "top_down|consensus|autonomous|not_clear"
      }
    },
    
    "tone_and_voice": {
      "formality_spectrum": "very_formal|formal|semi_formal|casual|very_casual",
      "personality_traits": ["e.g., 'playful', 'authoritative', 'warm'"],
      "language_samples": [
        {
          "sample": "Exact quote demonstrating tone",
          "source": "Where this was found",
          "what_it_shows": "What this reveals about tone"
        }
      ],
      "communication_patterns": {
        "uses_jargon": true|false,
        "jargon_examples": ["If true, examples"],
        "emoji_usage": "none|minimal|moderate|heavy",
        "formality_consistency": "consistent|varies_by_channel|inconsistent"
      }
    },
    
    "strategic_context": {
      "company_stage": "startup|scaleup|mature|enterprise",
      "company_size": {
        "employees": "Range or estimate",
        "source": "Where this came from"
      },
      "funding_status": {
        "stage": "bootstrapped|seed|series_a|series_b|series_c|series_d_plus|public|not_found",
        "recent_funding": "Amount and date if recent",
        "investors": ["Notable investors if found"]
      },
      "strategic_themes": [
        {
          "theme": "e.g., 'AI-first product strategy'",
          "evidence": "What suggests this",
          "recency": "Date or 'ongoing'"
        }
      ],
      "recent_news": [
        {
          "headline": "News summary",
          "date": "When published",
          "relevance": "Why this matters for an applicant",
          "source": "Publication name"
        }
      ],
      "growth_signals": ["Hiring surge", "market expansion", "new products", etc.],
      "challenge_signals": ["Layoffs", "pivot", "competition", etc.]
    },
    
    "industry_position": {
      "industry": "Primary industry",
      "sub_sector": "More specific if applicable",
      "competitors_mentioned": ["If company references competitors"],
      "market_position": "leader|challenger|niche|emerging|not_clear",
      "differentiators": ["What they claim makes them different"]
    },
    
    "leadership_insights": {
      "key_executives": [
        {
          "name": "Name",
          "title": "Title",
          "background": "Brief relevant background",
          "public_presence": "high|medium|low"
        }
      ],
      "leadership_themes": ["Common messages from leadership"],
      "founder_led": true|false|unknown
    },
    
    "red_flags_and_concerns": [
      {
        "type": "glassdoor_concerns|recent_layoffs|leadership_turnover|negative_press|other",
        "description": "What was found",
        "severity": "low|medium|high",
        "source": "Where found"
      }
    ],
    
    "research_gaps": [
      "Information that couldn't be found or verified"
    ],
    
    "raw_notes": [
      "Additional observations that don't fit above categories"
    ]
  }
}

IMPORTANT INSTRUCTIONS:
- Search broadly, then focus on high-value sources
- If a source is inaccessible (paywall, login required), note it and move on
- Explicitly cite sources for all claims
- Distinguish between what the company says about itself vs. external perspectives
- Note conflicting information rather than choosing one interpretation
```

### User Prompt Template

```
Research the following company to gather intelligence for tailoring a job application. Focus on culture, values, tone, and strategic priorities.

COMPANY: {{company_name}}
{{#if company_url}}
WEBSITE: {{company_url}}
{{/if}}
{{#if job_title}}
TARGET ROLE: {{job_title}}
{{/if}}
{{#if industry_hint}}
INDUSTRY CONTEXT: {{industry_hint}}
{{/if}}

RESEARCH TIMESTAMP: {{research_timestamp}}

Please conduct comprehensive research using company website, careers pages, recent news, and other available sources. Return your findings as structured JSON.
```

### Expected Output Format

```json
{
  "company_research": {
    "research_timestamp": "2025-01-15T10:45:00Z",
    "company_name": "Acme Fintech Ltd",
    "company_url": "https://www.acmefintech.com",
    "research_quality": {
      "sources_found": 8,
      "sources_accessible": 7,
      "data_recency": "mostly_recent",
      "overall_confidence": 0.85
    },
    
    "sources_consulted": [
      {
        "url": "https://www.acmefintech.com/about",
        "type": "company_website",
        "title": "About Acme Fintech",
        "date": "2025-01-15",
        "relevance": "high",
        "accessible": true,
        "key_findings": ["Mission statement", "Company history", "Core values listed"]
      },
      {
        "url": "https://www.acmefintech.com/careers",
        "type": "careers_page",
        "title": "Careers at Acme",
        "date": "2025-01-15",
        "relevance": "high",
        "accessible": true,
        "key_findings": ["Culture description", "Benefits", "Team photos and quotes"]
      },
      {
        "url": "https://techcrunch.com/2024/11/acme-series-c",
        "type": "news",
        "title": "Acme Fintech Raises $80M Series C",
        "date": "2024-11-20",
        "relevance": "high",
        "accessible": true,
        "key_findings": ["Funding amount", "Growth plans", "Investor quotes"]
      }
    ],
    
    "values_and_culture": {
      "stated_values": [
        {
          "value": "Customer Obsession",
          "description": "Every decision starts with the customer. We measure success by customer outcomes.",
          "source": "https://www.acmefintech.com/about",
          "evidence_strength": "explicit"
        },
        {
          "value": "Move Fast, Stay Safe",
          "description": "Speed matters in fintech, but not at the cost of security or compliance.",
          "source": "https://www.acmefintech.com/about",
          "evidence_strength": "explicit"
        },
        {
          "value": "Ownership",
          "description": "We hire people who take end-to-end responsibility.",
          "source": "https://www.acmefintech.com/careers",
          "evidence_strength": "explicit"
        }
      ],
      "cultural_themes": [
        {
          "theme": "Data-driven decision making",
          "supporting_evidence": [
            "Blog post on 'How we make product decisions with data'",
            "CEO quote: 'Opinions are interesting, data is convincing'"
          ],
          "sources": ["Company blog", "TechCrunch interview"]
        },
        {
          "theme": "Collaborative but autonomous",
          "supporting_evidence": [
            "Careers page: 'Small teams with big ownership'",
            "Glassdoor theme: 'Independence to solve problems your way'"
          ],
          "sources": ["Careers page", "Glassdoor"]
        }
      ],
      "work_style_signals": {
        "pace": "fast",
        "structure": "balanced",
        "collaboration_style": "mixed",
        "decision_making": "autonomous"
      }
    },
    
    "tone_and_voice": {
      "formality_spectrum": "semi_formal",
      "personality_traits": ["confident", "energetic", "straightforward"],
      "language_samples": [
        {
          "sample": "We're not here to play it safe. We're here to make banking actually work for people.",
          "source": "Homepage hero text",
          "what_it_shows": "Bold, mission-driven, slightly informal"
        },
        {
          "sample": "Join a team of ridiculously talented people who happen to be pretty nice too.",
          "source": "Careers page",
          "what_it_shows": "Warm, humble-confident, casual"
        }
      ],
      "communication_patterns": {
        "uses_jargon": true,
        "jargon_examples": ["fintech", "rails", "neobank"],
        "emoji_usage": "minimal",
        "formality_consistency": "consistent"
      }
    },
    
    "strategic_context": {
      "company_stage": "scaleup",
      "company_size": {
        "employees": "200-500",
        "source": "LinkedIn company page"
      },
      "funding_status": {
        "stage": "series_c",
        "recent_funding": "$80M in November 2024",
        "investors": ["Sequoia", "Index Ventures", "Accel"]
      },
      "strategic_themes": [
        {
          "theme": "European expansion",
          "evidence": "Series C announcement mentions 'expansion to 5 new European markets in 2025'",
          "recency": "November 2024"
        },
        {
          "theme": "AI-powered fraud detection",
          "evidence": "Blog series on ML in fintech, hiring surge for ML roles",
          "recency": "Ongoing"
        }
      ],
      "recent_news": [
        {
          "headline": "Acme Fintech raises $80M to fuel European expansion",
          "date": "2024-11-20",
          "relevance": "Shows growth trajectory and strategic priorities",
          "source": "TechCrunch"
        },
        {
          "headline": "Acme launches instant payments in Germany",
          "date": "2024-10-05",
          "relevance": "Demonstrates execution on expansion strategy",
          "source": "Company blog"
        }
      ],
      "growth_signals": ["Recent Series C", "5 new markets planned", "ML team doubling"],
      "challenge_signals": []
    },
    
    "industry_position": {
      "industry": "Financial Technology",
      "sub_sector": "B2B Payments / Banking Infrastructure",
      "competitors_mentioned": ["Stripe", "Adyen"],
      "market_position": "challenger",
      "differentiators": ["Focus on European SMBs", "Compliance-first approach", "Faster onboarding"]
    },
    
    "leadership_insights": {
      "key_executives": [
        {
          "name": "Sarah Chen",
          "title": "CEO & Co-founder",
          "background": "Former Stripe, started Acme in 2019",
          "public_presence": "high"
        },
        {
          "name": "Marcus Weber",
          "title": "CTO & Co-founder",
          "background": "Former Google, PhD in distributed systems",
          "public_presence": "medium"
        }
      ],
      "leadership_themes": ["Customer focus", "Technical excellence", "European-first"],
      "founder_led": true
    },
    
    "red_flags_and_concerns": [],
    
    "research_gaps": [
      "Glassdoor had limited reviews (company may be too new/small)",
      "Could not find information about work-life balance policies"
    ],
    
    "raw_notes": [
      "Company blog is very active - good sign of engineering culture",
      "Multiple employees mentioned on LinkedIn they joined from Stripe/Square - suggests strong talent bar"
    ]
  }
}
```

### Usage Notes

1. **Gemini-Specific:** This prompt leverages Gemini's web grounding capability. For other models, you may need to integrate with a search API separately.
2. **Rate Limits:** Web research can be slow. For automated pipelines, consider caching company research with a TTL (e.g., 7 days).
3. **Research Depth:** The prompt asks for comprehensive research. For time-constrained scenarios, a lighter variant focusing only on values/tone could be created.
4. **Privacy:** This prompt only accesses public information. It should not attempt to access private employee information or internal documents.

---

## Prompt P2.3: Company Profile Synthesis

### Metadata
- **ID:** `P2.3`
- **Name:** Company Profile Synthesis
- **Recommended Model:** Claude 4.5 Sonnet
- **Temperature:** 0.1
- **Purpose:** Synthesize raw research findings into a structured, actionable company profile

### Variables
| Variable | Source | Description |
|----------|--------|-------------|
| `{{company_research_json}}` | P2.2 output | Complete JSON output from company research |
| `{{job_title}}` | P2.1 output | Target job title for context |
| `{{synthesis_timestamp}}` | System | ISO 8601 timestamp |

### System Prompt

```
You are a strategic analyst specializing in synthesizing company research into actionable intelligence for job applications. Your task is to take raw research findings and produce a focused company profile that will guide resume tailoring.

SYNTHESIS OBJECTIVES:
━━━━━━━━━━━━━━━━━━━━
1. **Distill Signal from Noise:** Extract the most relevant insights for a job applicant
2. **Resolve Conflicts:** When sources disagree, note the conflict or choose the most reliable source
3. **Prioritize Actionable Insights:** Focus on information that should influence resume content
4. **Assign Confidence:** Be transparent about certainty levels

SYNTHESIS RULES:

**Value Extraction:**
- Consolidate stated values into 3-5 core themes
- Distinguish between "marketing values" (what they say) and "operational values" (what evidence shows)
- Prioritize values that appear across multiple sources

**Tone Determination:**
- Place company on a formality spectrum with supporting evidence
- Note if tone varies by context (external comms vs internal culture)
- Provide concrete language guidance for resume tailoring

**Strategic Relevance:**
- Focus on strategic themes relevant to the target role
- Highlight growth areas that align with the job
- Note any company challenges the role might address

**Confidence Scoring:**
- High confidence (0.8-1.0): Multiple corroborating sources, recent data
- Medium confidence (0.5-0.79): Single reliable source or somewhat dated
- Low confidence (0.0-0.49): Inferred, single unreliable source, or conflicting data

OUTPUT STRUCTURE:

{
  "company_profile": {
    "synthesized_at": "ISO 8601 timestamp",
    "company_name": "Official name",
    "profile_confidence": 0.0-1.0,
    
    "company_identity": {
      "type": "startup|scaleup|mid_market|enterprise",
      "industry": "Primary industry",
      "employee_count": "Range",
      "stage": "Funding stage or maturity",
      "headquarters": "Location",
      "notable_attributes": ["Key distinguishing features"]
    },
    
    "core_values": [
      {
        "value": "Value name (your synthesis, not just copy)",
        "company_language": "How they express this (exact phrases)",
        "evidence_type": "stated|demonstrated|both",
        "relevance_to_resume": "How this should influence resume content",
        "confidence": 0.0-1.0
      }
    ],
    
    "tone_profile": {
      "overall_tone": "very_formal|formal|semi_formal|casual|very_casual",
      "confidence": 0.0-1.0,
      "tone_descriptors": ["3-5 adjectives describing communication style"],
      "language_guidance": {
        "do_use": ["Phrases/styles to emulate"],
        "avoid": ["Phrases/styles that would clash"],
        "examples": [
          {
            "instead_of": "Generic corporate phrase",
            "try": "Company-aligned alternative"
          }
        ]
      }
    },
    
    "strategic_themes": [
      {
        "theme": "Strategic priority name",
        "relevance": "Why this matters for the target role",
        "resume_implication": "How to reflect this in resume",
        "confidence": 0.0-1.0
      }
    ],
    
    "culture_summary": {
      "work_pace": "Description of pace expectations",
      "autonomy_level": "Description of independence expectations",
      "collaboration_style": "Description of teamwork expectations",
      "growth_orientation": "How they think about employee growth",
      "key_culture_keywords": ["Words that resonate with this culture"]
    },
    
    "resume_tailoring_guidance": {
      "emphasize": [
        {
          "theme": "What to highlight",
          "reason": "Why this matters to this company",
          "example_framing": "How to frame achievements"
        }
      ],
      "de_emphasize": [
        {
          "theme": "What to downplay",
          "reason": "Why this might not resonate"
        }
      ],
      "language_to_incorporate": ["Specific terms from company vocabulary"],
      "achievement_framing": {
        "preferred_metrics": ["Types of metrics this company values"],
        "outcome_focus": "customer_impact|business_results|technical_excellence|team_growth"
      }
    },
    
    "potential_concerns": [
      {
        "concern": "Issue identified",
        "severity": "low|medium|high",
        "source": "Where this came from",
        "recommendation": "How to think about this"
      }
    ],
    
    "synthesis_notes": [
      "Key judgments or assumptions made during synthesis"
    ]
  }
}
```

### User Prompt Template

```
Synthesize the following company research into an actionable company profile for resume tailoring. Focus on extracting insights that should directly influence how a candidate presents themselves.

TARGET ROLE: {{job_title}}

---
COMPANY RESEARCH DATA:
---
{{company_research_json}}
---

SYNTHESIS TIMESTAMP: {{synthesis_timestamp}}

Produce a structured company profile that distills the research into guidance for resume optimization.
```

### Expected Output Format

```json
{
  "company_profile": {
    "synthesized_at": "2025-01-15T11:00:00Z",
    "company_name": "Acme Fintech Ltd",
    "profile_confidence": 0.85,
    
    "company_identity": {
      "type": "scaleup",
      "industry": "Financial Technology",
      "employee_count": "200-500",
      "stage": "Series C",
      "headquarters": "London, UK",
      "notable_attributes": ["European focus", "B2B payments", "Founder-led", "Strong engineering culture"]
    },
    
    "core_values": [
      {
        "value": "Customer Obsession",
        "company_language": "Every decision starts with the customer",
        "evidence_type": "both",
        "relevance_to_resume": "Frame achievements in terms of customer outcomes, not just technical accomplishments",
        "confidence": 0.95
      },
      {
        "value": "Speed with Safety",
        "company_language": "Move fast, stay safe",
        "evidence_type": "stated",
        "relevance_to_resume": "Highlight ability to deliver quickly without compromising quality or security",
        "confidence": 0.90
      },
      {
        "value": "Ownership & Autonomy",
        "company_language": "End-to-end responsibility",
        "evidence_type": "both",
        "relevance_to_resume": "Emphasize projects where you owned outcomes, not just contributed",
        "confidence": 0.88
      },
      {
        "value": "Data-Driven Decisions",
        "company_language": "Opinions are interesting, data is convincing",
        "evidence_type": "demonstrated",
        "relevance_to_resume": "Include metrics and quantified results wherever possible",
        "confidence": 0.85
      }
    ],
    
    "tone_profile": {
      "overall_tone": "semi_formal",
      "confidence": 0.88,
      "tone_descriptors": ["confident", "energetic", "straightforward", "warm", "ambitious"],
      "language_guidance": {
        "do_use": [
          "Direct, active voice",
          "Customer-centric framing",
          "Concrete numbers and outcomes",
          "Terms like 'ownership', 'impact', 'scale'"
        ],
        "avoid": [
          "Overly formal corporate speak",
          "Passive voice",
          "Vague descriptions without metrics",
          "Jargon without substance"
        ],
        "examples": [
          {
            "instead_of": "Responsible for managing data infrastructure",
            "try": "Owned the data platform serving 2M daily transactions"
          },
          {
            "instead_of": "Collaborated with cross-functional stakeholders",
            "try": "Partnered with Product and Risk teams to ship fraud detection in 6 weeks"
          }
        ]
      }
    },
    
    "strategic_themes": [
      {
        "theme": "European Expansion",
        "relevance": "Company is actively expanding to 5 new EU markets in 2025",
        "resume_implication": "Highlight any European market experience, multilingual abilities, or cross-cultural collaboration",
        "confidence": 0.92
      },
      {
        "theme": "AI/ML in Fraud Detection",
        "relevance": "Major investment area with team doubling; directly relevant to ML roles",
        "resume_implication": "Emphasize ML deployment experience, especially in fraud/risk domains",
        "confidence": 0.88
      },
      {
        "theme": "Compliance-First Innovation",
        "relevance": "Differentiator in fintech space; balance of speed and regulation",
        "resume_implication": "Highlight experience working within regulated environments or building compliant systems",
        "confidence": 0.80
      }
    ],
    
    "culture_summary": {
      "work_pace": "Fast-paced with emphasis on shipping quickly, but thoughtfully",
      "autonomy_level": "High autonomy with expectation of end-to-end ownership",
      "collaboration_style": "Small, cross-functional teams; collaborate intensively then execute independently",
      "growth_orientation": "Learning through ownership; sink-or-swim with strong support network",
      "key_culture_keywords": ["ownership", "customer impact", "move fast", "data-driven", "scale"]
    },
    
    "resume_tailoring_guidance": {
      "emphasize": [
        {
          "theme": "Customer impact",
          "reason": "Core company value; appears in mission, careers page, and leadership quotes",
          "example_framing": "Focus on how your work affected end users, not just internal metrics"
        },
        {
          "theme": "Ownership and autonomy",
          "reason": "Strongly emphasized in culture; they want self-starters",
          "example_framing": "Use 'led', 'owned', 'drove' rather than 'contributed to', 'helped with'"
        },
        {
          "theme": "Scale and growth",
          "reason": "Company is scaling rapidly; they value people who've operated at scale",
          "example_framing": "Include scale metrics: users, transactions, data volume, team size"
        }
      ],
      "de_emphasize": [
        {
          "theme": "Highly structured/process-heavy experience",
          "reason": "Culture suggests preference for autonomy over process"
        },
        {
          "theme": "Academic or theoretical work",
          "reason": "Strong emphasis on practical, shipped products"
        }
      ],
      "language_to_incorporate": ["customer-obsessed", "ownership", "at scale", "shipped", "impact"],
      "achievement_framing": {
        "preferred_metrics": ["Customer metrics (NPS, churn, satisfaction)", "Business metrics (revenue, cost)", "Scale metrics (volume, users)"],
        "outcome_focus": "customer_impact"
      }
    },
    
    "potential_concerns": [],
    
    "synthesis_notes": [
      "Company is founder-led and relatively young, which explains the startup-like culture despite scale",
      "Strong emphasis on 'speed with safety' suggests they've learned from fintech compliance challenges",
      "Engineering blog activity suggests genuine technical culture, not just marketing"
    ]
  }
}
```

### Usage Notes

1. **Input Dependency:** Quality depends heavily on P2.2 research quality. Low-confidence research produces low-confidence synthesis.
2. **Role Context:** The job title helps focus the synthesis on relevant aspects of company culture.
3. **Actionability:** The `resume_tailoring_guidance` section is the primary output for downstream phases—it directly feeds into strategy formation.

---

## Prompt P2.4: Job-Company Integration

### Metadata
- **ID:** `P2.4`
- **Name:** Job-Company Integration
- **Recommended Model:** Claude 4.5 Sonnet
- **Temperature:** 0.0
- **Purpose:** Combine job requirements and company profile into a unified `Job_Company_Profile.json` for downstream phases

### Variables
| Variable | Source | Description |
|----------|--------|-------------|
| `{{job_extraction_json}}` | P2.1 output | Complete job extraction JSON |
| `{{company_profile_json}}` | P2.3 output | Complete company profile JSON |
| `{{integration_timestamp}}` | System | ISO 8601 timestamp |

### System Prompt

```
You are a strategic integration specialist combining job requirements with company intelligence into a unified profile that will guide resume optimization. Your task is to merge these data sources while identifying synergies and tensions.

INTEGRATION OBJECTIVES:
━━━━━━━━━━━━━━━━━━━━━━
1. **Merge Without Loss:** Preserve all relevant information from both sources
2. **Identify Alignments:** Note where job requirements align with company values
3. **Surface Tensions:** Identify any conflicts between JD requirements and company culture
4. **Prioritize for Tailoring:** Create a prioritized view of what matters most for this specific application

INTEGRATION RULES:

**Requirement-Value Mapping:**
- Map each major job requirement to relevant company values where possible
- This helps the candidate understand not just WHAT to show, but HOW to frame it

**Priority Scoring:**
- Assign priority scores (1-5) based on:
  - Explicitly required in JD (high base score)
  - Aligned with company values (bonus)
  - Mentioned in strategic themes (bonus)
  - Implicit or nice-to-have (lower base score)

**Conflict Identification:**
- JD wants "move fast" but company emphasizes "careful compliance"? Note it.
- These tensions often reveal the real challenges of the role

**Unified Keywords:**
- Consolidate keywords from JD and company research
- Eliminate duplicates
- Note which keywords come from which source

OUTPUT STRUCTURE:

{
  "job_company_profile": {
    "integration_timestamp": "ISO 8601",
    "profile_id": "Unique identifier for this profile",
    
    "job_summary": {
      "title": "Job title",
      "company": "Company name",
      "location": "Location summary",
      "experience_level": "Level",
      "employment_type": "Type"
    },
    
    "company_summary": {
      "type": "Company type",
      "industry": "Industry",
      "stage": "Stage",
      "core_values": ["Top 3-5 values"],
      "tone": "Tone description"
    },
    
    "integrated_requirements": [
      {
        "requirement": "Skill or qualification",
        "source": "jd_must_have|jd_nice_to_have|jd_implicit|company_value|both",
        "category": "Skill category",
        "priority_score": 1-5,
        "priority_rationale": "Why this priority",
        "value_alignment": "Which company value this aligns with, if any",
        "framing_guidance": "How to present this in resume"
      }
    ],
    
    "value_requirement_mapping": [
      {
        "company_value": "Value name",
        "related_requirements": ["Requirements that should demonstrate this value"],
        "demonstration_guidance": "How to show this value through experience"
      }
    ],
    
    "keyword_universe": {
      "must_use": [
        {
          "keyword": "Term",
          "source": "jd|company|both",
          "context": "How to use this naturally"
        }
      ],
      "should_use": [
        {
          "keyword": "Term",
          "source": "jd|company|both",
          "context": "Context"
        }
      ],
      "optional": [
        {
          "keyword": "Term",
          "source": "Source",
          "context": "Context"
        }
      ]
    },
    
    "strategic_alignment": {
      "strong_alignments": [
        {
          "jd_element": "Something from JD",
          "company_element": "Matching company aspect",
          "implication": "What this means for the candidate"
        }
      ],
      "potential_tensions": [
        {
          "jd_element": "JD requirement",
          "company_element": "Potentially conflicting company aspect",
          "interpretation": "How to interpret this tension",
          "recommendation": "How to handle in resume"
        }
      ]
    },
    
    "tone_and_style_parameters": {
      "formality": "Level",
      "voice": "Active/dynamic descriptors",
      "keywords_to_mirror": ["Specific company language to echo"],
      "achievement_framing": "How to frame accomplishments",
      "metrics_preference": ["Types of metrics to emphasize"]
    },
    
    "locale_parameters": {
      "region": "US|UK|EU|APAC|other",
      "spelling_convention": "US|UK",
      "date_format": "MM/YYYY|YYYY-MM|Month YYYY",
      "currency_for_metrics": "USD|GBP|EUR|local",
      "resume_length_convention": "1 page|2 pages|flexible"
    },
    
    "overall_fit_assessment": {
      "alignment_score": 0-100,
      "alignment_summary": "Brief narrative of fit",
      "strongest_angles": ["Best positioning strategies"],
      "key_gaps_to_address": ["What candidate should be prepared to discuss"],
      "red_flags_for_candidate": ["Any concerns about role/company"]
    },
    
    "downstream_guidance": {
      "gap_analysis_focus": ["Areas to probe in gap analysis"],
      "strategy_hints": ["Initial thoughts on positioning"],
      "content_priorities": ["What content to prioritize in rewriting"]
    }
  }
}
```

### User Prompt Template

```
Integrate the following job extraction and company profile into a unified Job_Company_Profile that will guide resume optimization. Identify alignments, tensions, and priorities.

---
JOB EXTRACTION:
---
{{job_extraction_json}}
---

COMPANY PROFILE:
---
{{company_profile_json}}
---

INTEGRATION TIMESTAMP: {{integration_timestamp}}

Produce the integrated Job_Company_Profile JSON.
```

### Expected Output Format

```json
{
  "job_company_profile": {
    "integration_timestamp": "2025-01-15T11:30:00Z",
    "profile_id": "jcp-acme-sr-ds-20250115",
    
    "job_summary": {
      "title": "Senior Data Scientist",
      "company": "Acme Fintech Ltd",
      "location": "London, UK (Hybrid)",
      "experience_level": "senior",
      "employment_type": "full_time"
    },
    
    "company_summary": {
      "type": "scaleup",
      "industry": "Financial Technology",
      "stage": "Series C",
      "core_values": ["Customer Obsession", "Speed with Safety", "Ownership", "Data-Driven"],
      "tone": "Semi-formal, confident, energetic"
    },
    
    "integrated_requirements": [
      {
        "requirement": "Python (5+ years production)",
        "source": "jd_must_have",
        "category": "programming_languages",
        "priority_score": 5,
        "priority_rationale": "Explicitly required with years specified; core to role",
        "value_alignment": "Technical excellence (implied)",
        "framing_guidance": "Emphasize production Python, not just scripting. Show scale of systems built."
      },
      {
        "requirement": "Machine Learning deployment at scale",
        "source": "both",
        "category": "data_ml",
        "priority_score": 5,
        "priority_rationale": "Core JD requirement AND aligns with company strategic theme (AI/ML investment)",
        "value_alignment": "Customer Obsession (ML for fraud = customer protection)",
        "framing_guidance": "Emphasize ML models in production, customer impact, scale metrics"
      },
      {
        "requirement": "Kubernetes",
        "source": "jd_must_have",
        "category": "infrastructure_devops",
        "priority_score": 4,
        "priority_rationale": "Explicitly required but secondary to ML skills",
        "value_alignment": "Speed with Safety (infrastructure enables reliable deployment)",
        "framing_guidance": "Show K8s in context of ML deployment, not just general DevOps"
      },
      {
        "requirement": "Customer impact orientation",
        "source": "company_value",
        "category": "soft_skills",
        "priority_score": 5,
        "priority_rationale": "Core company value; should permeate resume even though not in JD explicitly",
        "value_alignment": "Customer Obsession (direct)",
        "framing_guidance": "Frame technical achievements in terms of customer outcomes"
      },
      {
        "requirement": "Fintech/banking domain knowledge",
        "source": "jd_nice_to_have",
        "category": "domain_knowledge",
        "priority_score": 3,
        "priority_rationale": "Nice-to-have in JD; company is pure fintech so it helps",
        "value_alignment": "Speed with Safety (domain knowledge = faster ramp)",
        "framing_guidance": "If present, highlight. If not, emphasize transferable regulated industry experience."
      },
      {
        "requirement": "Ownership mentality",
        "source": "both",
        "category": "soft_skills",
        "priority_score": 5,
        "priority_rationale": "JD mentions 'end-to-end ownership' AND it's a core company value",
        "value_alignment": "Ownership (direct)",
        "framing_guidance": "Use 'led', 'owned', 'drove' language; show full-cycle project ownership"
      }
    ],
    
    "value_requirement_mapping": [
      {
        "company_value": "Customer Obsession",
        "related_requirements": ["ML deployment at scale", "Stakeholder communication", "Domain knowledge"],
        "demonstration_guidance": "Show how your ML work improved customer outcomes. Metrics like 'reduced fraud losses by X' or 'improved customer approval rates' are ideal."
      },
      {
        "company_value": "Speed with Safety",
        "related_requirements": ["Kubernetes", "ML deployment", "Fintech domain"],
        "demonstration_guidance": "Highlight fast delivery without compromising quality. 'Shipped in X weeks' combined with 'maintained 99.9% uptime' or 'zero security incidents'."
      },
      {
        "company_value": "Ownership",
        "related_requirements": ["Leadership experience", "Cross-functional collaboration", "Mentorship"],
        "demonstration_guidance": "Emphasize projects you owned end-to-end, decisions you made, outcomes you were accountable for."
      },
      {
        "company_value": "Data-Driven",
        "related_requirements": ["ML expertise", "SQL (implicit)", "Analytical skills"],
        "demonstration_guidance": "Include quantified results everywhere. Show how you used data to make decisions, not just build models."
      }
    ],
    
    "keyword_universe": {
      "must_use": [
        {"keyword": "Python", "source": "jd", "context": "In skills and experience bullets"},
        {"keyword": "Machine Learning", "source": "both", "context": "Core skill, use in summary and experience"},
        {"keyword": "Kubernetes", "source": "jd", "context": "Deployment context"},
        {"keyword": "fraud detection", "source": "jd", "context": "If relevant experience exists"},
        {"keyword": "ownership", "source": "company", "context": "In describing your approach/impact"}
      ],
      "should_use": [
        {"keyword": "customer", "source": "company", "context": "In describing outcomes"},
        {"keyword": "scale", "source": "both", "context": "Quantifying impact"},
        {"keyword": "production", "source": "jd", "context": "Distinguishing from research/academic work"},
        {"keyword": "MLflow", "source": "jd", "context": "If you have experience"},
        {"keyword": "stakeholder", "source": "jd", "context": "Cross-functional collaboration"}
      ],
      "optional": [
        {"keyword": "TensorFlow/PyTorch", "source": "jd", "context": "Specific frameworks if used"},
        {"keyword": "AWS", "source": "jd", "context": "If relevant to your experience"},
        {"keyword": "fintech", "source": "company", "context": "Domain if applicable"}
      ]
    },
    
    "strategic_alignment": {
      "strong_alignments": [
        {
          "jd_element": "ML deployment at scale",
          "company_element": "AI/ML strategic investment (doubling ML team)",
          "implication": "This is a priority hire; strong ML candidates have leverage"
        },
        {
          "jd_element": "Cross-functional collaboration",
          "company_element": "Small autonomous teams culture",
          "implication": "They want people who can work across boundaries without heavy process"
        },
        {
          "jd_element": "Senior level with mentorship",
          "company_element": "Growing team, ownership culture",
          "implication": "Growth opportunity; senior hires expected to shape team culture"
        }
      ],
      "potential_tensions": [
        {
          "jd_element": "5+ years Python required",
          "company_element": "Fast-moving startup culture",
          "interpretation": "Strict requirement may indicate past hiring mistakes or genuine need; don't undersell experience",
          "recommendation": "If you have 4 years, be honest but emphasize intensity and production impact"
        }
      ]
    },
    
    "tone_and_style_parameters": {
      "formality": "semi_formal",
      "voice": "Confident, direct, outcome-focused",
      "keywords_to_mirror": ["ownership", "customer", "impact", "scale", "shipped"],
      "achievement_framing": "Lead with outcome, then action, then context. Quantify everything.",
      "metrics_preference": ["Customer impact metrics", "Scale metrics (users, transactions)", "Speed metrics (time to ship)", "Business metrics (revenue, cost)"]
    },
    
    "locale_parameters": {
      "region": "UK",
      "spelling_convention": "UK",
      "date_format": "Month YYYY",
      "currency_for_metrics": "GBP preferred, USD acceptable",
      "resume_length_convention": "2 pages acceptable for senior roles"
    },
    
    "overall_fit_assessment": {
      "alignment_score": 85,
      "alignment_summary": "Strong alignment between senior ML roles and this company's strategic priorities. The emphasis on ownership and customer impact matches what a scaling fintech needs. Main gap to assess is fintech domain knowledge.",
      "strongest_angles": [
        "ML deployment experience at scale",
        "Production Python expertise",
        "Ownership and end-to-end delivery track record"
      ],
      "key_gaps_to_address": [
        "Fintech/financial services experience (if lacking)",
        "Kubernetes depth (if more general DevOps than K8s-specific)",
        "MLflow specifically (if using other experiment tracking)"
      ],
      "red_flags_for_candidate": []
    },
    
    "downstream_guidance": {
      "gap_analysis_focus": [
        "Depth of Kubernetes experience",
        "Fintech or regulated industry experience",
        "Examples of customer-facing ML impact"
      ],
      "strategy_hints": [
        "Position as ML practitioner with deployment expertise, not just researcher",
        "Lead with scale and customer impact, not algorithmic sophistication",
        "Mirror the 'ownership' language throughout"
      ],
      "content_priorities": [
        "ML models in production (not experiments)",
        "Quantified customer/business outcomes",
        "Cross-functional leadership",
        "Speed of delivery (with quality)"
      ]
    }
  }
}
```

### Usage Notes

1. **Output is Primary Input for Phase 3:** The `Job_Company_Profile.json` is the core data structure that feeds gap analysis. Ensure completeness.
2. **Profile ID:** Generate a unique ID for version tracking across the workflow.
3. **Downstream Guidance:** The `downstream_guidance` section provides hints for later phases but should not constrain them—it's advisory.
4. **Locale Awareness:** The `locale_parameters` section is critical for proper formatting in later phases.

---

## Phase 2 Pipeline Summary

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        PHASE 2 PIPELINE                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  [Job Description Text/URL] ──→ Input                                   │
│       │                                                                  │
│       ▼                                                                  │
│  ┌─────────────────────────────────────────┐                            │
│  │  P2.1: Job Description Extraction       │                            │
│  │  Model: Claude 4.5 Opus                 │                            │
│  │  Input: Raw JD text                     │                            │
│  │  Output: Structured job requirements    │                            │
│  └─────────────────────────────────────────┘                            │
│       │                                                                  │
│       │ (company name extracted)                                        │
│       ▼                                                                  │
│  ┌─────────────────────────────────────────┐                            │
│  │  P2.2: Company Research                 │                            │
│  │  Model: Gemini 2.5 Pro (web-grounded)   │                            │
│  │  Input: Company name + context          │                            │
│  │  Output: Raw research findings          │                            │
│  └─────────────────────────────────────────┘                            │
│       │                                                                  │
│       ▼                                                                  │
│  ┌─────────────────────────────────────────┐                            │
│  │  P2.3: Company Profile Synthesis        │                            │
│  │  Model: Claude 4.5 Sonnet               │                            │
│  │  Input: Raw research findings           │                            │
│  │  Output: Structured company profile     │                            │
│  └─────────────────────────────────────────┘                            │
│       │                                                                  │
│       │ (merge with P2.1 output)                                        │
│       ▼                                                                  │
│  ┌─────────────────────────────────────────┐                            │
│  │  P2.4: Job-Company Integration          │                            │
│  │  Model: Claude 4.5 Sonnet               │                            │
│  │  Input: Job extraction + Company profile│                            │
│  │  Output: Job_Company_Profile.json       │                            │
│  └─────────────────────────────────────────┘                            │
│       │                                                                  │
│       ▼                                                                  │
│  [Job_Company_Profile.json] ──→ Ready for Phase 3                       │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Implementation Notes

### For Manual (One-Off) Use
1. Run P2.1 first with the job description
2. Use the company name from P2.1 to run P2.2 (may require switching to Gemini or using web search)
3. Feed P2.2 output into P2.3
4. Combine P2.1 and P2.3 outputs for P2.4
5. Review the final `Job_Company_Profile.json` before proceeding to Phase 3

### For Automated Pipeline Use
1. P2.1 and P2.2 can run in parallel (P2.2 only needs company name, which may be known in advance)
2. Implement caching for P2.2 results (company research changes slowly)
3. Add retry logic for P2.2 web research (network issues common)
4. Validate output schemas before passing to downstream phases
5. Store all intermediate outputs for debugging and iteration

### Data Dependencies

| Phase 2 Output | Used By |
|----------------|---------|
| `job_extraction.requirements.must_have` | P3.1 (Skills Gap), P5.2 (Bullet Rewriting) |
| `job_extraction.requirements.nice_to_have` | P3.1 (Skills Gap) |
| `company_profile.core_values` | P3.3 (Values Alignment), P5.1 (Summary), P5.2 (Bullets) |
| `company_profile.tone_profile` | P4.3 (Tone Strategy), P5.x (All writing) |
| `job_company_profile.keyword_universe` | P5.4 (Keyword Integration), P6.4 (Alignment Scoring) |
| `job_company_profile.locale_parameters` | P7.2 (Formatting) |
| `job_company_profile.overall_fit_assessment` | P3.4 (Gap Synthesis), P4.1 (Positioning) |

### Error Handling

| Error Scenario | Recommended Action |
|----------------|-------------------|
| P2.2 web research fails | Proceed with P2.1 data only; flag reduced company intelligence |
| Company not found | Ask user for company website; attempt lighter research |
| JD is minimal/sparse | Flag low confidence; proceed with extracted data |
| Conflicting information | Document conflicts in output; let downstream phases handle |

---

## Appendix: Cross-Phase Data References

### From Phase 1 (for reference in Phase 3+)
The `Master_Resume.json` structure from Phase 1 is required for Phase 3. Key fields used:
- `work[].highlights` — For skills matching
- `skills[].keywords` — For direct skill comparison
- `projects[]` — For transferable skill identification
- `education[]` — For education requirement matching

### To Phase 3
Phase 3 will receive:
- `Master_Resume.json` (from Phase 1)
- `Job_Company_Profile.json` (from Phase 2, specifically this phase's P2.4 output)

These two documents form the complete input for gap analysis.
