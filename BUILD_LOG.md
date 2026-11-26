
# Project Build Log — AI Presales & Solution Architect Agent

## 1. Project Information

- **Project:** AI Presales & Solution Architect Agent
- **Status:** Initial development
- **Repository:** https://github.com/Aishwarya-V5/presales-agent
- **Development environment:** Windows 11 Pro, VS Code
- **Python version:** 3.12.10

## 2. Project Objective

Build an AI-powered presales assistant that can:

- Process customer RFPs, BOQs, PDFs and Excel files.
- Extract and structure technical requirements.
- Identify missing information and generate clarification questions.
- Retrieve relevant technical documentation.
- Recommend suitable technologies and OEM products using approved sources.
- Generate HLD and LLD drafts.
- Prepare preliminary Bills of Materials (BOMs).
- Generate technical proposals and Statements of Work (SOWs).

All customer-facing technical recommendations must be reviewable by a human.

## 3. Initial Technology Decisions

| Component | Selected technology | Status |
|---|---|---|
| Programming language | Python 3.12 | Selected |
| Backend API | FastAPI | Selected |
| Frontend | Streamlit | Initial choice |
| Database | PostgreSQL | Selected |
| Vector search | pgvector | Selected |
| ORM | SQLAlchemy | Selected |
| Database migrations | Alembic | Selected |
| Agent orchestration | LangGraph | Selected |
| LLM integrations | LangChain | Initial choice |
| Version control | Git and GitHub | Configured |
| Containerization | Docker | Installed |

These choices will be validated through implementation and benchmarking.

## 4. Architecture Decisions

- Separate frontend and backend responsibilities.
- Use PostgreSQL for application data and chat history.
- Use pgvector for dense vector retrieval.
- Store uploaded documents in object storage rather than directly inside database rows.
- Implement hybrid retrieval using lexical and semantic search.
- Use deterministic Python services for infrastructure sizing and BOM calculations.
- Use structured outputs and validation for AI-generated requirements.
- Require human approval before final customer-facing deliverables.

## 5. Authentication and Chat Requirements

- Support self-registration and administrator-created accounts.
- Support private and explicitly shared conversations.
- Support independent chats and project-based conversations.
- Implement role-based access control.
- Keep private conversations inaccessible to other project members unless explicitly shared.

## 6. Development Environment

| Tool | Version / Configuration |
|---|---|
| Operating system | Windows 11 Pro |
| Python | 3.12.10 |
| Git | 2.55.0 |
| Docker | 29.9.3 |
| VS Code | 1.148.0 |
| Virtual environment | .venv |
| Repository branch | main |

## 7. Implementation Progress

### Milestone 0 — Development Setup

- [x] Created project directory.
- [x] Created Python virtual environment.
- [x] Initialized Git repository.
- [x] Created README.md.
- [x] Connected GitHub remote.
- [x] Pushed initial commit.
- [x] Created .gitignore.

### Milestone 1 — Backend Foundation

- [ ] Configure Python dependencies.
- [ ] Create FastAPI application.
- [ ] Implement health-check endpoint.
- [ ] Add application configuration.
- [ ] Add automated tests.
- [ ] Verify local execution.

### Milestone 2 — Database Foundation

- [ ] Configure PostgreSQL.
- [ ] Enable pgvector.
- [ ] Integrate SQLAlchemy.
- [ ] Configure Alembic.
- [ ] Create initial database schema.

### Future Milestones

- Authentication and authorization.
- Project and chat management.
- Document ingestion and parsing.
- Embeddings and hybrid retrieval.
- AI skills and LangGraph workflows.
- Requirement analysis and clarification.
- Solution architecture generation.
- Infrastructure sizing and BOM generation.
- Proposal and SOW generation.
- Testing, security and deployment.

## 8. Pending Decisions and Dependencies

- Confirm approved LLM provider and deployment approach.
- Confirm availability of company product catalogs and OEM datasheets.
- Confirm approved customer RFP and BOQ sample documents.
- Confirm initial solution domains.
- Benchmark embedding models and retrieval strategies.
- Validate infrastructure requirements with actual workloads.

## 9. Engineering Experiments

Record each experiment with:

- Objective and hypothesis.
- Dataset or test inputs.
- Algorithm or technology evaluated.
- Configuration and parameters.
- Evaluation metrics.
- Results and observations.
- Decision and reasoning.

## 10. Development Rules

- Record significant architecture changes.
- Benchmark competing algorithms before final selection.
- Never invent OEM products, SKUs, prices or compatibility information.
- Validate LLM outputs using schemas and deterministic checks.
- Never commit secrets or confidential customer documents.
- Write tests for critical business logic.
- Update this log after every meaningful milestone.
