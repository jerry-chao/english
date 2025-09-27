# Research: Primary School Oral Practice Website

**Feature**: 001-elixir-phonenix  
**Date**: 2024-12-19  
**Status**: Complete

## Research Questions & Findings

### 1. WebRTC Audio Recording in Phoenix LiveView

**Decision**: Use MediaRecorder API with Phoenix LiveView for real-time audio recording

**Rationale**: 
- MediaRecorder API provides native browser support for audio recording
- Phoenix LiveView enables real-time updates without complex JavaScript frameworks
- WebRTC getUserMedia() for microphone access with proper permissions handling
- Chunked audio upload to Phoenix backend for processing

**Alternatives considered**:
- Web Audio API: More complex, better for audio manipulation but overkill for simple recording
- Third-party libraries: Additional dependencies, potential security concerns
- Server-side recording: Not feasible for client-side microphone access

**Implementation approach**:
- Use `navigator.mediaDevices.getUserMedia()` for microphone access
- MediaRecorder API for recording with configurable audio quality
- Phoenix LiveView hooks for real-time UI updates
- Chunked upload to handle large audio files efficiently

### 2. Pronunciation Analysis Integration

**Decision**: Combine Web Speech API with server-side pronunciation analysis

**Rationale**:
- Web Speech API provides real-time speech recognition for basic feedback
- Server-side analysis using speech processing libraries for detailed pronunciation scoring
- Hybrid approach balances real-time feedback with accurate analysis
- Fallback to server-only analysis if Web Speech API unavailable

**Alternatives considered**:
- Web Speech API only: Limited accuracy, browser compatibility issues
- Server-side only: Higher latency, more server resources required
- Third-party APIs: Cost concerns, data privacy issues for children

**Implementation approach**:
- Web Speech API for immediate transcription and basic pronunciation hints
- Server-side analysis using Python libraries (speech_recognition, librosa) via Phoenix channels
- Phonetic comparison algorithms for pronunciation scoring
- Confidence scoring system suitable for primary school students

### 3. Audio File Storage and Processing

**Decision**: S3-compatible storage with Phoenix file upload handling

**Rationale**:
- S3 provides scalable, reliable storage for audio files
- Phoenix's file upload capabilities handle chunked uploads efficiently
- CDN integration for fast audio playback
- Cost-effective storage with lifecycle policies for old recordings

**Alternatives considered**:
- Local file storage: Scalability issues, backup complexity
- Database storage: Performance issues with large binary data
- Other cloud providers: S3 has better Phoenix/Ecto integration

**Implementation approach**:
- Use ExAws for S3 integration
- Chunked file uploads with progress tracking
- Audio compression (MP3/WebM) to reduce storage costs
- Automatic cleanup of old recordings based on retention policies

### 4. PWA Implementation with Offline Capabilities

**Decision**: Service Worker with Phoenix static asset caching and offline vocabulary practice

**Rationale**:
- Service Workers provide offline functionality for basic exercises
- Phoenix's static asset pipeline works well with PWA requirements
- Offline vocabulary practice maintains core functionality without internet
- App-like experience on mobile devices

**Alternatives considered**:
- Native mobile apps: Higher development cost, platform-specific maintenance
- Hybrid frameworks: Additional complexity, performance overhead
- Online-only: Poor user experience in areas with unreliable internet

**Implementation approach**:
- Service Worker for caching static assets and API responses
- IndexedDB for offline vocabulary storage
- Background sync for uploading recordings when connection restored
- Push notifications for exercise reminders (with parent permission)

### 5. Multi-language Content Management

**Decision**: Ecto-based content management with i18n support

**Rationale**:
- Ecto provides robust data modeling for content relationships
- Phoenix's built-in i18n support handles multiple languages
- Database-driven content allows non-technical updates
- Version control for content changes through Ecto migrations

**Alternatives considered**:
- Static files: Difficult to manage, no version control
- Headless CMS: Additional complexity, potential vendor lock-in
- File-based i18n: Limited content management capabilities

**Implementation approach**:
- Ecto schemas for exercises, vocabulary, and translations
- Phoenix's Gettext for UI translations
- Admin interface for content management
- Content versioning through Ecto changesets
- Bulk import/export for content updates

### 6. Gamification Patterns for Primary School Learning

**Decision**: Points, badges, streaks, and progress visualization

**Rationale**:
- Age-appropriate gamification elements motivate young learners
- Visual progress tracking builds confidence
- Social elements (with privacy controls) encourage engagement
- Achievement system provides clear learning milestones

**Alternatives considered**:
- Complex game mechanics: Too distracting from learning objectives
- No gamification: Lower engagement, especially for struggling students
- External game integration: Additional complexity, potential security issues

**Implementation approach**:
- Point system based on exercise completion and accuracy
- Badge system for achievements (first recording, perfect pronunciation, etc.)
- Streak tracking for daily practice
- Progress visualization with charts and graphs
- Parent/teacher dashboard for monitoring progress

## Technical Architecture Decisions

### Frontend Technology Stack
- **Phoenix LiveView**: Real-time updates without complex JavaScript
- **Tailwind CSS**: Rapid UI development with consistent design
- **Alpine.js**: Lightweight JavaScript for interactive components
- **Web APIs**: MediaRecorder, Web Speech API, Service Workers

### Backend Technology Stack
- **Elixir/Phoenix**: Scalable, fault-tolerant web framework
- **Ecto**: Database abstraction and migrations
- **PostgreSQL**: Relational database for structured data
- **Redis**: Session storage and caching
- **ExAws**: S3 integration for file storage

### Audio Processing Pipeline
1. Client-side recording with MediaRecorder API
2. Chunked upload to Phoenix backend
3. Server-side audio processing and analysis
4. Real-time feedback via Phoenix channels
5. Storage in S3 with CDN delivery

### Security and Privacy Considerations
- HTTPS everywhere for secure audio transmission
- Parental consent for audio recording and storage
- GDPR compliance for EU users
- Data retention policies for audio files
- Secure authentication for teacher/parent access

## Performance Optimizations

### Audio Processing
- Compressed audio formats (WebM/MP3) to reduce bandwidth
- Chunked uploads to handle large files
- Background processing for pronunciation analysis
- Caching of processed results

### Database Optimization
- Proper indexing for exercise and progress queries
- Connection pooling for concurrent users
- Read replicas for reporting queries
- Data archiving for old progress records

### Frontend Performance
- Lazy loading of audio files
- Image optimization for visual cues
- Service Worker caching for static assets
- Progressive enhancement for offline functionality

## Integration Points

### External Services
- **S3-compatible storage**: Audio file storage and CDN
- **Email service**: Progress reports and notifications
- **Analytics**: Usage tracking and performance monitoring
- **Monitoring**: Application performance and error tracking

### Browser APIs
- **MediaDevices API**: Microphone access and recording
- **Web Speech API**: Real-time speech recognition
- **Service Workers**: Offline functionality and caching
- **IndexedDB**: Local storage for offline content

## Conclusion

All research questions have been resolved with clear technical decisions that align with constitutional requirements. The chosen technologies provide a solid foundation for building a scalable, accessible, and engaging oral practice website for primary school students.

**Next Steps**: Proceed to Phase 1 design with contracts, data model, and quickstart documentation.

