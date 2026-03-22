# VoiceBook

VoiceBook is a web application for maintaining a voice diary with automated emotional state tracking. The system records user audio, processes it through Yandex Cloud AI services (STT and GPT), detects emotional patterns, and provides analytical insights with a gamified achievement system.

[Get Started](getting-started/quick-start.md) | [API Reference](api-reference/authentication.md) | [Architecture](architecture/high-level.md)


## Core Features

| Feature | Description |
|---------|-------------|
| Voice Recording | Browser-based audio capture via Web Audio API |
| Emotion Analysis | AI-powered detection of emotional states: happy, sad, angry, fearful, disgust, surprised, neutral |
| Text Summarization | Automatic generation of summaries from audio recordings |
| Analytics Dashboard | Visualization of emotional trends, calendar view, and statistics |
| Gamification | Achievement system with achievements, progress tracking, and daily recording limits |


## Technology Stack

| Layer | Technologies |
|-------|--------------|
| Frontend | React 18, Redux Toolkit, Web Audio API |
| Backend | FastAPI, Python 3.9+, SQLAlchemy, JWT |
| Database | PostgreSQL |
| AI Services | Yandex Cloud STT (speech-to-text), Yandex GPT (emotion analysis and summarization) |
| Object Storage | Yandex Cloud Object Storage (S3-compatible) |


## Documentation Structure

- **Getting Started** — installation, configuration, and first recording
- **Architecture** — system design, component interactions, and data flow
- **API Reference** — endpoint specifications for developers
- **Guides** — in-depth tutorials and implementation details