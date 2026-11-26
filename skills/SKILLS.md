# AI Presales Agent — Skills Architecture

## 1. Purpose

This document defines the skills, responsibilities, inputs, outputs, tools and execution rules of the AI Presales & Solution Architect Agent.

The system uses a hybrid architecture combining:
- LLM-powered reasoning for understanding and generating technical content.
- Deterministic Python services for calculations, parsing and validation.
- Retrieval-Augmented Generation (RAG) for evidence-based technical knowledge.
- LangGraph for workflow orchestration.

A skill represents a specific capability of the system. A skill does not necessarily require an autonomous AI agent.

## 2. Skills Overview

| ID | Skill | Primary Responsibility | Execution Type |
|---|---|---|---|
| S01 | Document Processing | Extract content from RFPs, PDFs and Excel files | Python |
| S02 | Requirement Analysis | Understand and structure customer requirements | LLM + Python |
| S03 | Clarification | Identify missing and ambiguous requirements | Rules + LLM |
| S04 | Knowledge Retrieval | Retrieve relevant technical documentation | Search + RAG |
| S05 | Technology Selection | Recommend suitable technologies and OEM products | Rules + LLM |
| S06 | Solution Architecture | Generate HLD and LLD drafts | LLM + Templates |
| S07 | Infrastructure Sizing | Calculate infrastructure requirements | Python |
| S08 | BOM Generation | Prepare preliminary Bills of Materials | Python + Catalog |
| S09 | Proposal Generation | Generate technical proposals and SOWs | LLM + Templates |

## 3. Individual Skill Specifications

### S01 — Document Processing

**Purpose:** Process customer-provided documents and extract usable content.

**Supported inputs:**
- PDF
- DOCX
- XLSX
- CSV
- Other approved document formats

**Responsibilities:**
1. Validate uploaded files and file types.
2. Extract text, tables and metadata.
3. Preserve document structure where possible.
4. Identify pages, sheets, sections and table locations.
5. Normalize extracted content.
6. Divide suitable content into retrieval chunks.
7. Record document-processing errors.

**Tools:**
- Python
- PyMuPDF or another validated PDF parser
- python-docx
- openpyxl
- Pydantic

**Output:**
- Extracted text
- Tables
- Document metadata
- Source locations
- Processing status

**Important rule:** Preserve source references so generated requirements can be traced back to the original document.

### S02 — Requirement Analysis

**Purpose:** Understand customer requirements and convert them into structured technical specifications.

**Responsibilities:**
1. Identify business objectives.
2. Extract technical requirements.
3. Identify infrastructure requirements.
4. Identify software and platform requirements.
5. Extract quantities, capacities and constraints.
6. Identify explicit and implicit assumptions.
7. Classify requirements by category.

**Execution:**
- LLM for semantic understanding.
- Pydantic for structured output validation.
- Python for normalization and consistency checks.

**Output fields:**
- Requirement ID
- Requirement description
- Category
- Quantity and unit
- Priority
- Mandatory or optional
- Source document
- Source page or sheet
- Confidence
- Assumptions

**Important rule:** Never convert an assumption into a confirmed customer requirement.

### S03 — Clarification

**Purpose:** Identify missing, incomplete, conflicting and ambiguous requirements.

**Responsibilities:**
1. Compare extracted requirements against domain-specific checklists.
2. Identify missing technical information.
3. Detect conflicting specifications.
4. Generate relevant clarification questions.
5. Prioritize questions based on technical impact.

**Execution:**
- Deterministic rules for known mandatory fields.
- LLM for contextual question generation.
- Python for deduplication and prioritization.

**Output:**
- Missing information
- Conflicting requirements
- Clarification questions
- Reason each question is necessary
- Priority

**Important rule:** Do not invent customer answers. Unresolved questions must remain unresolved.

### S04 — Knowledge Retrieval

**Purpose:** Retrieve relevant technical information from approved knowledge sources.

**Potential knowledge sources:**
- Internal technical documentation
- OEM datasheets
- Product documentation
- Architecture reference documents
- Approved solution guides
- Technical SOPs

**Responsibilities:**
1. Convert documents into searchable chunks.
2. Generate embeddings.
3. Index content for retrieval.
4. Search using lexical and semantic methods.
5. Combine search results.
6. Rerank candidates when beneficial.
7. Return source references and relevant content.

**Initial retrieval strategy: Hybrid Search**

- BM25: Exact terms, product model numbers, SKUs and technical identifiers.
- Dense vector retrieval: Semantic similarity and paraphrased queries.
- Reciprocal Rank Fusion (RRF): Combine ranked results.
- Optional reranker: Improve the ordering of retrieved passages.

**Output:**
- Retrieved passages
- Document identifiers
- Source locations
- Retrieval scores or ranks
- Source metadata

**Important rule:** Retrieved evidence must be distinguishable from model-generated explanations.

### S05 — Technology Selection

**Purpose:** Recommend technologies and OEM products based on customer requirements.

**Responsibilities:**
1. Identify relevant technical requirements.
2. Retrieve compatible technology options.
3. Compare supported specifications.
4. Evaluate compatibility and constraints.
5. Rank suitable alternatives.
6. Explain recommendation reasoning.
7. Identify missing product information.

**Potential categories:**
- Servers
- Storage
- Networking
- Virtualization
- Backup and disaster recovery
- Cloud infrastructure
- GPUs and AI infrastructure

**Execution:**
- Approved product catalog for authoritative product data.
- Python rules for filtering and compatibility checks.
- LLM for explanation and comparison.

