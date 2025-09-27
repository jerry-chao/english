# Data Model: Primary School Oral Practice Website

**Feature**: 001-elixir-phonenix  
**Date**: 2024-12-19  
**Status**: Complete

## Entity Definitions

### Student
Represents a primary school student using the system with progress tracking and preferences.

**Fields**:
- `id` (UUID, Primary Key)
- `name` (String, Required) - Student's display name
- `grade_level` (Integer, Required) - Grade level (1-6)
- `preferred_language` (String, Optional) - Native language for localization
- `parent_email` (String, Optional) - Parent contact for progress reports
- `avatar_url` (String, Optional) - Student's chosen avatar
- `total_points` (Integer, Default: 0) - Accumulated points from exercises
- `current_streak` (Integer, Default: 0) - Current daily practice streak
- `longest_streak` (Integer, Default: 0) - Longest daily practice streak
- `created_at` (DateTime, Required)
- `updated_at` (DateTime, Required)

**Relationships**:
- `has_many :recordings` - All voice recordings by student
- `has_many :progress_entries` - Learning progress over time
- `has_many :badges` - Earned achievement badges
- `has_many :exercise_completions` - Completed exercises

**Validation Rules**:
- Name must be 2-50 characters
- Grade level must be between 1 and 6
- Email format validation if provided
- Points and streaks must be non-negative

### Exercise
Represents a speaking practice activity with difficulty level and content.

**Fields**:
- `id` (UUID, Primary Key)
- `title` (String, Required) - Exercise title
- `description` (String, Optional) - Exercise description
- `type` (Enum, Required) - Exercise type: word_practice, sentence_reading, conversation
- `difficulty_level` (Integer, Required) - Difficulty (1-6, matching grade levels)
- `content` (JSON, Required) - Exercise content (words, sentences, prompts)
- `audio_url` (String, Optional) - Reference audio for pronunciation
- `expected_duration` (Integer, Optional) - Expected completion time in seconds
- `points_reward` (Integer, Default: 10) - Points awarded for completion
- `is_active` (Boolean, Default: true) - Whether exercise is available
- `created_at` (DateTime, Required)
- `updated_at` (DateTime, Required)

**Relationships**:
- `has_many :recordings` - Student recordings for this exercise
- `has_many :exercise_completions` - Completion records
- `belongs_to :vocabulary_set` - Associated vocabulary (optional)

**Validation Rules**:
- Title must be 5-100 characters
- Difficulty level must be between 1 and 6
- Content must be valid JSON with required structure
- Points reward must be positive

### Recording
Represents a student's voice recording for an exercise with feedback.

**Fields**:
- `id` (UUID, Primary Key)
- `student_id` (UUID, Foreign Key, Required)
- `exercise_id` (UUID, Foreign Key, Required)
- `audio_url` (String, Required) - S3 URL of audio file
- `duration_seconds` (Integer, Required) - Recording duration
- `file_size_bytes` (Integer, Required) - Audio file size
- `transcription` (String, Optional) - Speech-to-text result
- `pronunciation_score` (Float, Optional) - Pronunciation accuracy (0.0-1.0)
- `confidence_score` (Float, Optional) - Speech recognition confidence
- `feedback_notes` (String, Optional) - AI-generated feedback
- `is_processed` (Boolean, Default: false) - Whether analysis is complete
- `created_at` (DateTime, Required)
- `updated_at` (DateTime, Required)

**Relationships**:
- `belongs_to :student` - Student who made recording
- `belongs_to :exercise` - Exercise being practiced
- `has_one :exercise_completion` - Completion record

**Validation Rules**:
- Duration must be positive and reasonable (1-300 seconds)
- File size must be within limits (max 50MB)
- Pronunciation score must be between 0.0 and 1.0
- Audio URL must be valid S3 URL

### Progress
Represents a student's learning progress with metrics and improvement tracking.

**Fields**:
- `id` (UUID, Primary Key)
- `student_id` (UUID, Foreign Key, Required)
- `date` (Date, Required) - Progress date
- `exercises_completed` (Integer, Default: 0) - Exercises completed this day
- `total_time_minutes` (Integer, Default: 0) - Total practice time
- `average_pronunciation_score` (Float, Optional) - Average score for day
- `points_earned` (Integer, Default: 0) - Points earned this day
- `streak_days` (Integer, Default: 0) - Current streak length
- `created_at` (DateTime, Required)
- `updated_at` (DateTime, Required)

