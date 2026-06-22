# 🏥 DV Medical Pre-Authorization Agent

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-ADK-4285F4.svg)](https://github.com/google/adk-python)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

**Author:** Don Vak | **Built with:** Google ADK

An intelligent multi-agent system that automates medical pre-authorization workflows. Processes patient requests from document submission through information extraction, policy analysis, and final decision reporting.

> Based on Google's [adk-samples/medical-pre-authorization](https://github.com/google/adk-samples/tree/main/python/agents/medical-pre-authorization), extended and personalized by Don Vak for portfolio demonstration.

## Architecture

```
Patient Request
      │
      ▼
┌──────────────────────────────────────────────┐
│           Root Insurance Agent                │
│    (Orchestrates the workflow)                │
└──────────┬───────────────────────┬──────────┘
           │                       │
           ▼                       ▼
┌──────────────────┐   ┌──────────────────────┐
│ Info Extractor   │   │   Data Analyst        │
│ Sub-Agent        │──►│   Sub-Agent           │
│                  │   │                      │
│ • Extract        │   │ • Analyze coverage    │
│   treatment name │   │ • Check eligibility   │
│ • Parse medical  │   │ • Decide Pass/Reject  │
│   records        │   │ • Generate PDF report │
│ • Parse policy   │   │ • Upload to Cloud     │
│   documents      │   │   Storage             │
└──────────────────┘   └──────────────────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │  Decision Report     │
                    │  (PDF in Cloud       │
                    │   Storage)           │
                    └──────────────────────┘
```

## Workflow

1. **Request Initiation**: Patient submits a pre-authorization request with medical records and insurance details
2. **Information Extraction**: Sub-agent parses documents to extract treatment name, diagnoses, and policy coverage
3. **Analysis & Decision**: Data analyst sub-agent evaluates medical necessity against policy criteria
4. **Report Generation**: PDF report is created with the decision (Pass/Reject) and justification
5. **Cloud Storage**: Report is uploaded to Cloud Storage for patient access

## What This Demonstrates

| Skill | How It's Shown |
|---|---|
| **Healthcare AI Application** | Real-world medical domain — pre-authorization automation |
| **Document Processing** | PDF parsing with pdfplumber + pymupdf for medical records |
| **Multi-Agent Orchestration** | Root agent delegates to specialized sub-agents |
| **Report Generation** | Dynamic PDF creation with reportlab |
| **Cloud Integration** | Google Cloud Storage for artifact persistence |
| **Decision Logic** | Eligibility criteria evaluation against policy rules |

## Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- Google Cloud project with Vertex AI and Cloud Storage enabled

## Setup

```bash
git clone https://github.com/Don-vak/adk-medical-pre-auth.git
cd adk-medical-pre-auth
uv sync
```

### Configure Environment

```bash
export GOOGLE_GENAI_USE_VERTEXAI=true
export GOOGLE_CLOUD_PROJECT=<your-project-id>
export GOOGLE_CLOUD_LOCATION=us-central1
export GOOGLE_CLOUD_STORAGE_BUCKET=<your-bucket-for-artifacts>
export REPORT_STORAGE_BUCKET=<your-bucket-for-reports>
```

## Run Locally

```bash
uv run adk run dv_medical_pre_auth
```

Or with web UI:

```bash
uv run adk web
```

Select **dv_medical_pre_auth** in the dropdown. Try this prompt:

```
I want to submit a pre-authorization request for cataract surgery.
```

## Run Tests

```bash
uv sync --group dev
uv run pytest tests
uv run pytest eval
```

## Portfolio Notes

This agent demonstrates my ability to build **industry-specific AI solutions**:

- **Domain expertise**: Healthcare pre-authorization is a complex regulatory process
- **Document intelligence**: PDF parsing with multiple extraction strategies
- **Structured decision-making**: Medical necessity evaluation with clear audit trail
- **Production-ready**: Cloud storage integration, proper error handling, deployment scripts

What I'd extend in production:
- Integration with EHR systems (Epic, Cerner) for direct record access
- Multi-language support for patient documents
- Appeal workflow for rejected pre-auth requests
- Provider portal for submitting supporting documentation

## License

Apache 2.0 — See [LICENSE](LICENSE). Original sample by Google LLC, customized by Don Vak.
