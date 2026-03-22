# High-Level Architecture

## System Overview

The system consists of four primary components:

| Component | Responsibility |
|-----------|----------------|
| React Frontend | User interface, audio capture, state management, Redux store |
| FastAPI Backend | Request handling, authentication, business logic, orchestration |
| PostgreSQL | Persistent storage for users, records, achievements, sessions, daily stats |
| Yandex Cloud Services | Speech-to-text transcription, emotion analysis, text summarization, object storage |

## Component Interaction

```mermaid
graph TB
    subgraph Client
        A[React Frontend]
        B[Web Audio API]
    end
    
    subgraph Application Layer
        C[FastAPI Server]
        D[JWT + Session Auth]
        E[Record Service]
        F[Achievement Service]
        G[Daily Stats Service]
    end
    
    subgraph Data Layer
        H[(PostgreSQL)]
        I[SQLAlchemy ORM]
    end
    
    subgraph External Services
        J[Yandex Cloud Object Storage]
        K[Yandex STT API]
        L[Yandex GPT API]
    end
    
    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> J
    E --> K
    E --> L
    F --> H
    G --> H
    C --> I
    I --> H
```

## Data Flow: Audio Processing

The following sequence describes the path of an audio recording through the system:

```mermaid
sequenceDiagram
    participant U as User
    participant F as React Frontend
    participant B as FastAPI Backend
    participant DB as PostgreSQL
    participant OS as Yandex Object Storage
    participant STT as Yandex STT
    participant GPT as Yandex GPT
    
    U->>F: Record audio (Web Audio API)
    F->>B: POST /records/upload (WAV file)
    B->>B: Check daily recording limit
    B->>B: Convert WAV to OGG Opus (FFmpeg)
    B->>OS: Upload OGG file
    OS-->>B: Return file URI
    B->>STT: Send transcription request
    STT-->>B: Return operation ID
    loop Poll for completion
        B->>STT: Check operation status
    end
    STT-->>B: Return transcribed text
    B->>GPT: Send text + insight prompt
    GPT-->>B: Return emotion + insights JSON
    B->>GPT: Send text + summary prompt
    GPT-->>B: Return summary
    B->>DB: Store record with analysis
    B->>B: Update achievement progress
    B->>DB: Generate daily stats
    B-->>F: Return record with analysis
    F-->>U: Display emotion and summary
```

## Authentication Flow

VoiceBook uses a dual-token authentication system:

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Backend
    participant DB as Database
    
    C->>B: POST /auth/login (email, password)
    B->>DB: Verify credentials
    DB-->>B: User record
    B->>B: Create session record
    B->>B: Generate JWT access token
    B->>C: Set refresh_token cookie, return access_token
    Note over C: Access token stored in memory
    
    C->>B: Request with Authorization: Bearer {access_token}
    B->>DB: Validate session and token
    DB-->>B: Session valid
    B-->>C: Response
    
    Note over C: Access token expired
    C->>B: POST /auth/refresh (refresh_token cookie)
    B->>DB: Validate refresh token
    DB-->>B: Session valid
    B->>B: Generate new access token
    B-->>C: Return new access_token
```

## Component Specifications

### Frontend

The frontend is a single-page application built with React 18 and Redux Toolkit. State management is handled via Redux with slices for authentication, records, and achievements. Protected routes are implemented to restrict access to authenticated users only.

**Key Pages:**

- `OnboardingPage` — initial user introduction
- `AuthPage` — login and registration
- `HomePage` — main dashboard with recording interface
- `JournalPage` — list of past recordings
- `ProfilePage` — user profile with session management
- `AchievementsPage` — achievement progress and gallery
- `SettingsPage` — user preferences

### Backend

The backend is implemented with FastAPI, providing a RESTful interface for all client operations. The application is structured into models, schemas (Pydantic), routes, and services.

**Key Services:**

- `UserService` — user CRUD operations, session management
- `RecordService` — audio processing orchestration, record CRUD, limit checking
- `AchievementService` — achievement definitions, progress tracking, unlock logic
- `DailyStatsService` — daily aggregation of records, GPT-based daily summary
- `AudioProcessor` — FFmpeg conversion, Yandex Cloud API integration

### PostgreSQL Database

The relational database stores all persistent data. Key tables:

| Table | Description |
|-------|-------------|
| `users` | Account information, daily recording limits, streak tracking |
| `records` | Audio metadata, emotion, summary, insights, duration |
| `achievements` | Predefined achievements with categories, rarity, required values |
| `user_achievements` | User-specific progress and unlock status |
| `user_sessions` | Active sessions with refresh tokens |
| `daily_stats` | Aggregated daily statistics for calendar view |

### Yandex Cloud Services

VoiceBook integrates with three Yandex Cloud services:

| Service | Purpose |
|---------|---------|
| **Object Storage** | Temporary storage of audio files during STT processing |
| **STT (SpeechKit)** | Asynchronous speech-to-text transcription with OGG Opus format |
| **GPT (YandexGPT)** | Emotion classification, insight generation, and text summarization |

## Daily Recording Limits

Each user has a configurable daily recording limit (default: 5 recordings per day). The limit is enforced by `RecordLimitService`, which tracks usage through the `daily_records_used` and `last_record_reset` fields on the User model. Limits reset automatically at midnight UTC.

## Achievement System

Achievements are defined in the database with the following attributes:

| Field | Description |
|-------|-------------|
| `title` | Display name (e.g., "First Step") |
| `description` | Detailed explanation |
| `icon` | Icon identifier for frontend rendering |
| `category` | Grouping category (e.g., "Basics", "Streaks") |
| `category_icon` | Icon for the category |
| `rarity` | Common, rare, epic |
| `required_value` | Threshold for unlocking |

Achievement progress is tracked per user in `user_achievements`. Progress is automatically updated after each recording creation. When progress reaches `required_value`, the achievement is marked as unlocked with a timestamp.

## Next Steps

- Review the [Backend Architecture](backend.md) for detailed service documentation
- Explore the [Database Schema](database.md) for entity relationships
- Read the [ML Service Documentation](ml-service.md) for Yandex Cloud integration details