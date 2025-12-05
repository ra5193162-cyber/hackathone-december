<!--
Sync Impact Report:
Version change: N/A --> 0.1.0
Modified principles:
- [PRINCIPLE_1_NAME] -> I. Spec-Driven Development (SDD)
- [PRINCIPLE_2_NAME] -> II. Content as Code
- [PRINCIPLE_3_NAME] -> III. Automated Publishing
- [PRINCIPLE_4_NAME] -> IV. AI Collaboration
- [PRINCIPLE_5_NAME] -> V. Modularity and Reusability
Added sections:
- Technology Stack
- Development Workflow
Removed sections: None
Templates requiring updates:
- .specify/templates/plan-template.md: ⚠ pending
- .specify/templates/spec-template.md: ⚠ pending
- .specify/templates/tasks-template.md: ⚠ pending
- .specify/templates/commands/*.md: ⚠ pending
Follow-up TODOs: None
-->
# AI Spec-Driven Book Creation Constitution

## Core Principles

### I. Spec-Driven Development (SDD)
All book content creation and related technical development MUST follow a spec-driven approach using SpecKit Plus. Specifications will define content structure, technical requirements, and acceptance criteria.

### II. Content as Code
Book content MUST be treated as code, managed within a Git-based version control system (GitHub). Content MUST be written in Markdown and adhere to defined formatting and styling guidelines. All changes MUST be tracked via commits and pull requests.

### III. Automated Publishing
The Docusaurus book site MUST be automatically built and deployed to GitHub Pages upon approved content changes in the main branch. The CI/CD pipeline MUST ensure content integrity and site functionality before deployment.

### IV. AI Collaboration
Claude Code MUST be utilized as an AI assistant throughout the book creation process. This includes assistance with content generation, editing, technical task execution, and adherence to project specifications.

### V. Modularity and Reusability
Book content and Docusaurus components SHOULD be designed for modularity and reusability. Common sections, code examples, and UI elements SHOULD be structured to minimize duplication and promote consistency.

### VI. Versioning
Book content and the Docusaurus site will follow semantic versioning. Major versions indicate significant structural or content changes, minor versions for new features or substantial content additions, and patch versions for bug fixes or minor content updates.

## Technology Stack

This project will utilize Docusaurus for static site generation, GitHub Pages for hosting, SpecKit Plus for specification management, and Claude Code as the primary AI development assistant.

## Development Workflow

Content creation and development will follow a structured workflow:
1.  **Specification**: Define content and feature requirements using SpecKit Plus.
2.  **Content Creation/Development**: Draft content or implement features.
3.  **Review**: Peer review and AI review (via Claude Code) of content and code.
4.  **Build**: Automated Docusaurus site build and preview generation.
5.  **Deployment**: Automated deployment to GitHub Pages upon successful review and build.

## Governance

This Constitution supersedes all other project practices and documentation. Amendments to this Constitution require a formal proposal, team consensus, and documentation of the changes. All development and content contributions MUST comply with these principles.

**Version**: 0.1.0 | **Ratified**: 2025-12-05 | **Last Amended**: 2025-12-05
