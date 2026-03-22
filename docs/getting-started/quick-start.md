# Quick Start

This guide covers the essential steps to install and run VoiceBook locally.

## Prerequisites

| Requirement | Version | Verification Command |
|-------------|---------|----------------------|
| Python | 3.9 or higher | `python --version` |
| Node.js | 16 or higher | `node --version` |
| npm | 7 or higher | `npm --version` |
| PostgreSQL | 13 or higher | `psql --version` |
| FFmpeg | Latest | `ffmpeg -version` |

## Yandex Cloud Setup

VoiceBook uses Yandex Cloud services for speech recognition and text analysis. Complete the following steps:

1. Create a Yandex Cloud account
2. Create a service account with the following roles:
      - `ai.speechkit-stt.user`
      - `ai.languageModels.user`
      - `storage.uploader`
3. Create an IAM key for the service account and save the JSON file
4. Create an object storage bucket for temporary audio files

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/meldilen/Voicebook.git
cd voicebook
```

### 2. Backend Configuration

Navigate to the backend directory and install dependencies:

```bash
cd back
pip install -r requirements.txt
```

Create a `.env` file based on the provided template:

```bash
cp .env.example .env
```

Open `.env` and configure the following variables:

```
# Database
DATABASE_URL=postgresql://username:password@localhost:5432/voicebook

# JWT
JWT_SECRET_KEY=your-secret-key-minimum-32-characters

# Yandex Cloud
FOLDER_ID=your-yandex-cloud-folder-id
BUCKET_NAME=your-bucket-name
SECRET_KEY_ID=your-iam-key-id
SECRET_KEY=your-iam-secret-key
```

Create the database:

```bash
psql -U postgres -c "CREATE DATABASE voicebook;"
```

Run database migrations:

```bash
alembic upgrade head
```

Initialize achievements:

```bash
python scripts/init_achievements.py
```

Start the backend server:

```bash
uvicorn app.main:app --reload
```

The API will be available at `http://localhost:8000`. Interactive documentation can be accessed at `http://localhost:8000/docs`.

### 3. Frontend Configuration

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
npm install
```

Create a `.env` file:

```bash
cp .env.example .env
```

Configure the API endpoint:

```
REACT_APP_API_URL=hhttp://localhost:8000
```

Start the development server:

```bash
npm start
```

The application will open at `http://localhost:3000`.

## First Recording

1. Register a new account at `/signup` or log in at `/login`
2. Navigate to the home page
3. Allow browser microphone access when prompted
4. Click the record button and speak for 30–60 seconds
5. Stop recording; the file will be automatically uploaded
6. Wait for processing (typically 10–20 seconds)
7. View the emotion analysis and generated summary

## Verification

To confirm the installation is working correctly:

**Check backend:** `http://localhost:8000/health` should return `{"status": "healthy", "database": "connected"}`

**Check frontend:** The application dashboard should load without console errors

**Test recording:** Submit a test recording and verify that emotion data appears in the journal page

## Common First-Time Issues

| Issue | Solution |
|-------|----------|
| Microphone access denied | Check browser permissions and operating system microphone settings |
| Database connection failed | Verify PostgreSQL is running and credentials in `.env` are correct |
| Yandex Cloud authentication error | Verify `SECRET_KEY_ID` and `SECRET_KEY` are correct; ensure service account has required roles |
| FFmpeg not found | Install FFmpeg via your package manager (brew, apt, or download from ffmpeg.org) |

## Next Steps

- Review the [Architecture Overview](../architecture/high-level.md) to understand system components
- Explore the [API Reference](../api-reference/authentication.md) for integration details
- Read the [Gamification Guide](../guides/gamification.md) to understand the achievement system