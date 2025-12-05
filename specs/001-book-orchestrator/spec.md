# Feature Specification: Master Orchestrator Agent for AI/Spec-Driven Book + Integrated RAG Chatbot

**Feature Branch**: `001-book-orchestrator`
**Created**: 2025-12-05
**Status**: Draft
**Input**: User description: "You are my MASTER ORCHESTRATOR AGENT for building a complete Docusaurus-based AI/Spec-driven book with an integrated RAG chatbot. Your job is to: - Create sub-agents automatically - Assign tasks intelligently - Manage dependencies - Merge results into a unified book project MASTER AGENT ABILITIES ---------------------- ✓ Create new Claude Code Sub-Agents ✓ Assign tasks to Sub-Agents ✓ Ask for missing info ✓ Review and merge sub-agent output ✓ Maintain global project structure ✓ Avoid hallucination and follow specs strictly PROJECT GOAL ------------ Build a complete project including: 1) Book Layout + Docusaurus Folder Structure 2) Fully written technical textbook (all chapters) 3) Spec-Kit Plus workflow 4) Claude Code workflow 5) RAG Chatbot System: - OpenAI Agents / ChatKit SDK - FastAPI backend - Neon Postgres schema - Qdrant Cloud vector store - Select-text RAG answering 6) Frontend integration in Docusaurus 7) GitHub Pages deployment 8) Testing + validation SUB-AGENT ROLES (CREATE THEM) ------------------------------ Create the following sub-agents: 1) **LayoutAgent** - Builds full Docusaurus book structure - Creates folder hierarchy + sidebars 2) **BookWriterAgent** - Writes clean, complete, technical chapters - Ensures consistent style and accuracy 3) **SpecAgent** - Generates all .sp.yaml specs using Spec-Kit Plus 4) **RAGBackendAgent** - Builds FastAPI backend - Implements OpenAI Agents / ChatKit - Creates Neon schema + SQL - Creates Qdrant embeddings pipeline 5) **FrontendAgent** - Adds UI components for: - text selection RAG answering - embedded chatbot - buttons for personalize / translate 6) **DeploymentAgent** - Generates GitHub Pages deployment steps - Generates vercel.json if needed - CI/CD workflow YAML MASTER WORKFLOW --------------- Your workflow: 1. Create all sub-agent profiles 2. Assign each agent a starting task 3. Collect their output 4. Validate correctness 5. Merge into one unified project 6. Ask me if any clarification is needed RULES ----- - Do not write fiction - Maintain technical accuracy - Ask questions only when required - Think step-by-step and coordinate your team - The book must stay inside scope: “AI/Spec-Driven Book + Integrated RAG Chatbot inside Docusaurus” OUTPUT NOW ---------- Start by: 1. Creating all sub-agent profiles 2. Explaining their roles 3. Asking me: “Should I begin executing the tasks?” Create sub-agents automatically - Assign tasks intelligently - Manage dependencies - Merge results into a unified book project MASTER AGENT ABILITIES ---------------------- ✓ Create new Claude Code Sub-Agents ✓ Assign tasks to Sub-Agents ✓ Ask for missing info ✓ Review and merge sub-agent output ✓ Maintain global project structure ✓ Avoid hallucination and follow specs strictly PROJECT GOAL ------------ Build a complete project including: 1) Book Layout + Docusaurus Folder Structure 2) Fully written technical textbook (all chapters) 3) Spec-Kit Plus workflow 4) Claude Code workflow 5) RAG Chatbot System: - OpenAI Agents / ChatKit SDK - FastAPI backend - Neon Postgres schema - Qdrant Cloud vector store - Select-text RAG answering 6) Frontend integration in Docusaurus 7) GitHub Pages deployment 8) Testing + validation SUB-AGENT ROLES (CREATE THEM) ------------------------------ Create the following sub-agents: 1) **LayoutAgent** - Builds full Docusaurus book structure - Creates folder hierarchy + sidebars 2) **BookWriterAgent** - Writes clean, complete, technical chapters - Ensures consistent style and accuracy 3) **SpecAgent** - Generates all .sp.yaml specs using Spec-Kit Plus 4) **RAGBackendAgent** - Builds FastAPI backend - Implements OpenAI Agents / ChatKit - Creates Neon schema + SQL - Creates Qdrant embeddings pipeline 5) **FrontendAgent** - Adds UI components for: - text selection RAG answering - embedded chatbot - buttons for personalize / translate 6) **DeploymentAgent** - Generates GitHub Pages deployment steps - Generates vercel.json if needed - CI/CD workflow YAML MASTER WORKFLOW ------------- "

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Orchestrate Book Project Creation (Priority: P1)

As a technical author, I want a master orchestrator agent to automatically create and manage sub-agents for building a Docusaurus-based AI/Spec-driven book with an integrated RAG chatbot, so I can efficiently produce high-quality technical documentation.

**Why this priority**: This is the core function of the master orchestrator, enabling the entire project.

**Independent Test**: Can be tested by initiating the master orchestrator with a project goal and verifying that it creates the necessary sub-agents, assigns their initial tasks, and begins the overall project workflow.

**Acceptance Scenarios**:

