# Achievements API

Endpoints for managing user achievements and progress tracking. Achievements are automatically evaluated after each recording submission.

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/achievements/` | Get all available achievements |
| GET | `/achievements/my` | Get current user's achievements |
| GET | `/achievements/stats` | Get achievement statistics |
| GET | `/achievements/{id}/progress` | Get progress for a specific achievement |
| POST | `/achievements/{id}/progress` | Manually update achievement progress |

---

## Get All Achievements

Retrieves the complete list of available achievements with their definitions.

```http
GET /achievements/
```

**Response (200 OK):**

```json
[
  {
    "id": 1,
    "title": "First Step",
    "description": "Make your first voice recording",
    "icon": "mic",
    "category": "Basics",
    "category_icon": "star",
    "rarity": "common",
    "required_value": 1
  },
  {
    "id": 2,
    "title": "Weekly Warrior",
    "description": "Maintain a 7-day recording streak",
    "icon": "calendar-week",
    "category": "Streaks",
    "category_icon": "fire",
    "rarity": "rare",
    "required_value": 7
  },
  {
    "id": 3,
    "title": "Monthly Marathon",
    "description": "Maintain a 30-day recording streak",
    "icon": "calendar-month",
    "category": "Streaks",
    "category_icon": "fire",
    "rarity": "epic",
    "required_value": 30
  },
  {
    "id": 4,
    "title": "Rainbow of Emotions",
    "description": "Experience 5 different emotions",
    "icon": "palette",
    "category": "Diversity",
    "category_icon": "chart",
    "rarity": "rare",
    "required_value": 5
  },
  {
    "id": 5,
    "title": "Ray of Light",
    "description": "Record 5 positive entries after a sad one",
    "icon": "sun",
    "category": "Resilience",
    "category_icon": "heart",
    "rarity": "epic",
    "required_value": 5
  },
  {
    "id": 6,
    "title": "Emotional Detective",
    "description": "Complete 50 recordings",
    "icon": "detective",
    "category": "Milestones",
    "category_icon": "trophy",
    "rarity": "rare",
    "required_value": 50
  },
  {
    "id": 7,
    "title": "Voice of the Heart",
    "description": "Reach 100 minutes of total recording time",
    "icon": "clock",
    "category": "Milestones",
    "category_icon": "trophy",
    "rarity": "epic",
    "required_value": 100
  }
]
```

---

## Get My Achievements

Retrieves the current user's achievements with progress and unlock status.

```http
GET /achievements/my
```

**Response (200 OK):**

```json
[
  {
    "id": 1,
    "unlocked": true,
    "progress": 1,
    "date_unlocked": "2026-03-20T09:15:00Z",
    "achievement": {
      "id": 1,
      "title": "First Step",
      "description": "Make your first voice recording",
      "icon": "mic",
      "category": "Basics",
      "category_icon": "star",
      "rarity": "common",
      "required_value": 1
    }
  },
  {
    "id": 2,
    "unlocked": false,
    "progress": 5,
    "date_unlocked": null,
    "achievement": {
      "id": 2,
      "title": "Weekly Warrior",
      "description": "Maintain a 7-day recording streak",
      "icon": "calendar-week",
      "category": "Streaks",
      "category_icon": "fire",
      "rarity": "rare",
      "required_value": 7
    }
  },
  {
    "id": 3,
    "unlocked": false,
    "progress": 12,
    "date_unlocked": null,
    "achievement": {
      "id": 6,
      "title": "Emotional Detective",
      "description": "Complete 50 recordings",
      "icon": "detective",
      "category": "Milestones",
      "category_icon": "trophy",
      "rarity": "rare",
      "required_value": 50
    }
  }
]
```

---

## Get Achievement Statistics

Retrieves aggregated statistics about the user's achievement progress.

```http
GET /achievements/stats
```

**Response (200 OK):**

```json
{
  "total_count": 7,
  "unlocked_count": 2,
  "completion_percentage": 28,
  "categories": {
    "Basics": {
      "total": 1,
      "unlocked": 1,
      "icon": "star"
    },
    "Streaks": {
      "total": 2,
      "unlocked": 0,
      "icon": "fire"
    },
    "Diversity": {
      "total": 1,
      "unlocked": 0,
      "icon": "chart"
    },
    "Resilience": {
      "total": 1,
      "unlocked": 0,
      "icon": "heart"
    },
    "Milestones": {
      "total": 2,
      "unlocked": 1,
      "icon": "trophy"
    }
  }
}
```

---

## Get Achievement Progress

Retrieves progress details for a specific achievement.

```http
GET /achievements/{achievement_id}/progress
```

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `achievement_id` | integer | Achievement identifier |

**Response (200 OK):**

```json
{
  "achievement_id": 6,
  "progress": 12,
  "required_value": 50,
  "unlocked": false
}
```

**Error Responses:**

| Status | Description |
|--------|-------------|
| 404 | Achievement progress not found |

---

## Update Achievement Progress

Manually increments progress for a specific achievement. Normally progress is updated automatically when recordings are created, but this endpoint allows manual adjustments.

```http
POST /achievements/{achievement_id}/progress?progress_increment=1
```

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `achievement_id` | integer | Achievement identifier |

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `progress_increment` | integer | 1 | Amount to increment progress |

**Response (200 OK):**

```json
{
  "message": "Progress updated",
  "unlocked": false
}
```

**Error Responses:**

| Status | Description |
|--------|-------------|
| 404 | Achievement not found |

---

## Achievement Categories

Achievements are grouped into the following categories:

| Category | Description |
|----------|-------------|
| `Basics` | Foundational achievements for new users |
| `Streaks` | Achievements related to consecutive recording days |
| `Diversity` | Achievements for emotional variety |
| `Resilience` | Achievements for emotional recovery patterns |
| `Milestones` | Long-term achievement goals |

## Rarity Levels

| Rarity | Description |
|--------|-------------|
| `common` | Easy to achieve, typically within first week |
| `rare` | Requires consistent effort over time |
| `epic` | Significant milestones requiring dedication |

## Automatic Progress Triggers

The system automatically updates achievement progress after each recording:

| Achievement | Trigger | Progress Calculation |
|-------------|---------|---------------------|
| First Step (ID 1) | First recording | Unlocked automatically |
| Weekly Warrior (ID 2) | Consecutive days | Increments daily with streak |
| Monthly Marathon (ID 3) | Consecutive days | Increments daily with streak |
| Rainbow of Emotions (ID 4) | New emotion detected | Increments when new emotion appears |
| Ray of Light (ID 5) | Positive streak after sad | Unlocked when pattern detected |
| Emotional Detective (ID 6) | Total recordings | Increments with each recording |
| Voice of the Heart (ID 7) | Total duration | Increments with recording duration |

## Achievement Initialization

When a new user registers, the system automatically creates a `UserAchievement` entry for every existing achievement with `progress = 0` and `unlocked = false`. This ensures consistent tracking across all users.

## Example: Checking Achievement Status

**JavaScript (fetch):**

```javascript
async function checkAchievements() {
  // Get all achievements
  const allResponse = await fetch('http://localhost:8000/achievements/', {
    headers: { 'Authorization': `Bearer ${accessToken}` }
  });
  const allAchievements = await allResponse.json();

  // Get user's achievements
  const myResponse = await fetch('http://localhost:8000/achievements/my', {
    headers: { 'Authorization': `Bearer ${accessToken}` }
  });
  const myAchievements = await myResponse.json();

  // Display unlocked achievements
  const unlocked = myAchievements.filter(a => a.unlocked);
  console.log(`Unlocked: ${unlocked.length} / ${allAchievements.length}`);

  // Check progress for a specific achievement
  const progressResponse = await fetch('http://localhost:8000/achievements/6/progress', {
    headers: { 'Authorization': `Bearer ${accessToken}` }
  });
  const progress = await progressResponse.json();
  console.log(`Emotional Detective: ${progress.progress}/${progress.required_value}`);
}
```

---

## Next Steps

- [Analytics API](analytics.md) — emotional trends and calendar views
- [Users API](users.md) — profile and session management
- [Gamification Guide](../guides/gamification.md) — detailed explanation of the achievement system