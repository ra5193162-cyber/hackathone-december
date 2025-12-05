---

description: "Task list for Master Orchestrator Agent for AI/Spec-Driven Book + Integrated RAG Chatbot"
---

# Tasks: Master Orchestrator Agent for AI/Spec-Driven Book + Integrated RAG Chatbot

**Input**: Design documents from `/specs/001-book-orchestrator/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: The feature specification does not explicitly request TDD, so tests are included as part of implementation.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Web app**: `backend/src/`, `frontend/src/`, `orchestrator/src/`
- Paths below follow the "Web application" structure defined in `plan.md`

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create orchestrator, backend, frontend project directories
- [ ] T002 Set up Python environment and install Claude Code SDK, FastAPI dependencies in `orchestrator/` and `backend/`
- [ ] T003 Set up Node.js environment and install Docusaurus, React dependencies in `frontend/`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T004 Define `BaseAgent` interface in `orchestrator/src/agents/base_agent.py`
- [ ] T005 [P] Implement basic inter-agent communication utilities in `orchestrator/src/utils/communication.py`
- [ ] T006 Create initial `orchestrator/src/main.py` entry point with basic agent manager
- [ ] T007 Set up `pytest` in `orchestrator/tests/` and `backend/tests/`
- [ ] T008 Set up Docusaurus testing in `frontend/tests/`

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Orchestrate Book Project Creation (Priority: P1) 🎯 MVP

**Goal**: The master orchestrator agent automatically creates and manages sub-agents for building a Docusaurus-based AI/Spec-driven book with an integrated RAG chatbot, so a technical author can efficiently produce high-quality technical documentation.

**Independent Test**: Initiate the master orchestrator and verify that all sub-agent profiles are created and receive actionable initial tasks.

### Implementation for User Story 1

- [ ] T009 [P] [US1] Create `LayoutAgent` definition in `orchestrator/src/agents/layout_agent.py`
- [ ] T010 [P] [US1] Create `BookWriterAgent` definition in `orchestrator/src/agents/book_writer_agent.py`
- [ ] T011 [P] [US1] Create `SpecAgent` definition in `orchestrator/src/agents/spec_agent.py`
- [ ] T012 [P] [US1] Create `RAGBackendAgent` definition in `orchestrator/src/agents/rag_backend_agent.py`
- [ ] T013 [P] [US1] Create `FrontendAgent` definition in `orchestrator/src/agents/frontend_agent.py`
- [ ] T014 [P] [US1] Create `DeploymentAgent` definition in `orchestrator/src/agents/deployment_agent.py`
- [ ] T015 [US1] Implement sub-agent instantiation logic in `orchestrator/src/main.py`
- [ ] T016 [US1] Implement task assignment logic in `orchestrator/src/tasks/task_manager.py`
- [ ] T017 [US1] Integrate task assignment into `orchestrator/src/main.py`
- [ ] T018 [P] [US1] Write unit tests for sub-agent instantiation in `orchestrator/tests/unit/test_agent_creation.py`
- [ ] T019 [P] [US1] Write unit tests for task assignment in `orchestrator/tests/unit/test_task_assignment.py`

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - Unified Project Output (Priority: P1)

**Goal**: The master orchestrator reviews, validates, and merges the output from various sub-agents into a unified book project, so that a complete, cohesive, and deployable Docusaurus site is produced.

**Independent Test**: Run the orchestrator with mock sub-agent outputs and verify a deployable Docusaurus project with integrated RAG chatbot is produced, demonstrating correct output collection, validation, and merging.

### Implementation for User Story 2

- [ ] T020 [P] [US2] Implement output collection mechanism in `orchestrator/src/tasks/output_collector.py`
- [ ] T021 [P] [US2] Develop validation logic for Docusaurus structure (LayoutAgent) in `orchestrator/src/validation/layout_validator.py`
- [ ] T022 [P] [US2] Develop validation logic for book content (BookWriterAgent) in `orchestrator/src/validation/content_validator.py`
- [ ] T023 [P] [US2] Develop validation logic for Spec-Kit Plus YAMLs (SpecAgent) in `orchestrator/src/validation/spec_validator.py`
- [ ] T024 [P] [US2] Develop validation logic for backend API contracts (RAGBackendAgent) in `orchestrator/src/validation/backend_validator.py`
- [ ] T025 [P] [US2] Develop validation logic for frontend components (FrontendAgent) in `orchestrator/src/validation/frontend_validator.py`
- [ ] T026 [P] [US2] Develop validation logic for CI/CD workflow (DeploymentAgent) in `orchestrator/src/validation/deployment_validator.py`
- [ ] T027 [US2] Integrate validation components into `orchestrator/src/main.py`
- [ ] T028 [P] [US2] Implement merging logic for Docusaurus structure and content in `orchestrator/src/merger/docusaurus_merger.py`
- [ ] T029 [P] [US2] Implement merging logic for RAG chatbot components into frontend in `orchestrator/src/merger/rag_frontend_merger.py`
- [ ] T030 [P] [US2] Implement CI/CD workflow file generation/update in `orchestrator/src/merger/github_actions_merger.py`
- [ ] T031 [US2] Integrate merging components into `orchestrator/src/main.py`
- [ ] T032 [P] [US2] Write integration tests for output collection and validation in `orchestrator/tests/integration/test_output_validation.py`
- [ ] T033 [P] [US2] Write integration tests for merging process and final output in `orchestrator/tests/integration/test_project_merge.py`

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T034 Implement robust error handling and logging across `orchestrator/src/`
- [ ] T035 Refine user clarification mechanism in `orchestrator/src/main.py`
- [ ] T036 Document orchestrator's usage and agent interfaces in `docs/`
- [ ] T037 Perform end-to-end testing with mock sub-agent outputs

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P1)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable

### Within Each User Story

- Tests (if included) MUST be written and FAIL before implementation
- Models before services
- Services before endpoints
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all parallel tasks for User Story 1 together:
Task: "Create LayoutAgent definition in orchestrator/src/agents/layout_agent.py"
Task: "Create BookWriterAgent definition in orchestrator/src/agents/book_writer_agent.py"
Task: "Create SpecAgent definition in orchestrator/src/agents/spec_agent.py"
Task: "Create RAGBackendAgent definition in orchestrator/src/agents/rag_backend_agent.py"
Task: "Create FrontendAgent definition in orchestrator/src/agents/frontend_agent.py"
Task: "Create DeploymentAgent definition in orchestrator/src/agents/deployment_agent.py"
Task: "Write unit tests for sub-agent instantiation in orchestrator/tests/unit/test_agent_creation.py"
Task: "Write unit tests for task assignment in orchestrator/tests/unit/test_task_assignment.py"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