**Relationships**:
- `belongs_to :student` - Student progress
- `has_many :daily_achievements` - Achievements earned this day

**Validation Rules**:
- Date must be valid and not in future
- All counts must be non-negative
- Average pronunciation score must be between 0.0 and 1.0

### Vocabulary
Represents words and phrases for practice with pronunciation data.

**Fields**:
- `id` (UUID, Primary Key)
- `word` (String, Required) - English word/phrase
- `phonetic_spelling` (String, Optional) - IPA phonetic notation
- `audio_url` (String, Required) - Pronunciation audio file
- `difficulty_level` (Integer, Required) - Difficulty (1-6)
- `category` (String, Optional) - Word category (animals, colors, etc.)
- `translation` (JSON, Optional) - Translations in different languages
- `usage_examples` (JSON, Optional) - Example sentences
- `is_active` (Boolean, Default: true) - Whether vocabulary is available
- `created_at` (DateTime, Required)
- `updated_at` (DateTime, Required)

**Relationships**:
- `has_many :exercise_vocabulary` - Exercises using this vocabulary
- `has_many :student_vocabulary_progress` - Student progress with this word

**Validation Rules**:
- Word must be 1-100 characters
- Difficulty level must be between 1 and 6
- Audio URL must be valid S3 URL
- Translation must be valid JSON if provided

### Badge
Represents achievement badges earned by students.

**Fields**:
- `id` (UUID, Primary Key)
- `name` (String, Required) - Badge name
- `description` (String, Required) - Badge description
- `icon_url` (String, Required) - Badge icon image
- `criteria` (JSON, Required) - Requirements to earn badge
- `points_value` (Integer, Default: 0) - Points awarded with badge
- `is_active` (Boolean, Default: true) - Whether badge is available
- `created_at` (DateTime, Required)
- `updated_at` (DateTime, Required)

**Relationships**:
- `has_many :student_badges` - Students who earned this badge

**Validation Rules**:
- Name must be 3-50 characters
- Description must be 10-200 characters
- Criteria must be valid JSON
- Points value must be non-negative

### StudentBadge
Junction table for students and badges they've earned.

**Fields**:
- `id` (UUID, Primary Key)
- `student_id` (UUID, Foreign Key, Required)
- `badge_id` (UUID, Foreign Key, Required)
- `earned_at` (DateTime, Required) - When badge was earned
- `created_at` (DateTime, Required)

**Relationships**:
- `belongs_to :student` - Student who earned badge
- `belongs_to :badge` - Badge that was earned

**Validation Rules**:
- Unique combination of student_id and badge_id
- Earned_at cannot be in future

## State Transitions

### Exercise Completion Flow
1. **Not Started** → Student selects exercise
2. **In Progress** → Student starts recording
3. **Recording** → Student completes recording
4. **Processing** → Server analyzes pronunciation
5. **Completed** → Feedback provided, points awarded

### Student Progress Flow
1. **New Student** → Completes first exercise
2. **Active Learner** → Regular practice, earning points
3. **Streak Builder** → Daily practice, maintaining streaks
4. **Achievement Hunter** → Earning badges and milestones

## Data Integrity Rules

### Referential Integrity
- All foreign keys must reference existing records
- Cascade deletes for dependent records (recordings, progress)
- Soft deletes for student data (mark as inactive, don't delete)

### Business Rules
- Students can only complete each exercise once per day
- Pronunciation scores are calculated only after processing
- Badges are awarded automatically based on criteria
- Progress entries are created daily, not per exercise

### Data Retention
- Audio recordings: 1 year for active students, 30 days for inactive
- Progress data: Permanent for analytics
- Student data: Retained per GDPR requirements
- Exercise attempts: 90 days for performance analysis

## Performance Considerations

### Indexing Strategy
- `students.grade_level` - For grade-appropriate content filtering
- `exercises.difficulty_level` - For difficulty-based queries
- `recordings.student_id, created_at` - For student history queries
- `progress.student_id, date` - For progress tracking queries

### Query Optimization
- Use Ecto preloading for related data
- Pagination for large result sets
- Caching for frequently accessed vocabulary
- Background jobs for heavy processing

### Data Archiving
- Archive old recordings to cold storage
- Aggregate daily progress into monthly summaries
- Clean up temporary processing files
- Maintain audit trail for data changes