**Output:**
- Recommended technology
- Product or model identifier
- Supporting specifications
- Requirement mapping
- Compatibility evidence
- Alternatives
- Limitations
- Source references

**Important rule:** Never fabricate OEM products, SKUs, prices, availability or compatibility. If approved catalog information is unavailable, state that the recommendation requires validation.

### S06 — Solution Architecture

**Purpose:** Generate technical solution architecture based on validated requirements and evidence.

**Responsibilities:**
1. Understand the customer environment.
2. Map requirements to solution components.
3. Identify architecture dependencies.
4. Generate a High-Level Design (HLD).
5. Generate a Low-Level Design (LLD).
6. Identify risks, assumptions and limitations.
7. Explain component interactions.

**Execution:**
- LLM for architecture reasoning and drafting.
- Retrieval for technical evidence.
- Validated templates for consistent output.
- Python validation for required architecture fields.

**Output:**
- Architecture overview
- Component descriptions
- Data flow
- Network considerations
- Security considerations
- Dependencies
- Assumptions
- Risks

**Important rule:** Architecture drafts must be reviewed by a solution architect before customer delivery.

### S07 — Infrastructure Sizing

**Purpose:** Calculate infrastructure requirements using explicit technical assumptions and validated formulas.

**Potential calculations:**
- Compute requirements
- CPU and memory requirements
- Storage capacity
- Backup repository capacity
- Network bandwidth
- Proxy sizing
- GPU memory requirements where applicable

**Execution:**
- Deterministic Python calculation engine.
- Validated domain-specific formulas.
- LLM may explain results but must not replace calculations.

**Output:**
- Input parameters
- Formulas used
- Calculation results
- Assumptions
- Safety margins
- Sizing limitations

**Important rule:** Never produce sizing recommendations without recording the input assumptions and calculation method.

### S08 — BOM Generation

**Purpose:** Prepare a preliminary Bill of Materials from an approved solution design.

**Responsibilities:**
1. Identify required solution components.
2. Map components to approved catalog items.
3. Calculate quantities.
4. Identify optional components.
5. Identify licensing requirements.
6. Flag unavailable pricing or specifications.

**Execution:**
- Python for quantities and arithmetic.
- Approved catalog for product data.
- LLM for explanatory descriptions.

**Output:**
- Item number
- Product name
- SKU or model
- Description
- Quantity
- Unit
- Pricing status
- Source
- Notes

**Important rule:** The BOM is preliminary until reviewed and approved. Never invent prices or SKUs.

### S09 — Proposal Generation

**Purpose:** Generate a technical proposal and Statement of Work using validated information.

**Responsibilities:**
1. Collect validated requirements.
2. Include the approved architecture.
3. Include infrastructure sizing.
4. Include preliminary BOM information.
5. Document assumptions and exclusions.
6. Define implementation scope.
7. Generate deliverables and acceptance criteria.
8. Prepare the final proposal draft.

**Execution:**
- LLM for document generation.
- Templates for consistent formatting.
- Python for data validation and document generation.

**Output:**
- Executive summary
- Customer requirements
- Proposed solution
- Architecture
- Bill of Materials
- Implementation scope
- Deliverables
- Assumptions
- Exclusions
- Risks
- Acceptance criteria

**Important rule:** Customer-facing documents require human approval.

## 4. Common Skill Execution Contract

Every skill should follow a consistent interface.

### Input
- Execution ID
- Organization ID
- User ID
- Project ID, when applicable
- Input data
- Source references
- Execution context

### Output
- Execution status
- Structured result
- Source references
- Assumptions
- Validation errors
- Warnings
- Execution metadata

Use Pydantic schemas to validate inputs and outputs.

## 5. Workflow Orchestration

LangGraph coordinates the skills.

Initial workflow:

1. Customer uploads documents.
2. Document Processing extracts content.
3. Requirement Analysis creates structured requirements.
4. Clarification identifies missing information.
5. Human reviews requirements and clarification questions.
6. Knowledge Retrieval searches approved documentation.
7. Technology Selection identifies suitable components.
8. Infrastructure Sizing calculates requirements.
9. Solution Architecture generates HLD and LLD drafts.
10. BOM Generation prepares the preliminary BOM.
11. Proposal Generation creates proposal and SOW drafts.
12. Human reviews and approves final deliverables.

The workflow must support conditional execution, retries, state persistence and human approval.

## 6. Engineering Principles

1. Prefer deterministic code for calculations and repeatable operations.
2. Use LLMs where semantic understanding and reasoning are required.
3. Ground recommendations in approved sources.
4. Validate structured LLM outputs.
5. Preserve source traceability.
6. Record assumptions and unresolved questions.
7. Avoid unnecessary autonomous agents.
8. Apply role-based and resource-level authorization.
9. Log errors and important workflow events.
10. Require human approval for customer-facing deliverables.

## 7. Implementation Status

All skills are currently design specifications, not implemented services.

| Skill | Design | Implementation |
|---|---|---|
| Document Processing | Defined | Pending |
| Requirement Analysis | Defined | Pending |
| Clarification | Defined | Pending |
| Knowledge Retrieval | Defined | Pending |
| Technology Selection | Defined | Pending |
| Solution Architecture | Defined | Pending |
| Infrastructure Sizing | Defined | Pending |
| BOM Generation | Defined | Pending |
| Proposal Generation | Defined | Pending |

## 8. Future Improvements

- Add domain-specific skill configurations.
- Add evaluation datasets for requirement extraction and retrieval.
- Benchmark retrieval algorithms.
- Add confidence and evidence-quality evaluation.
- Add human feedback and approval tracking.
- Add workflow observability and performance metrics.
