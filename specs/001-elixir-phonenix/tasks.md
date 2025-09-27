# Tasks: Primary School Oral Practice Website

**Input**: Design documents from `/specs/001-elixir-phonenix/`
**Prerequisites**: plan.md (required), research.md, data-model.md, contracts/

## Execution Flow (main)
```
1. Load plan.md from feature directory
   → If not found: ERROR "No implementation plan found"
   → Extract: tech stack, libraries, structure
2. Load optional design documents:
   → data-model.md: Extract entities → model tasks
   → contracts/: Each file → contract test task
   → research.md: Extract decisions → setup tasks
3. Generate tasks by category:
   → Setup: project init, dependencies, linting
   → Tests: contract tests, integration tests
   → Core: models, services, CLI commands
   → Integration: DB, middleware, logging
   → Polish: unit tests, performance, docs
4. Apply task rules:
   → Different files = mark [P] for parallel
   → Same file = sequential (no [P])
   → Tests before implementation (TDD)
5. Number tasks sequentially (T001, T002...)
6. Generate dependency graph
7. Create parallel execution examples
8. Validate task completeness:
   → All contracts have tests?
   → All entities have models?
   → All endpoints implemented?
9. Return: SUCCESS (tasks ready for execution)
```

## Format: `[ID] [P?] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- Include exact file paths in descriptions

## Path Conventions
- **Web app**: `backend/` and `frontend/` at repository root
- **Backend**: `backend/lib/english_learning/`, `backend/test/`
- **Frontend**: `frontend/assets/`, `frontend/test/`
- Paths based on Phoenix LiveView structure from plan.md

## Phase 3.1: Setup
- [x] T001 Create Phoenix project structure with LiveView
- [x] T002 Initialize Elixir project with dependencies (Phoenix, Ecto, ExAws, Tailwind)
- [x] T003 [P] Configure linting (Credo) and formatting (mix format)
- [x] T004 [P] Setup database configuration (PostgreSQL, Redis)
- [x] T005 [P] Configure S3 storage with ExAws
- [x] T006 [P] Setup PWA configuration and service worker

## Phase 3.2: Tests First (TDD) ⚠️ MUST COMPLETE BEFORE 3.3
**CRITICAL: These tests MUST be written and MUST FAIL before ANY implementation**

### Contract Tests
- [x] T007 [P] Contract test GET /exercises in test/english_learning_web/contracts/test_exercises_get.ex
- [x] T008 [P] Contract test GET /exercises/{id} in test/english_learning_web/contracts/test_exercises_get_by_id.ex
- [x] T009 [P] Contract test POST /exercises/{id}/record in test/english_learning_web/contracts/test_exercises_record.ex
- [x] T010 [P] Contract test GET /recordings/{id}/feedback in test/english_learning_web/contracts/test_recordings_feedback.ex
- [x] T011 [P] Contract test GET /students/{id}/progress in test/english_learning_web/contracts/test_progress_get.ex
- [x] T012 [P] Contract test GET /students/{id}/progress/daily in test/english_learning_web/contracts/test_progress_daily.ex
- [x] T013 [P] Contract test GET /students/{id}/badges in test/english_learning_web/contracts/test_badges_get.ex
- [x] T014 [P] Contract test POST /students/{id}/badges/{badge_id}/award in test/english_learning_web/contracts/test_badges_award.ex
- [x] T015 [P] Contract test GET /students/{id}/stats in test/english_learning_web/contracts/test_stats_get.ex

### Integration Tests
- [x] T016 [P] Integration test student voice recording and feedback in test/english_learning_web/integration/test_voice_recording.ex
- [x] T017 [P] Integration test progress tracking and visualization in test/english_learning_web/integration/test_progress_tracking.ex
- [x] T018 [P] Integration test vocabulary practice with audio cues in test/english_learning_web/integration/test_vocabulary_practice.ex
- [x] T019 [P] Integration test offline practice capability in test/english_learning_web/integration/test_offline_practice.ex
- [x] T020 [P] Integration test gamification and motivation in test/english_learning_web/integration/test_gamification.ex
- [x] T021 [P] Integration test multi-device responsiveness in test/english_learning_web/integration/test_responsive_design.ex

## Phase 3.3: Core Implementation (ONLY after tests are failing)

### Data Models
- [x] T022 [P] Student model in lib/english_learning/accounts/student.ex
- [x] T023 [P] Exercise model in lib/english_learning/exercises/exercise.ex
- [x] T024 [P] Recording model in lib/english_learning/recordings/recording.ex
- [x] T025 [P] Progress model in lib/english_learning/progress/progress.ex
- [x] T026 [P] Vocabulary model in lib/english_learning/vocabulary/vocabulary.ex
- [x] T027 [P] Badge model in lib/english_learning/badges/badge.ex
- [x] T028 [P] StudentBadge model in lib/english_learning/badges/student_badge.ex

