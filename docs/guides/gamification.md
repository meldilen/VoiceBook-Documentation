# Gamification Guide

VoiceBook uses an achievement system to encourage consistent emotional journaling and celebrate user progress. This guide explains how achievements work, how progress is calculated, and how to integrate the achievement system.

---

## Overview

The achievement system consists of predefined goals that users can unlock by meeting specific criteria. Each achievement has:

- **Title** — Display name (e.g., "First Step")
- **Description** — Detailed explanation of requirements
- **Icon** — Visual identifier for frontend rendering
- **Category** — Grouping (Basics, Streaks, Diversity, Resilience, Milestones)
- **Rarity** — Common, Rare, or Epic
- **Required Value** — Threshold for unlocking

Progress is tracked per user and updated automatically after each recording submission.

---

## Achievement List

| ID | Title | Description | Category | Rarity | Required |
|----|-------|-------------|----------|--------|----------|
| 1 | First Step | Make your first voice recording | Basics | Common | 1 |
| 2 | Weekly Warrior | Maintain a 7-day recording streak | Streaks | Rare | 7 |
| 3 | Monthly Marathon | Maintain a 30-day recording streak | Streaks | Epic | 30 |
| 4 | Rainbow of Emotions | Experience 5 different emotions | Diversity | Rare | 5 |
| 5 | Ray of Light | Record 5 positive entries after a sad one | Resilience | Epic | 5 |
| 6 | Emotional Detective | Complete 50 recordings | Milestones | Rare | 50 |
| 7 | Voice of the Heart | Reach 100 minutes of total recording time | Milestones | Epic | 100 |

---

## Progress Calculation

### First Step

**Trigger:** First recording submission

**Logic:** Automatically unlocked when a user creates their first record. No additional progress tracking needed.

---

### Weekly Warrior and Monthly Marathon

**Trigger:** Consecutive days with at least one recording

**Calculation:**

- Progress equals the current streak length (number of consecutive days with recordings)
- Streak is calculated by checking recording dates in descending order
- Streak resets if a day is missed (no recording on that date)

**Example:**

- Day 1: Recording → streak = 1
- Day 2: Recording → streak = 2
- Day 3: No recording → streak resets to 0
- Day 4: Recording → streak = 1

**Unlock:**

- Weekly Warrior unlocks when streak reaches 7
- Monthly Marathon unlocks when streak reaches 30

---

### Rainbow of Emotions

**Trigger:** Recording with a new emotion type

**Calculation:**

- Progress equals the number of distinct emotions recorded by the user
- Emotions include: happy, sad, angry, fearful, disgust, surprised, neutral
- Progress increments only when a new emotion is first detected

**Example:**

- First recording (happy) → progress = 1
- Second recording (neutral) → progress = 2
- Third recording (happy) → progress remains 2
- Fourth recording (sad) → progress = 3

**Unlock:** Progress reaches 5 (any 5 distinct emotions)

---

### Ray of Light

**Trigger:** Five consecutive positive recordings after a sad recording

**Definition:**

- Positive emotions: happy, surprised
- Negative emotions: sad, angry, fearful, disgust

**Pattern Detection:**

1. A recording with a negative emotion
2. Followed by 5 consecutive recordings with positive emotions
3. The streak must be uninterrupted (no neutral or negative entries in between)

**Example:**
```
Day 1: sad (negative)
Day 2: happy (positive)
Day 3: happy (positive)
Day 4: happy (positive)
Day 5: happy (positive)
Day 6: happy (positive)
→ Achievement unlocked
```

**Note:** This achievement cannot be progressed incrementally; it unlocks immediately when the pattern is detected.

---

### Emotional Detective

**Trigger:** Total recording count

**Calculation:**

- Progress equals the total number of recordings by the user
- Increments by 1 for each new recording

**Unlock:** Progress reaches 50 recordings

---

### Voice of the Heart

**Trigger:** Total recording duration

**Calculation:**

- Progress equals the sum of all recording durations (in minutes)
- Increments by the duration of each new recording

**Unlock:** Progress reaches 100 minutes

---

## Automatic Progress Updates

Progress is updated automatically in the `RecordService` after each recording is successfully created:

```python
def _check_achievements_after_record_creation(self, user_id: int, record: Record):
    # First Step
    user_records_count = self.db.query(Record).filter(Record.user_id == user_id).count()
    if user_records_count == 1:
        AchievementService.update_achievement_progress(self.db, user_id, 1)
    
    # Emotional Detective (total recordings)
    if user_records_count >= 50:
        AchievementService.update_achievement_progress(self.db, user_id, 6, user_records_count)
    elif user_records_count > 0:
        AchievementService.update_achievement_progress(self.db, user_id, 6, 1)
    
    # Voice of the Heart (total duration)
    total_duration = get_total_duration(user_id)
    if total_duration >= 100:
        AchievementService.update_achievement_progress(self.db, user_id, 7, int(total_duration))
    elif total_duration > 0:
        AchievementService.update_achievement_progress(self.db, user_id, 7, int(record.duration))
    
    # Rainbow of Emotions (emotion diversity)
    unique_emotions = get_unique_emotions_count(user_id)
    if unique_emotions >= 5:
        AchievementService.update_achievement_progress(self.db, user_id, 4, unique_emotions)
    elif record.emotion not in existing_emotions:
        AchievementService.update_achievement_progress(self.db, user_id, 4, 1)
    
    # Streak achievements
    self._check_consecutive_days_achievements(user_id)
    
    # Ray of Light
    self._check_positivity_streak(user_id, record)
```

---

## Frontend Integration

### Achievement Display

The frontend should display achievements with:

- **Locked state** — grayed out, showing required progress
- **Unlocked state** — full color, showing unlock date
- **Progress bar** — visual representation of progress toward requirement

### Achievement Categories

Group achievements by category for the achievements page:

```javascript
const categories = {
  "Basics": { icon: "star", achievements: [...] },
  "Streaks": { icon: "fire", achievements: [...] },
  "Diversity": { icon: "chart", achievements: [...] },
  "Resilience": { icon: "heart", achievements: [...] },
  "Milestones": { icon: "trophy", achievements: [...] }
};
```

### Example Achievement Component

```jsx
function AchievementCard({ achievement, userProgress }) {
  const { title, description, icon, rarity, required_value } = achievement;
  const { progress, unlocked, date_unlocked } = userProgress;
  const percentage = (progress / required_value) * 100;
  
  return (
    <div className={`achievement-card ${rarity} ${unlocked ? 'unlocked' : 'locked'}`}>
      <div className="achievement-icon">{icon}</div>
      <div className="achievement-info">
        <h3>{title}</h3>
        <p>{description}</p>
        {!unlocked && (
          <div className="progress-bar">
            <div className="progress-fill" style={{ width: `${percentage}%` }} />
            <span>{progress}/{required_value}</span>
          </div>
        )}
        {unlocked && (
          <div className="unlocked-date">
            Unlocked: {new Date(date_unlocked).toLocaleDateString()}
          </div>
        )}
      </div>
    </div>
  );
}
```

---

## Rarity Styling

| Rarity | Recommended Styling |
|--------|---------------------|
| Common | Bronze border, subtle shadow |
| Rare | Silver border, gradient background |
| Epic | Gold border, animated glow effect |

---

## Achievement Notifications

When a user unlocks an achievement, the system should display a notification:

```javascript
// After recording upload, check for newly unlocked achievements
const newAchievements = await checkNewAchievements(previousState);

newAchievements.forEach(achievement => {
  showNotification({
    title: `Achievement Unlocked: ${achievement.title}`,
    message: achievement.description,
    icon: achievement.icon,
    duration: 5000
  });
});
```

---

## Daily Recording Limits

Users have a configurable daily recording limit (default: 5 recordings per day). This limit helps maintain quality over quantity and prevents spam.

**Limit Reset:** Automatically resets at midnight UTC.

**Checking Limits:** Use the `GET /records/limits` endpoint:

```json
{
  "max_daily_records": 5,
  "daily_records_used": 3,
  "remaining": 2,
  "resets_at": "2026-03-23T00:00:00Z"
}
```

---

## Next Steps

- [API Reference: Achievements](../api-reference/achievements.md) — detailed endpoint documentation
- [API Reference: Analytics](../api-reference/analytics.md) — emotional trends and calendar views
- [Deployment Guide](deployment.md) — production deployment instructions