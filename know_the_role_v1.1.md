# Resume Match AI Chrome Extension --- System Design (SSOT)

> **Version:** 1.0 (MVP)\
> **Status:** Design Specification (Single Source of Truth)

------------------------------------------------------------------------

# 1. Objective

Build an **open-source, privacy-first Chrome Extension** that instantly
compares a user's resume against a Job Description (JD) on supported job
portals and provides an explainable match score.

The extension should work **without a backend** for the MVP. Users may
optionally connect their own LLM provider (OpenAI, Gemini, Anthropic,
OpenRouter) or a local LLM (Ollama) for deeper analysis.

------------------------------------------------------------------------

# 2. Goals

-   Zero backend for MVP
-   Resume stays on the user's machine
-   Fast (\<1 second) deterministic scoring
-   Optional AI explanation
-   Open-source and extensible
-   Explainable scoring (not a black box)
-   Multi-provider LLM support

------------------------------------------------------------------------

# 3. Non Goals (MVP)

-   User authentication
-   Cloud storage
-   Resume history
-   Analytics dashboard
-   Team collaboration

------------------------------------------------------------------------

# 4. High Level Architecture

    User
     │
     ▼
    Chrome Extension
     │
     ├── Resume Manager
     ├── Job Description Extractor
     ├── Resume Parser
     ├── Scoring Engine
     ├── LLM Adapter
     └── UI
            │
            ├── Local Storage
            ├── Optional LLM API
            └── Optional Ollama

------------------------------------------------------------------------

# 5. Technology Stack

## Frontend

-   React
-   TypeScript
-   TailwindCSS
-   Chrome Extension Manifest V3

## Libraries

-   PDF.js (Document Model extraction from text-based PDFs)
-   Mozilla Readability (generic page extraction)
-   Zod (schema validation)
-   Fuse.js (fuzzy keyword matching)
-   Transformers.js (Phase-2 local embeddings)

## Storage

-   chrome.storage.local
-   IndexedDB (future: embedding model)

## Optional LLM Providers

-   OpenAI
-   Gemini
-   Anthropic
-   OpenRouter
-   Ollama (Local)

------------------------------------------------------------------------

# 6. System Flow

    Upload Resume (once)
        │
        ▼
PDF.js
        │
        ▼
Document Model
        │
        ▼
Section Detection
        │
        ▼
Resume Parser
        │
        ▼
Resume JSON
        │
Stored locally
        │
        ▼
Open Job Page
        │
        ▼
Extract JD
        │
        ▼
Canonical JD JSON
        │
        ▼
Deterministic Scoring
        │
        ▼
Overall Score
        │
If score > threshold AND AI enabled
        │
LLM Analysis
        │
Enhanced Result

------------------------------------------------------------------------

# 7. Resume Manager

## Input

PDF Resume

## Processing

The Resume Intelligence Engine follows a hybrid deterministic pipeline.

### Step 1 - Document Model Extraction

Input:
- Text-based PDF

Process:
- PDF.js extracts document elements while preserving layout.

Example:

PDF
↓
Document Model

Output:
Each document element contains:
- text
- page
- x/y coordinates
- width
- height
- font information

### Step 2 - Section Detection (Primary Path)

Goal:
Identify logical sections using layout information.

Example:

Experience
Skills
Education
Projects

Signals:
- Font size
- Bold
- Position
- White space
- Heading vocabulary

Output:
- Experience Block
- Skills Block
- Education Block
- Project Block

### Step 3 - Entity Extraction (Fallback)

If section detection misses information, directly extract entities from the Document Model.

Examples:
- Company
- Job Title
- Dates
- Skills
- Degree
- University

### Step 4 - Merge

Merge results from Section Detection and Entity Extraction into one canonical Resume JSON.

## Intermediate Representation

```
PDF
↓
Document Model
↓
Resume JSON
```

## Document Model

The **Document Model** is the canonical intermediate representation produced by PDF.js.

Each element preserves:
- text
- page number
- x coordinate
- y coordinate
- width
- height
- font information (if available)

Plain text is a derived representation rather than the primary output.

## Output

``` json
{
  "skills": [],
  "experience_years": 10,
  "education": [],
  "projects": [],
  "certifications": []
}
```

Resume JSON becomes the canonical representation used throughout the
application.

------------------------------------------------------------------------

# 8. Job Description Extractor

## Input

Current browser tab

## Processing

The JD Intelligence Engine mirrors the Resume Intelligence Engine.

### Step 1 - DOM Extraction

Current Browser Tab
↓
Content Script
↓
Document Model

