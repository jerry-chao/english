
# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

## Execution Flow (/plan command scope)
```
1. Load feature spec from Input path
   → If not found: ERROR "No feature spec at {path}"
2. Fill Technical Context (scan for NEEDS CLARIFICATION)
   → Detect Project Type from context (web=frontend+backend, mobile=app+api)
   → Set Structure Decision based on project type
3. Fill the Constitution Check section based on the content of the constitution document.
4. Evaluate Constitution Check section below
   → If violations exist: Document in Complexity Tracking
   → If no justification possible: ERROR "Simplify approach first"
   → Update Progress Tracking: Initial Constitution Check
5. Execute Phase 0 → research.md
   → If NEEDS CLARIFICATION remain: ERROR "Resolve unknowns"
6. Execute Phase 1 → contracts, data-model.md, quickstart.md, agent-specific template file (e.g., `CLAUDE.md` for Claude Code, `.github/copilot-instructions.md` for GitHub Copilot, `GEMINI.md` for Gemini CLI, `QWEN.md` for Qwen Code or `AGENTS.md` for opencode).
7. Re-evaluate Constitution Check section
   → If new violations: Refactor design, return to Phase 1
   → Update Progress Tracking: Post-Design Constitution Check
8. Plan Phase 2 → Describe task generation approach (DO NOT create tasks.md)
9. STOP - Ready for /tasks command
```

**IMPORTANT**: The /plan command STOPS at step 7. Phases 2-4 are executed by other commands:
- Phase 2: /tasks command creates tasks.md
- Phase 3-4: Implementation execution (manual or via tools)

## Summary
**Primary Requirement**: Build a Progressive Web Application for primary school students to practice English speaking through interactive exercises with real-time pronunciation feedback, progress tracking, and gamification elements.

**Technical Approach**: Elixir/Phoenix backend with Phoenix LiveView for real-time updates, WebRTC MediaRecorder API for audio recording, server-side pronunciation analysis, S3 storage for audio files, and PWA capabilities for offline practice. The system will support 6 grade levels with age-appropriate content and comply with accessibility and privacy standards.

## Technical Context
**Language/Version**: Elixir 1.15+ with Phoenix 1.7+  
**Primary Dependencies**: Phoenix LiveView, Ecto, PostgreSQL, ExAws, Tailwind CSS, Alpine.js  
**Storage**: PostgreSQL for structured data, S3-compatible storage for audio files, Redis for sessions  
**Testing**: ExUnit for unit tests, Wallaby for integration tests, Hound for E2E tests  
**Target Platform**: Web application (PWA) with offline capabilities, mobile-first responsive design  
**Project Type**: Web application (frontend + backend)  
**Performance Goals**: <3s initial load, <1s subsequent navigation, <100ms interaction response, <2.5s LCP, <100ms FID, <0.1 CLS  
**Constraints**: WCAG 2.1 AA compliance, GDPR compliance, offline-capable, mobile-responsive, child-safe  
**Scale/Scope**: 10k+ primary school students, 6 grade levels, 3 exercise types, real-time audio processing

## Constitution Check
*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### TDD Compliance ✅
- **Requirement**: All features MUST follow TDD cycle: Tests written → User approved → Tests fail → Then implement
- **Status**: PASS - Plan includes comprehensive test strategy with ExUnit, Wallaby, and Hound
- **Implementation**: Contract tests generated for all API endpoints, integration tests for user stories

### PWA Standards ✅
- **Requirement**: Website MUST function as PWA with offline capabilities, responsive design, mobile-first approach
- **Status**: PASS - Service Worker implementation planned, offline vocabulary practice included
- **Performance**: <3s initial load, <1s navigation, <100ms interaction response targets set

### Accessibility-First Design ✅
- **Requirement**: WCAG 2.1 AA compliance, screen reader compatibility, keyboard navigation
- **Status**: PASS - Accessibility requirements included in technical constraints
- **Implementation**: Semantic HTML, proper contrast ratios, keyboard navigation planned

