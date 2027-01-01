# GUP: AI-Assisted SQL Learning

**A research and development project exploring how generative AI agents can support SQL programming education.**

GUP is an AI-assisted SQL learning application designed to support learners as they practise database querying. Its backend combines a web API, an LLM-powered agent workflow, SQL database access, and learning-progress features.

> **Project status:** Research and development prototype. This public portfolio presents the project, its technical direction, and selected capabilities. It does not distribute the complete application source code.

## Research focus

Learning SQL requires students to understand relational data, formulate queries, interpret query results, and diagnose errors. GUP explores the use of generative AI as an interactive learning assistant that can provide contextual support during SQL practice.

The project is concerned with the intersection of:

- Artificial Intelligence in Education
- Programming and SQL education
- Generative AI and AI agents
- Technology-enhanced learning
- Learning progress and analytics

## Project objectives

1. Provide interactive AI-assisted support for SQL learning activities.
2. Enable learners to practise SQL against selected database schemas.
3. Support query generation, hints, and explanations through an AI-agent workflow.
4. Record learning activity and represent progress through quiz and gamification features.
5. Establish a foundation for future evaluation of AI-supported SQL learning.

## System overview

```text
                 Learner
                    |
                    v
          Frontend application
                    |
             HTTP API / SSE
                    |
                    v
             FastAPI backend
             /      |       \
            /       |        \
     AI agent    SQL tools   Learning
       |            |        progress
       v            v           |
  OpenAI model   SQLite DB      |
       |            |           |
       +------ feedback --------+
                    |
                    v
             Learner response
```

The backend implementation uses FastAPI and integrates LangChain/LangGraph with an OpenAI model. SQLite databases provide practice data for SQL-related activities. Authentication and learning-progress modules are also included.

## Selected capabilities

| Capability | Description |
|---|---|
| AI-assisted SQL learning | Agent-based support for interactive SQL learning workflows |
| Hints and explanations | Assistance modes intended to help learners understand SQL tasks |
| SQL playground | Controlled SQL query execution against practice databases |
| Query generation | AI-supported generation of SQL queries from instructions |
| Schema access | Database schema inspection to provide context for SQL tasks |
| Learning progress | Quiz activity, progress summaries, XP, levels, and streak-related logic |
| Streaming responses | Server-Sent Events (SSE) support for streamed interactions |

Capabilities listed here describe the current codebase and should not be interpreted as evidence of educational effectiveness. Their usability and learning impact require systematic evaluation.

## Technology stack

- **Backend API:** FastAPI
- **Programming language:** Python
- **Agent orchestration:** LangChain and LangGraph
- **Language model integration:** OpenAI
- **Practice databases:** SQLite
- **Authentication:** JWT-based authentication and password hashing
- **API interaction:** HTTP and Server-Sent Events (SSE)

The frontend technology and its integration details will be documented after the corresponding frontend implementation has been reviewed.

## Research opportunities

The current prototype provides a basis for further research in several directions:

### 1. Pedagogically grounded AI feedback
Investigate whether AI feedback can help learners identify SQL misconceptions, understand query errors, and develop more effective problem-solving strategies.

### 2. Adaptive SQL learning
Explore how learner activity and demonstrated performance can inform recommendations for subsequent exercises and learning materials.

### 3. Explainable learning analytics
Develop interpretable representations of learner progress, recurring errors, and areas requiring additional practice.

### 4. Evaluation of AI-generated SQL assistance
Evaluate generated SQL and explanations using appropriate measures, such as execution correctness, schema validity, explanation quality, and expert or learner assessment.

These are prospective research directions, not claims that the current prototype already implements or validates all of these capabilities.

## Evaluation plan

A future empirical evaluation may examine:

- **SQL correctness:** whether generated queries satisfy task requirements.
- **Execution success:** whether queries execute against the intended database.
- **Explanation quality:** correctness, clarity, and pedagogical usefulness of AI explanations.
- **Learning outcomes:** changes in learners' SQL knowledge and problem-solving performance.
- **Learner experience:** perceived usefulness, usability, and trust.
- **System performance:** response latency, reliability, and API cost.

Evaluation instruments, datasets, participant information, and results will be added only when they are available and approved for public release.

## Responsible use, privacy, and security

This project is a research prototype. Before deployment with real learners, the system requires security and privacy review, including:

- Secure handling of API credentials and authentication secrets.
- Appropriate access control and protection of learner records.
- Review of SQL execution isolation and resource limits.
- Rate limiting and monitoring of model usage.
- Clear data-retention and deletion policies.
- Compliance with applicable institutional and personal-data requirements.

No API keys, passwords, private learner records, or production database contents should be published in this portfolio.

## Demonstration

Screenshots, a demonstration video, and a public demo link can be added here after they have been prepared and reviewed.

- **Demo video:** To be added
- **Application screenshots:** To be added
- **Public demo:** To be added

## Source code availability

The complete source code is maintained separately in a private repository during development. Access may be considered for research collaboration, subject to project ownership, institutional requirements, third-party dependencies, and dataset licensing.

## Project information

- **Project name:** GUP — AI-Assisted SQL Learning
- **Project area:** AI in Education / SQL Programming Education
- **Project type:** Research and development prototype
- **Primary implementation:** Python-based backend with an AI-agent workflow

## Citation and collaboration

If you are interested in discussing research collaboration, evaluation, or further development of AI-supported SQL programming education, please contact the project maintainer.

**Maintainer:** Ni Wayan Wardani  
**Affiliation:** Institut Bisnis dan Teknologi Indonesia  
**Email:** niwayan.wardani@instiki.ac.id  
**ORCID:** https://orcid.org/0009-0004-8030-7551 
**Google Scholar:** (https://scholar.google.com/citations?user=qFSseDkAAAAJ&hl=en&oi=ao) 
**LinkedIn:** www.linkedin.com/in/ni-wayan-wardani
**Website:** kala.id


---

*This portfolio describes the project at its current documented development stage. Features, research claims, affiliations, and evaluation results should be updated as the system and research progress.*
