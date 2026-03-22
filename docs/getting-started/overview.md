# What is VoiceBook?

## Purpose

VoiceBook is designed for emotional self-reflection via voice-based journaling. It addresses the limitations of traditional journaling—namely the time and discipline required—by offering a streamlined approach to consistent emotional tracking. 

The application utilizes Yandex Cloud speech recognition and large language models to reduce the friction of manual entry while generating data-driven analysis of emotional patterns.

## Target Users

| User Type | Use Case |
|-----------|----------|
| Individuals | Daily emotional check-ins and personal growth tracking |
| Mental Health Professionals | Supplemental data for client sessions |
| Researchers | Anonymized emotional pattern analysis |

## System Overview

VoiceBook operates on three core principles:

- **Privacy-First Architecture**: Audio data is stored temporarily in Yandex Cloud Object Storage for processing and then deleted. User data is encrypted at rest and transmitted over secure channels.

- **AI-Assisted Analysis**: Machine learning models detect emotional states based on vocal characteristics and transcribed text. The system uses Yandex GPT for emotion classification and insight generation.

- **Engagement Through Gamification**: The achievement system rewards consistent use. Users earn achievements for milestones such as first recording, 7-day streak, 30-day streak, emotional diversity, and positivity streaks.

## Core Workflow

1. User records audio through the browser interface using Web Audio API
2. Audio file (WAV) is transmitted to the backend
3. Backend converts WAV to OGG Opus using FFmpeg
4. Audio is uploaded to Yandex Cloud Object Storage
5. Yandex STT performs speech-to-text transcription
6. Transcribed text is sent to Yandex GPT with specialized prompts:
      - Emotion detection and insight generation prompt
      - Summary generation prompt
7. Results are stored in PostgreSQL with metadata
8. Achievement progress is evaluated and updated
9. Daily statistics are generated for the calendar view

## Key Entities

| Entity | Description |
|--------|-------------|
| User | Account holder with daily recording limits (default 5 per day) |
| Record | Audio metadata including emotion, summary, duration, and insights |
| Achievement | Predefined goals with titles, descriptions, icons, categories, and required values |
| UserAchievement | User-specific progress and unlock status for each achievement |
| DailyStats | Aggregated daily statistics: dominant emotion, records count, emotion distribution |

## Next Steps

Proceed to the [Quick Start Guide](quick-start.md) for installation instructions, or review the [Architecture Overview](../architecture/high-level.md) for technical details.