### Database Migrations
- [x] T029 [P] Create students table migration in priv/repo/migrations/001_create_students.exs
- [x] T030 [P] Create exercises table migration in priv/repo/migrations/002_create_exercises.exs
- [x] T031 [P] Create recordings table migration in priv/repo/migrations/003_create_recordings.exs
- [x] T032 [P] Create progress table migration in priv/repo/migrations/004_create_progress.exs
- [x] T033 [P] Create vocabulary table migration in priv/repo/migrations/005_create_vocabulary.exs
- [x] T034 [P] Create badges table migration in priv/repo/migrations/006_create_badges.exs
- [x] T035 [P] Create student_badges table migration in priv/repo/migrations/007_create_student_badges.exs

### Core Services
- [x] T036 [P] StudentService CRUD in lib/english_learning/accounts/student_service.ex
- [x] T037 [P] ExerciseService CRUD in lib/english_learning/exercises/exercise_service.ex
- [x] T038 [P] RecordingService CRUD in lib/english_learning/recordings/recording_service.ex
- [x] T039 [P] ProgressService CRUD in lib/english_learning/progress/progress_service.ex
- [ ] T040 [P] PronunciationService analysis in lib/english_learning/pronunciation/pronunciation_service.ex
- [x] T041 [P] BadgeService CRUD in lib/english_learning/badges/badge_service.ex

### API Controllers
- [x] T042 [P] ExercisesController in lib/english_learning_web/controllers/api/exercises_controller.ex
- [x] T043 [P] RecordingsController in lib/english_learning_web/controllers/api/recordings_controller.ex
- [x] T044 [P] StudentsController in lib/english_learning_web/controllers/api/students_controller.ex
- [x] T045 [P] BadgesController in lib/english_learning_web/controllers/api/badges_controller.ex
- [ ] T046 [P] StatsController in lib/english_learning_web/controllers/stats_controller.ex

### LiveView Pages
- [ ] T047 [P] ExerciseLive page in lib/english_learning_web/live/exercise_live.ex
- [ ] T048 [P] ProgressLive page in lib/english_learning_web/live/progress_live.ex
- [ ] T049 [P] VocabularyLive page in lib/english_learning_web/live/vocabulary_live.ex
- [ ] T050 [P] StudentDashboardLive page in lib/english_learning_web/live/student_dashboard_live.ex

### WebSocket Channels
- [ ] T051 [P] RecordingChannel for real-time audio processing in lib/english_learning_web/channels/recording_channel.ex
- [ ] T052 [P] ProgressChannel for real-time progress updates in lib/english_learning_web/channels/progress_channel.ex

## Phase 3.4: Integration
- [ ] T053 [P] Audio file upload handling with ExAws in lib/english_learning/recordings/audio_upload.ex
- [ ] T054 [P] WebRTC MediaRecorder integration in assets/js/audio_recorder.js
- [ ] T055 [P] Pronunciation analysis pipeline in lib/english_learning/pronunciation/analysis_pipeline.ex
- [ ] T056 [P] PWA service worker in priv/static/sw.js
- [ ] T057 [P] Offline vocabulary storage in assets/js/offline_storage.js
- [ ] T058 [P] Real-time feedback system in lib/english_learning_web/live/feedback_system.ex
- [ ] T059 [P] Gamification engine in lib/english_learning/gamification/gamification_engine.ex
- [ ] T060 [P] Progress visualization components in lib/english_learning_web/live/progress_components.ex

## Phase 3.5: Polish
- [ ] T061 [P] Unit tests for models in test/english_learning/accounts/student_test.ex
- [ ] T062 [P] Unit tests for services in test/english_learning/exercises/exercise_service_test.ex
- [ ] T063 [P] Unit tests for pronunciation analysis in test/english_learning/pronunciation/pronunciation_service_test.ex
- [ ] T064 [P] Performance tests for audio processing in test/performance/audio_processing_test.ex
- [ ] T065 [P] Accessibility tests in test/accessibility/accessibility_test.ex
- [ ] T066 [P] Update API documentation in docs/api.md
- [ ] T067 [P] Update user guide in docs/user_guide.md
- [ ] T068 [P] Remove code duplication and refactor
- [ ] T069 [P] Run manual testing scenarios from quickstart.md
- [ ] T070 [P] Performance optimization and monitoring setup