### Step 2 - Section Detection

Identify:
- Responsibilities
- Skills
- Qualifications
- Benefits (optional)

### Step 3 - Entity Extraction

Fallback extraction for:
- Company
- Job Title
- Skills
- Experience
- Responsibilities

### Step 4 - Merge

Produce one canonical JD JSON.

Priority:

1. Site-specific parser
2. Mozilla Readability
3. Visible DOM text fallback

Every extractor returns the same canonical schema.

## Output

Normalized Job Description

    {
     company,
     title,
     skills,
     responsibilities,
     experience,
     education,
     domain
    }

------------------------------------------------------------------------

# 9. Deterministic Scoring Engine

This engine runs first.

No LLM required.

## Inputs

Resume JSON

-   

Normalized JD

## Outputs

    {
     overall_score,
     skills_score,
     experience_score,
     domain_score,
     responsibility_score,
     missing_skills,
     matched_skills
    }

------------------------------------------------------------------------

# 10. Scoring Strategy

## Skills Score (35%)

Compare:

Resume Skills

vs

JD Skills

Method

-   Exact match
-   Synonym dictionary
-   Fuzzy matching

Output

    0-100

------------------------------------------------------------------------

## Experience Score (25%)

Example

JD

    8+ years

Resume

    10 years

Output

    100

------------------------------------------------------------------------

## Domain Score (15%)

Initially

Rule based

Examples

    RAG
    Generative AI
    Data Engineering
    Healthcare
    Finance

Phase-2

Embedding similarity

------------------------------------------------------------------------

## Responsibility Score (25%)

Compare

-   Built
-   Designed
-   Led
-   Deployed
-   Optimized

with

JD responsibilities.

Initially keyword/rule based.

LLM can later refine this score.

------------------------------------------------------------------------

# 11. Overall Formula

    Overall =
    0.35 × Skills
    +
    0.25 × Experience
    +
    0.15 × Domain
    +
    0.25 × Responsibilities

Weights should remain configurable.

------------------------------------------------------------------------

# 12. LLM Decision Layer

Default:

No LLM.

If

-   AI enabled
-   API key available OR Ollama configured
-   Overall score \>= configurable threshold (default 50%)

then call LLM.

Purpose:

-   Explain score
-   Identify missing skills
-   Suggest resume improvements
-   Recommend interview preparation

The deterministic score remains the source of truth.

------------------------------------------------------------------------

# 13. Supported Providers

Cloud

-   OpenAI
-   Gemini
-   Anthropic
-   OpenRouter

Local

-   Ollama

Future providers can implement a common interface.

------------------------------------------------------------------------

# 14. Local LLM

Supported via Ollama.

Example models

-   Qwen
-   Llama
-   Mistral

No cloud calls.

Maximum privacy.

------------------------------------------------------------------------

# 15. Data Privacy

Resume never leaves the browser unless the user explicitly enables a
cloud provider.

No telemetry in MVP.

No resume upload.

No backend database.

------------------------------------------------------------------------

# 16. Future Phase

-   Local embeddings
-   Better semantic scoring
-   Additional job portals
-   Multi-language resumes

------------------------------------------------------------------------

# 17. Packaging

Chrome Extension

Manifest V3

Package

    npm run build

Output

    dist/

Load as

Developer Mode

or

Publish to Chrome Web Store.

------------------------------------------------------------------------

# 18. Testing Strategy

## Unit Tests

-   Resume parsing
-   JD extraction
-   Score calculation
-   Weight calculation

## Integration Tests

-   LinkedIn
-   Greenhouse
-   Lever
-   Instahyre

Verify

-   JD extraction
-   Resume comparison
-   UI rendering

## Manual Tests

-   Different resume formats
-   Poor quality PDFs
-   Missing sections
-   Unsupported websites
-   LLM enabled
-   LLM disabled

------------------------------------------------------------------------

# 19. Project Structure

    resume-match-extension/

    extension/
    popup/
    content/
    background/
    options/

    core/
    resume/
    extractor/
    scoring/
    llm/
    providers/
    storage/

    docs/
    README.md
    DESIGN.md

------------------------------------------------------------------------

# 20. MVP Definition

A successful MVP should allow a user to:

1.  Upload a resume once.
2.  Store it locally.
3.  Open a supported job page.
4.  Automatically extract the JD.
5.  Instantly compute explainable scores.
6.  Optionally enhance the analysis using the user's preferred LLM
    provider.
7.  Operate without any backend infrastructure.

This document serves as the Single Source of Truth (SSOT) for the
project. Any new feature should be evaluated against this design before
implementation.
