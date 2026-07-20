# Claude Certification Preparation

Personal study repo for Anthropic's Claude certification exams (Associate, Architect, and Developer tracks) plus supplementary AI Fluency / Claude 101 course material.

## Folders

In each Cert-specific folder, there is the official Anthropic PDF study guide and related study materials (archived original markdown guide + a `README.md` with domain weights and a file index).

### `_Certified_General_Core/`
Topic files with content **shared across certification exams** (model selection, prompting fundamentals, context window management, output reliability/hallucinations, governance & responsible AI, Claude Code basics, tools/MCP basics, agent & workflow patterns). Check here first before looking in a specific cert folder — if a topic isn't in the cert folder, it's here.

### `Certified_Architect_Foundations_CCAR-F/`
Agentic orchestration & sessions, tool/MCP design (advanced), Claude Code CI & advanced config, structured output & Batch API, context reliability & escalation design.

### `Certified_Architect_Professional_CCAR-P/`
Solution design & business alignment, prompt caching & context optimization, integration/RAG & protocol selection, evaluation/testing & RAG debugging, regulatory compliance & controls, stakeholder communication & lifecycle, developer productivity overview.

### `Certified_Associate_Foundations_CCAO-F/`
Output format/audience adaptation, product/feature selection, workflow integration & solution design, Projects/knowledge management, troubleshooting & optimization.


### `Certified_Developer_Foundations_CCDV-F/`
Agent construction & frameworks, API mechanics & application design, configuration management & SDLC, Claude Code modes, debugging & trace analysis, LLM fundamentals & thinking modes, prompt placement & output validation, prompt injection & technical security, MCP server authoring & tool tradeoffs. Also includes sample `managed_agents/` definitions.

### `docs/`
Currently empty — reserved for future documentation.

### `extra_materials/`
Everything **not** tied to a specific certification exam: general Claude 101 / AI Fluency notes (`CLAUDE_101.md`, `AI_FLUENCY.md`, `DATA_ANALYSIS.md`, `EVALs.md`, `PROMPTs.md`, `SKILLs.md`, `QUESTIONS.md`), hands-on `exercises/` for the 4D Framework, the `comic-claude-cert-onboarding/` manga-style onboarding comic project, workshop slides (`SLIDES_PROMPT.md`, `Workshop-Claude.html`), supplementary PDFs, third-party Skills (`.agents/`, `.claude/`, `skills-lock.json`).

## External Practice Resources

Third-party sites offering practice questions / mock exams for the Anthropic certification tracks (unofficial, not affiliated with Anthropic):

- **[CertSafari](https://www.certsafari.com/anthropic)** — Free, no-signup practice question banks for all four exams (CCAR-F, CCAR-P, CCAO-F, CCDV-F), with detailed explanations; updated roughly every two weeks.
- **[AI-KB Practice](https://silver-snoopy.github.io/ai-kb/practice/)** — Scenario-based multiple-choice drills filterable by domain, plus a full mock exam (60 Q / 120 min, 70% pass) with source citations and a local "weakness queue" for missed questions. Covers CCAR-F only. Same site also has a *Vault* (the underlying knowledge base of domain notes, quick-reference cheat sheets, scenarios, and exam-guide extracts behind the questions) and a *Dungeon* (off-syllabus gamified bonus mode).
- **[Claude Certification Guide — Mock Exam](https://claudecertificationguide.com/mock-exam/start)** — Simulated CCAR-F exam with a Quick mock (~28 Q / 56 min) or Full-length mock (60 Q / 120 min), domain-weighted scoring scaled to 1000 points (720 pass mark), randomized questions, and post-submission explanations.

</content>