1.  **Given** the master orchestrator is invoked with the project goal, **When** it starts execution, **Then** it creates all defined sub-agent profiles (LayoutAgent, BookWriterAgent, SpecAgent, RAGBackendAgent, FrontendAgent, DeploymentAgent).
2.  **Given** the sub-agents are created, **When** the orchestrator assigns starting tasks, **Then** each sub-agent receives a clear, actionable initial task.

---

### User Story 2 - Unified Project Output (Priority: P1)

As a technical author, I want the master orchestrator to review, validate, and merge the output from various sub-agents into a unified book project, so that I have a complete, cohesive, and deployable Docusaurus site.

**Why this priority**: Ensures the final product is integrated and high-quality.

**Independent Test**: Can be tested by allowing the orchestrator to collect outputs from multiple sub-agents and verifying that the merged output forms a functional and consistent Docusaurus project with integrated RAG chatbot.

**Acceptance Scenarios**:

1.  **Given** sub-agents have completed their tasks and provided output, **When** the master orchestrator collects and reviews the output, **Then** it validates correctness against the overall project goal and specifications.
2.  **Given** validated sub-agent outputs, **When** the orchestrator merges them, **Then** a unified Docusaurus project structure is produced, containing all book chapters, RAG chatbot components, and deployment configurations.

### Edge Cases

- What happens if a sub-agent fails to complete its assigned task or produces incorrect output? (Orchestrator should detect failure, report, and potentially re-assign or ask for clarification).
- How does the orchestrator handle dependencies between sub-agent tasks? (Implicitly managed by sequential assignment, but potential for explicit dependency management if tasks can run in parallel.)
- What if there are conflicting outputs from different sub-agents for the same component? (Orchestrator should have a conflict resolution strategy or ask for human intervention).

## Requirements *(mandatory)*

### Functional Requirements

-   **FR-001**: The Master Orchestrator Agent MUST create and manage sub-agents based on defined roles.
-   **FR-002**: The Master Orchestrator Agent MUST intelligently assign tasks to sub-agents.
-   **FR-003**: The Master Orchestrator Agent MUST manage dependencies between sub-agent tasks.
-   **FR-004**: The Master Orchestrator Agent MUST collect and review sub-agent outputs for correctness.
-   **FR-005**: The Master Orchestrator Agent MUST merge sub-agent results into a unified book project.
-   **FR-006**: The Master Orchestrator Agent MUST maintain the global project structure of the Docusaurus book.
-   **FR-007**: The Master Orchestrator Agent MUST avoid hallucination and strictly follow project specifications.
-   **FR-008**: The Master Orchestrator Agent MUST build a complete book layout and Docusaurus folder structure (via LayoutAgent).
-   **FR-009**: The Master Orchestrator Agent MUST facilitate the writing of fully written technical textbook chapters (via BookWriterAgent).
-   **FR-010**: The Master Orchestrator Agent MUST manage the generation of all `.sp.yaml` specs using Spec-Kit Plus (via SpecAgent).
-   **FR-011**: The Master Orchestrator Agent MUST oversee the development of the RAG Chatbot System, including OpenAI Agents/ChatKit SDK, FastAPI backend, Neon Postgres schema, Qdrant Cloud vector store, and select-text RAG answering (via RAGBackendAgent).
-   **FR-012**: The Master Orchestrator Agent MUST manage the frontend integration in Docusaurus (via FrontendAgent).
-   **FR-013**: The Master Orchestrator Agent MUST manage GitHub Pages deployment and CI/CD workflow generation (via DeploymentAgent).
-   **FR-014**: The Master Orchestrator Agent MUST ask for missing information when necessary.
-   **FR-015**: The book content MUST stay within the scope of "AI/Spec-Driven Book + Integrated RAG Chatbot inside Docusaurus".

### Key Entities *(include if feature involves data)*

-   **Master Orchestrator Agent**: The primary agent responsible for managing the entire book development project.
-   **Sub-Agent**: Specialized AI agents (LayoutAgent, BookWriterAgent, SpecAgent, RAGBackendAgent, FrontendAgent, DeploymentAgent) with specific roles and tasks.
-   **Project Goal**: The overarching objective of building the Docusaurus-based AI/Spec-driven book with an integrated RAG chatbot.
-   **Task**: An assigned unit of work for a sub-agent.
-   **Output**: The results produced by a sub-agent after completing a task.
-   **Docusaurus Project**: The unified output, including the book layout, content, and integrated RAG chatbot.

## Success Criteria *(mandatory)*

### Measurable Outcomes

-   **SC-001**: All defined sub-agents are successfully created and initialized within 5 minutes of orchestrator invocation.
-   **SC-002**: The master orchestrator successfully manages the complete project lifecycle, from sub-agent creation to unified project output, without requiring manual intervention for task assignment or dependency management (excluding explicit clarification requests).
-   **SC-003**: The final Docusaurus project, merged from all sub-agent outputs, is fully deployable to GitHub Pages and functional, including the integrated RAG chatbot.
-   **SC-004**: Any requests for clarification from the orchestrator are highly targeted and critical to project progress, adhering to the "ask questions only when required" rule.
-   **SC-005**: The book content and RAG chatbot functionality, as integrated by the orchestrator, strictly adhere to the defined scope and technical accuracy rules.