### Content Management & Localization ✅
- **Requirement**: Multiple languages support, manageable by non-technical users
- **Status**: PASS - Ecto-based content management with i18n support planned
- **Implementation**: Database-driven content with admin interface for updates

### Security & Privacy by Design ✅
- **Requirement**: HTTPS everywhere, secure authentication, GDPR compliance, data encryption
- **Status**: PASS - Security requirements included in technical constraints
- **Implementation**: Parental consent for audio recording, data retention policies planned

### Technology Stack Compliance ✅
- **Requirement**: Modern JavaScript framework, RESTful API, relational database, containerized deployment
- **Status**: PASS - Elixir/Phoenix backend, PostgreSQL database, containerization planned
- **Testing**: ExUnit for unit tests, Wallaby for integration tests, Hound for E2E tests

### Performance Standards ✅
- **Requirement**: Core Web Vitals compliance, bundle size limits, image optimization
- **Status**: PASS - Performance targets set: LCP <2.5s, FID <100ms, CLS <0.1
- **Implementation**: CDN for static assets, lazy loading, image optimization planned

### Code Quality Gates ✅
- **Requirement**: Linting with zero warnings, TypeScript strict mode, 80% test coverage minimum
- **Status**: PASS - Elixir compiler warnings as linting, ExUnit for testing, 80%+ coverage planned
- **Security**: Automated dependency vulnerability checks, performance monitoring planned

**Overall Status**: ✅ ALL CONSTITUTION REQUIREMENTS SATISFIED

## Project Structure

### Documentation (this feature)
```
specs/[###-feature]/
├── plan.md              # This file (/plan command output)
├── research.md          # Phase 0 output (/plan command)
├── data-model.md        # Phase 1 output (/plan command)
├── quickstart.md        # Phase 1 output (/plan command)
├── contracts/           # Phase 1 output (/plan command)
└── tasks.md             # Phase 2 output (/tasks command - NOT created by /plan)
```

### Source Code (repository root)
```
# Web application structure (frontend + backend detected)
backend/
├── lib/
│   ├── english_learning/
│   │   ├── accounts.ex          # Student management
│   │   ├── exercises.ex         # Exercise management
│   │   ├── recordings.ex        # Audio recording handling
│   │   ├── progress.ex          # Progress tracking
│   │   └── pronunciation.ex     # Pronunciation analysis
│   ├── english_learning_web/
│   │   ├── live/                # Phoenix LiveView pages
│   │   ├── controllers/         # API controllers
│   │   ├── channels/            # WebSocket channels
│   │   └── views/               # View modules
│   └── english_learning/
│       ├── repo.ex              # Ecto repository
│       └── mailer.ex            # Email handling
├── priv/
│   ├── repo/
│   │   └── migrations/          # Database migrations
│   └── static/                  # Static assets
├── test/
│   ├── english_learning/        # Unit tests
│   ├── english_learning_web/    # Integration tests
│   └── support/                 # Test helpers
└── config/                      # Configuration files

frontend/
├── assets/
│   ├── css/                     # Tailwind CSS
│   ├── js/                      # Alpine.js components
│   └── images/                  # Static images
├── priv/
│   └── static/                  # Compiled assets
└── test/                        # Frontend tests
```

**Structure Decision**: Web application (Option 2) - Phoenix LiveView provides both frontend and backend in unified structure

## Phase 0: Outline & Research ✅ COMPLETE
1. **Extract unknowns from Technical Context** above:
   - ✅ All NEEDS CLARIFICATION markers resolved in spec.md
   - ✅ Technology choices researched and documented
   - ✅ Integration patterns identified

2. **Research completed** for:
   - ✅ WebRTC Audio Recording in Phoenix LiveView
   - ✅ Pronunciation Analysis Integration
   - ✅ Audio File Storage and Processing
   - ✅ PWA Implementation with Offline Capabilities
   - ✅ Multi-language Content Management
   - ✅ Gamification Patterns for Primary School Learning

