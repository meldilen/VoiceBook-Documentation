# Records API

Endpoints for managing voice recordings. All endpoints require authentication unless specified otherwise.

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/records/upload` | Upload an audio file for processing |
| POST | `/records/` | Create a record manually (with pre-processed data) |
| GET | `/records/` | List user recordings |
| GET | `/records/{id}` | Get recording details |
| PUT | `/records/{id}` | Update a recording |
| PATCH | `/records/{id}/feedback` | Add or update feedback rating |
| DELETE | `/records/{id}` | Delete a recording |
| GET | `/records/stats` | Get user recording statistics |
| GET | `/records/limits` | Get daily recording limits and usage |
| GET | `/records/timeline` | Get emotion timeline |

---

## Upload Recording

Uploads an audio file for processing. The file is converted to OGG Opus format, transcribed via Yandex STT, and analyzed by Yandex GPT for emotion detection and summary generation.

```http
POST /records/upload
```

**Headers:**

| Field | Value |
|-------|-------|
| Authorization | Bearer {access_token} |
| Content-Type | multipart/form-data |

**Request Body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `file` | file | Yes | Audio file (WAV, MP3, M4A, OGG) |
| `duration` | float | No | Recording duration in seconds |

**Constraints:**

| Parameter | Limit |
|-----------|-------|
| Maximum file size | 10 MB |
| Maximum duration | 120 seconds |
| Minimum duration | 3 seconds |
| Daily limit | 5 recordings per day (configurable) |

**Example Request (curl):**

```bash
curl -X POST http://localhost:8000/records/upload \
  -H "Authorization: Bearer {access_token}" \
  -F "file=@recording.wav" \
  -F "duration=45.5"
