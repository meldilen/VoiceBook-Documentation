# VoiceBook Documentation Structure Rationale

## About VoiceBook

VoiceBook is a web application for maintaining a voice diary with automated emotional state tracking. The system records user audio, processes it through Yandex Cloud AI services (speech recognition and GPT), detects emotional patterns, and provides analytical insights with a gamified achievement system.

## Target Audiences

VoiceBook documentation serves two primary audiences:

| Audience | Goals | Key Sections |
|----------|-------|--------------|
| **End Users** | Understand what VoiceBook does, install it, make first recording | Getting Started, Quick Start |
| **Developers** | Integrate with API, understand architecture, implement achievements | API Reference, Architecture, Guides |

## Customer Journey Map

The documentation structure is derived from a Customer Journey Map (CJM) approach, analyzing user needs at each stage of interaction with VoiceBook.

![Customer Journey Map](assets/CJM.png)

*Figure 1: Customer Journey Map — End User and Developer journeys through VoiceBook documentation.*

## Structure Principles

The documentation follows four key principles:

### 1. Progressive Disclosure

Information is organized from general to specific. Users start with `overview.md`, proceed to `quick-start.md`, and drill down into `api-reference/` as needed.

### 2. Task-Oriented Organization

Sections correspond to user tasks rather than technical components. For example, `records.md` covers all recording-related endpoints rather than spreading them across multiple files.

### 3. Separation by Audience

End-user content (Getting Started) is isolated from developer content (API Reference, Architecture). This prevents cognitive overload for non-technical users.

## Navigation Hierarchy

```
Home (index.md)
├── Getting Started (user onboarding)
│   ├── Overview – product introduction
│   ├── Quick Start – minimal setup
│   └── Installation – detailed configuration
├── Architecture (system understanding)
│   ├── High-Level Overview – component diagram
│   ├── ML Service – AI pipeline
│   ├── Frontend – React structure
│   ├── Backend – FastAPI structure
│   └── Database – ER diagram
├── API Reference (integration)
│   ├── Authentication – JWT + sessions
│   ├── Records – audio upload and management
│   ├── Achievements – gamification system
│   ├── Analytics – calendar and stats
│   └── Users – profile and sessions
├── Guides (in-depth topics)
│   ├── Recording Workflow – Web Audio API
│   ├── Emotion Analysis – ML logic
│   ├── Gamification – achievement rules
│   └── Deployment – production setup
└── Troubleshooting (user support)
    ├── Common Issues – frequent problems and solutions
    └── FAQ – frequently asked questions
```

## Why This Structure?

| Alternative | Why Rejected |
|-------------|---------------|
| Single long page | Difficult to navigate, no logical grouping |
| Purely alphabetical | Ignores user tasks, forces searching over browsing |
| Role-based (User/Admin/Dev) | Fails for hybrid audiences like VoiceBook |
| Flat file structure | No hierarchy, poor discoverability |

The chosen structure balances:
- **Browseability** (clear hierarchy)
- **Searchability** (MkDocs built-in search)
- **Maintainability** (modular files)
- **Audience fit** (progressive disclosure for users, comprehensive for developers)