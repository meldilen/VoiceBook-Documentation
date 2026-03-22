# Authentication API

VoiceBook uses a dual-token authentication system combining JWT access tokens with refresh tokens stored in HTTP-only cookies. All API endpoints except registration and login require a valid access token in the `Authorization` header.

## Authentication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database
    
    C->>A: POST /auth/register (username, email, password)
    A->>D: Create user and initialize achievements
    D-->>A: User created
    A-->>C: 201 Created + access_token + refresh_token cookie
    
    C->>A: POST /auth/login (email, password)
    A->>D: Verify credentials
    D-->>A: User data
    A->>D: Create session record
    A->>A: Generate JWT access token
    A-->>C: Set refresh_token cookie, return access_token
    
    C->>A: GET /users/me (Authorization: Bearer {access_token})
    A->>D: Validate session and token
    D-->>A: Session valid
    A-->>C: User profile
```

## Endpoints

### Register

Creates a new user account and initializes achievement tracking.

```http
POST /auth/register
```

**Request Body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `username` | string | Yes | Alphanumeric, 3-20 characters |
| `email` | string | Yes | Valid email address |
| `password` | string | Yes | Minimum 8 characters |

**Example Request:**

```json
{
  "username": "john_doe",
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response (201 Created):**

```json
{
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "user@example.com",
    "is_active": true,
    "created_at": "2026-03-22T10:30:00Z",
    "last_login": null
  },
  "tokens": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_at": "2026-03-22T11:00:00Z"
  },
  "message": "Account created successfully! Welcome to Voice Diary!"
}
```

**Error Responses:**

| Status | Description |
|--------|-------------|
| 400 | Email already registered or username already taken |
| 422 | Invalid input format |

---

### Login

Authenticates a user and returns an access token. Refresh token is set as an HTTP-only cookie.

```http
POST /auth/login
```

**Request Body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | string | Yes | Registered email address |
| `password` | string | Yes | Account password |

**Example Request:**

```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response (200 OK):**

```json
{
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "user@example.com",
    "is_active": true,
    "created_at": "2026-03-22T10:30:00Z",
    "last_login": "2026-03-22T10:35:00Z"
  },
  "tokens": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_at": "2026-03-22T11:05:00Z"
  }
}
```

**Cookies:**

| Name | Value | Attributes |
|------|-------|------------|
| `refresh_token` | {refresh_token} | HttpOnly, Secure (in production), SameSite=Lax |

**Error Responses:**

| Status | Description |
|--------|-------------|
| 401 | Invalid email or password |
| 400 | Inactive user account |

---

### Refresh Token

Obtains a new access token using the refresh token stored in the cookie.

```http
POST /auth/refresh
```

**Cookies Required:** `refresh_token`

**Response (200 OK):**

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_at": "2026-03-22T11:35:00Z"
}
```

**Error Responses:**

| Status | Description |
|--------|-------------|
| 401 | Refresh token missing, invalid, or expired |

---

### Logout

Invalidates the current session. The refresh token cookie is cleared.

```http
POST /auth/logout
```

**Headers:**

| Field | Value |
|-------|-------|
| Authorization | Bearer {access_token} |

**Response (200 OK):**

```json
{
  "message": "Successfully logged out",
  "sessions_remaining": 0
}
```

---

### Logout All

Invalidates all active sessions for the current user. All refresh tokens are cleared.

```http
POST /auth/logout-all
```

**Headers:**

| Field | Value |
|-------|-------|
| Authorization | Bearer {access_token} |

**Response (200 OK):**

```json
{
  "message": "Logged out from 3 sessions",
  "sessions_remaining": 0
}
```

---

## Authentication Header

All authenticated endpoints require the access token in the `Authorization` header:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

## Token Structure

VoiceBook access tokens are JWT tokens containing the following claims:

| Claim | Description |
|-------|-------------|
| `user_id` | User identifier |
| `session_id` | Session identifier |
| `type` | Token type ("access") |
| `exp` | Expiration timestamp |

## Token Expiration

| Token Type | Validity | Storage |
|------------|----------|---------|
| Access Token | 30 minutes | Client memory |
| Refresh Token | 7 days | HTTP-only cookie |

When the access token expires, clients must call `/auth/refresh` to obtain a new access token. Refresh token expiration requires re-authentication.

## Session Management

Each login creates a new session record in the database. Sessions track:

- User agent
- IP address
- Creation and last used timestamps
- Expiration dates for access and refresh tokens

Sessions can be viewed and managed via the user profile endpoints.

## Security Considerations

**Password Storage**

Passwords are hashed using bcrypt. Plain text passwords are never stored.

**Token Storage**

Access tokens should be stored in memory. Storing tokens in localStorage or sessionStorage increases XSS risk. Refresh tokens are stored in HTTP-only cookies, inaccessible to JavaScript.

**Rate Limiting**

Authentication endpoints are rate-limited:

| Endpoint | Limit |
|----------|-------|
| `/auth/login` | 5 requests per minute per IP |
| `/auth/register` | 3 requests per hour per IP |

## Example: Authentication in Client Code

**JavaScript (fetch):**

```javascript
// Register
const registerResponse = await fetch('http://localhost:8000/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    username: 'john_doe',
    email: 'user@example.com',
    password: 'securePassword123'
  })
});
const { access_token } = await registerResponse.json();

// Store token in memory (not localStorage)
let accessToken = access_token;

// Authenticated request
const profileResponse = await fetch('http://localhost:8000/users/me', {
  headers: { 'Authorization': `Bearer ${accessToken}` }
});

// Refresh token (refresh_token cookie is sent automatically)
const refreshResponse = await fetch('http://localhost:8000/auth/refresh', {
  method: 'POST',
  credentials: 'include'
});
const { access_token: newAccessToken } = await refreshResponse.json();
accessToken = newAccessToken;
```

**Python (requests):**

```python
import requests

session = requests.Session()

# Register
response = session.post(
    "http://localhost:8000/auth/register",
    json={"username": "john_doe", "email": "user@example.com", "password": "securePassword123"}
)
token = response.json()["tokens"]["access_token"]

# Authenticated request
headers = {"Authorization": f"Bearer {token}"}
profile = session.get("http://localhost:8000/users/me", headers=headers)

# Refresh token (cookie handled automatically by session)
refresh = session.post("http://localhost:8000/auth/refresh")
new_token = refresh.json()["access_token"]
```

---

## Next Steps

After authentication, proceed to:

- [Records API](records.md) — uploading and managing recordings
- [Analytics API](analytics.md) — retrieving emotional data and calendar views
- [Achievements API](achievements.md) — user progress and rewards
- [Users API](users.md) — profile and session management