```

**Response (201 Created):**

```json
{
  "id": 1,
  "user_id": 1,
  "name": "Recording_2026-03-22 10:35",
  "emotion": "happy",
  "summary": "User discussed progress on a personal project and expressed satisfaction with recent outcomes.",
  "feedback": null,
  "insights": {
    "emotional_dynamics": "The user starts with a neutral tone and becomes increasingly enthusiastic when discussing project completion.",
    "key_triggers": ["project completion", "successful integration"],
    "physical_reaction": "",
    "coping_strategies": {
      "effective": "Celebrating small wins and sharing achievements",
      "ineffective": ""
    },
    "support": "You've clearly put a lot of effort into this project. It's wonderful to see you acknowledge your own success.",
    "recommendations": [
      "Continue documenting your progress",
      "Share your achievements with supportive peers"
    ]
  },
  "duration": 45.5,
  "created_at": "2026-03-22T10:35:00Z"
}
```

**Error Responses:**

| Status | Description |
|--------|-------------|
| 400 | Invalid file format or missing file |
| 401 | Missing or invalid token |
| 429 | Daily recording limit exceeded |
| 503 | ML service unavailable |

---

## Create Record (Manual)

Creates a record with pre-processed data. Used when audio processing is handled externally.

```http
POST /records/
```

**Request Body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Record title |
| `emotion` | string | Yes | Detected emotion: happy, sad, angry, fearful, disgust, surprised, neutral |
| `summary` | string | Yes | Text summary of the recording |
| `insights` | object | Yes | JSON object with detailed analysis |
| `duration` | float | Yes | Recording duration in seconds |
| `feedback` | integer | No | User rating (1-5) |

**Example Request:**

```json
{
  "name": "Evening reflection",
  "emotion": "neutral",
  "summary": "User described a routine workday with no significant events.",
  "insights": {
    "emotional_dynamics": "Consistently neutral throughout",
    "key_triggers": [],
    "recommendations": []
  },
  "duration": 38.2
}
```

---

## List Records

Retrieves a paginated list of user recordings with optional filters.

```http
GET /records/?skip=0&limit=20&emotion=happy&start_date=2026-01-01T00:00:00&end_date=2026-03-22T23:59:59
```

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `skip` | integer | 0 | Number of records to skip |
| `limit` | integer | 100 | Maximum records to return (max 1000) |
| `emotion` | string | None | Filter by emotion type |
| `start_date` | datetime | None | Filter recordings after this date |
| `end_date` | datetime | None | Filter recordings before this date |

**Response (200 OK):**

```json
[
  {
    "id": 2,
    "user_id": 1,
    "name": "Evening reflection",
    "emotion": "neutral",
    "summary": "User described a routine workday with no significant events.",
    "feedback": null,
    "insights": {},
    "duration": 38.2,
    "created_at": "2026-03-21T18:20:00Z"
  },
  {
    "id": 1,
    "user_id": 1,
    "name": "Recording_2026-03-22 10:35",
    "emotion": "happy",
    "summary": "User discussed progress on a personal project...",
    "feedback": null,
    "insights": {},
    "duration": 45.5,
    "created_at": "2026-03-22T10:35:00Z"
  }
]
```

---

## Get Recording Details

Retrieves detailed information about a specific recording.

```http
GET /records/{id}
```

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | integer | Recording identifier |

**Response (200 OK):**

```json
{
  "id": 1,
  "user_id": 1,
  "name": "Recording_2026-03-22 10:35",
  "emotion": "happy",
  "summary": "User discussed progress on a personal project and expressed satisfaction with recent outcomes.",
  "feedback": null,
  "insights": {
    "emotional_dynamics": "The user starts with a neutral tone and becomes increasingly enthusiastic.",
    "key_triggers": ["project completion"],
    "recommendations": ["Continue documenting your progress"]
  },
  "duration": 45.5,
  "created_at": "2026-03-22T10:35:00Z"
}
```

**Error Responses:**

| Status | Description |
|--------|-------------|
| 404 | Recording not found |
| 403 | Recording belongs to another user |

---

## Update Record

Updates a recording's metadata.

```http
PUT /records/{id}
```

**Request Body:**

| Field | Type | Description |
|-------|------|-------------|
| `feedback` | integer | User rating (1-5) |

**Response (200 OK):** Returns the updated record object.

---

## Update Feedback

Adds or updates the feedback rating for a recording.

```http
PATCH /records/{id}/feedback
```

**Request Body:**

| Field | Type | Description |
|-------|------|-------------|
| `feedback` | integer | Rating from 1 to 5 |

**Example Request:**

```json
{
  "feedback": 5
}
```

**Response (200 OK):** Returns the updated record object.

---

## Delete Recording

Permanently deletes a recording and its associated analysis data.

```http
DELETE /records/{id}
```

**Response (200 OK):**

```json
{
  "message": "Record deleted successfully"
}
```

---

## Get Recording Statistics

Retrieves aggregated statistics for all user recordings.

```http
GET /records/stats
```

**Response (200 OK):**

```json
{
  "total_records": 42,
  "total_duration": 185.5,
  "recent_records_7d": 8,
  "emotion_stats": [
    {
      "emotion": "happy",
      "count": 15,
      "avg_duration": 42.3
    },
    {
      "emotion": "neutral",
      "count": 12,
      "avg_duration": 38.5
    },
    {
      "emotion": "sad",
      "count": 8,
      "avg_duration": 45.2
    }
  ],
  "most_common_emotion": "happy",
  "emotion_count": 15
}
```

---

## Get Recording Limits

Returns the user's daily recording limit and current usage.

```http
GET /records/limits
```

**Response (200 OK):**

```json
{
  "max_daily_records": 5,
  "daily_records_used": 3,
  "remaining": 2,
  "resets_at": "2026-03-23T00:00:00Z"
}
```

---

## Get Emotion Timeline

Returns emotion data for the specified number of days for chart visualization.

```http
GET /records/timeline?days=30
```

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `days` | integer | 30 | Number of days to include (1-365) |

**Response (200 OK):**

```json
[
  {
    "date": "2026-03-22",
    "emotion": "happy",
    "count": 2
  },
  {
    "date": "2026-03-21",
    "emotion": "neutral",
    "count": 1
  },
  {
    "date": "2026-03-20",
    "emotion": "sad",
    "count": 1
  }
]
```

---

## Emotion Types

The ML service classifies recordings into one of seven emotional states:

| Emotion | Description |
|---------|-------------|
| `happy` | Joy, excitement, satisfaction |
| `neutral` | Calm, factual, no strong emotional markers |
| `sad` | Disappointment, melancholy, grief |
| `angry` | Frustration, irritation, hostility |
| `fearful` | Anxiety, worry, apprehension |
| `disgust` | Aversion, contempt |
| `surprised` | Shock, unexpected events |

---

## Example: Complete Upload Workflow

**JavaScript (fetch):**

```javascript
async function uploadRecording(audioBlob, duration) {
  const formData = new FormData();
  formData.append('file', audioBlob, 'recording.wav');
  formData.append('duration', duration);

  const response = await fetch('http://localhost:8000/records/upload', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`
    },
    body: formData
  });

  if (response.status === 429) {
    const limitInfo = await response.json();
    console.log('Daily limit exceeded:', limitInfo.limit_info);
    return;
  }

  const record = await response.json();
  console.log('Emotion:', record.emotion);
  console.log('Summary:', record.summary);
  return record;
}
```

---

## Next Steps

- [Analytics API](analytics.md) — emotional trends and calendar views
- [Achievements API](achievements.md) — user progress and rewards
- [Users API](users.md) — profile and session management