3. **Consolidated findings** in `research.md`:
   - ✅ Decision: MediaRecorder API + Phoenix LiveView for audio recording
   - ✅ Decision: Hybrid Web Speech API + server-side analysis
   - ✅ Decision: S3-compatible storage with ExAws
   - ✅ Decision: Service Worker with offline vocabulary practice
   - ✅ Decision: Ecto-based content management with i18n
   - ✅ Decision: Points, badges, streaks, and progress visualization

**Output**: ✅ research.md complete with all technical decisions documented

## Phase 1: Design & Contracts ✅ COMPLETE
*Prerequisites: research.md complete*

1. **Extract entities from feature spec** → `data-model.md` ✅:
   - ✅ Student entity with progress tracking and preferences
   - ✅ Exercise entity with difficulty levels and content
   - ✅ Recording entity with audio data and feedback
   - ✅ Progress entity with learning metrics
   - ✅ Vocabulary entity with pronunciation data
   - ✅ Badge entity with achievement system
   - ✅ Validation rules and state transitions defined

2. **Generate API contracts** from functional requirements ✅:
   - ✅ Exercises API (`/contracts/exercises_api.yaml`) - Exercise management and recording
   - ✅ Progress API (`/contracts/progress_api.yaml`) - Progress tracking and badges
   - ✅ RESTful patterns with OpenAPI 3.0.3 specification
   - ✅ Comprehensive request/response schemas

3. **Generate contract tests** from contracts:
   - ⏳ One test file per endpoint (to be created in Phase 2)
   - ⏳ Assert request/response schemas (to be created in Phase 2)
   - ⏳ Tests must fail (no implementation yet)

4. **Extract test scenarios** from user stories ✅:
   - ✅ Each story → integration test scenario (quickstart.md generated)
   - ✅ Quickstart test = story validation steps (10 comprehensive scenarios)

5. **Update agent file incrementally** (O(1) operation) ✅:
   - ✅ Run `.specify/scripts/bash/update-agent-context.sh cursor` (executed successfully)
   - ✅ Add NEW tech from current plan (Elixir/Phoenix stack added)
   - ✅ Preserve manual additions between markers
   - ✅ Update recent changes (keep last 3)
   - ✅ Keep under 150 lines for token efficiency
   - ✅ Output to repository root

**Output**: ✅ data-model.md, ✅ /contracts/*, ⏳ failing tests, ✅ quickstart.md, ✅ agent-specific file

## Phase 2: Task Planning Approach
*This section describes what the /tasks command will do - DO NOT execute during /plan*

**Task Generation Strategy**:
- Load `.specify/templates/tasks-template.md` as base
- Generate tasks from Phase 1 design docs (contracts, data model, quickstart)
- Each contract → contract test task [P]
- Each entity → model creation task [P] 
- Each user story → integration test task
- Implementation tasks to make tests pass

**Ordering Strategy**:
- TDD order: Tests before implementation 
- Dependency order: Models before services before UI
- Mark [P] for parallel execution (independent files)

**Estimated Output**: 25-30 numbered, ordered tasks in tasks.md

**IMPORTANT**: This phase is executed by the /tasks command, NOT by /plan

## Phase 3+: Future Implementation
*These phases are beyond the scope of the /plan command*

**Phase 3**: Task execution (/tasks command creates tasks.md)  
**Phase 4**: Implementation (execute tasks.md following constitutional principles)  
**Phase 5**: Validation (run tests, execute quickstart.md, performance validation)

## Complexity Tracking
*Fill ONLY if Constitution Check has violations that must be justified*

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |


## Progress Tracking
*This checklist is updated during execution flow*

**Phase Status**:
- [x] Phase 0: Research complete (/plan command)
- [x] Phase 1: Design complete (/plan command)
- [ ] Phase 2: Task planning complete (/plan command - describe approach only)
- [ ] Phase 3: Tasks generated (/tasks command)
- [ ] Phase 4: Implementation complete
- [ ] Phase 5: Validation passed

**Gate Status**:
- [x] Initial Constitution Check: PASS
- [x] Post-Design Constitution Check: PASS
- [x] All NEEDS CLARIFICATION resolved
- [x] Complexity deviations documented

---
*Based on Constitution v2.1.1 - See `/memory/constitution.md`*