## Dependencies
- Tests (T007-T021) before implementation (T022-T060)
- Models (T022-T028) before services (T036-T041)
- Services before controllers (T036-T041 before T042-T046)
- Database migrations (T029-T035) before model usage
- Core implementation before integration (T022-T060 before T061-T070)
- Integration before polish (T053-T060 before T061-T070)

## Parallel Execution Examples

### Phase 3.2: Contract Tests (T007-T015)
```bash
# Launch all contract tests in parallel:
Task: "Contract test GET /exercises in test/english_learning_web/contracts/test_exercises_get.ex"
Task: "Contract test GET /exercises/{id} in test/english_learning_web/contracts/test_exercises_get_by_id.ex"
Task: "Contract test POST /exercises/{id}/record in test/english_learning_web/contracts/test_exercises_record.ex"
Task: "Contract test GET /recordings/{id}/feedback in test/english_learning_web/contracts/test_recordings_feedback.ex"
Task: "Contract test GET /students/{id}/progress in test/english_learning_web/contracts/test_progress_get.ex"
Task: "Contract test GET /students/{id}/progress/daily in test/english_learning_web/contracts/test_progress_daily.ex"
Task: "Contract test GET /students/{id}/badges in test/english_learning_web/contracts/test_badges_get.ex"
Task: "Contract test POST /students/{id}/badges/{badge_id}/award in test/english_learning_web/contracts/test_badges_award.ex"
Task: "Contract test GET /students/{id}/stats in test/english_learning_web/contracts/test_stats_get.ex"
```

### Phase 3.3: Data Models (T022-T028)
```bash
# Launch all model creation in parallel:
Task: "Student model in lib/english_learning/accounts/student.ex"
Task: "Exercise model in lib/english_learning/exercises/exercise.ex"
Task: "Recording model in lib/english_learning/recordings/recording.ex"
Task: "Progress model in lib/english_learning/progress/progress.ex"
Task: "Vocabulary model in lib/english_learning/vocabulary/vocabulary.ex"
Task: "Badge model in lib/english_learning/badges/badge.ex"
Task: "StudentBadge model in lib/english_learning/badges/student_badge.ex"
```

### Phase 3.3: Database Migrations (T029-T035)
```bash
# Launch all migrations in parallel:
Task: "Create students table migration in priv/repo/migrations/001_create_students.exs"
Task: "Create exercises table migration in priv/repo/migrations/002_create_exercises.exs"
Task: "Create recordings table migration in priv/repo/migrations/003_create_recordings.exs"
Task: "Create progress table migration in priv/repo/migrations/004_create_progress.exs"
Task: "Create vocabulary table migration in priv/repo/migrations/005_create_vocabulary.exs"
Task: "Create badges table migration in priv/repo/migrations/006_create_badges.exs"
Task: "Create student_badges table migration in priv/repo/migrations/007_create_student_badges.exs"
```

### Phase 3.3: Core Services (T036-T041)
```bash
# Launch all services in parallel:
Task: "StudentService CRUD in lib/english_learning/accounts/student_service.ex"
Task: "ExerciseService CRUD in lib/english_learning/exercises/exercise_service.ex"
Task: "RecordingService CRUD in lib/english_learning/recordings/recording_service.ex"
Task: "ProgressService CRUD in lib/english_learning/progress/progress_service.ex"
Task: "PronunciationService analysis in lib/english_learning/pronunciation/pronunciation_service.ex"
Task: "BadgeService CRUD in lib/english_learning/badges/badge_service.ex"
```

## Notes
- [P] tasks = different files, no dependencies
- Verify tests fail before implementing
- Commit after each task
- Follow TDD principles strictly
- All tasks include exact file paths
- Parallel tasks are truly independent

## Task Generation Rules
*Applied during main() execution*

1. **From Contracts**:
   - Each contract file → contract test task [P]
   - Each endpoint → implementation task
   
2. **From Data Model**:
   - Each entity → model creation task [P]
   - Relationships → service layer tasks
   
3. **From User Stories**:
   - Each story → integration test [P]
   - Quickstart scenarios → validation tasks

4. **Ordering**:
   - Setup → Tests → Models → Services → Endpoints → Polish
   - Dependencies block parallel execution

## Validation Checklist
*GATE: Checked by main() before returning*

- [x] All contracts have corresponding tests (T007-T015)
- [x] All entities have model tasks (T022-T028)
- [x] All tests come before implementation
- [x] Parallel tasks truly independent
- [x] Each task specifies exact file path
- [x] No task modifies same file as another [P] task
- [x] TDD compliance maintained throughout
- [x] PWA requirements addressed
- [x] Accessibility requirements included
- [x] Security and privacy considerations covered
