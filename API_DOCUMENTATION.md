# Text API Documentation

**Base URL:** `https://dx-44t1.onrender.com`

**Content-Type:** `application/json`

---

## Endpoints

### 1. Save Text

Store a new text entry in the database.

**Endpoint:** `POST /api/texts`

**Request Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "text": "string (required)"
}
```

**Parameters:**
- `text` (string, required): The text content to store

**Success Response (201 Created):**
```json
{
  "id": 1,
  "content": "Hello, World!",
  "created_at": "2026-05-05T08:49:00.000Z"
}
```

**Error Response (400 Bad Request):**
```json
{
  "error": "Text is required"
}
```

**Error Response (500 Internal Server Error):**
```json
{
  "error": "Internal server error"
}
```

**Example Request:**
```bash
curl -X POST https://dx-44t1.onrender.com/api/texts \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello, World!"}'
```

---

### 2. Get All Texts

Retrieve all text entries from the database, ordered by creation date (newest first).

**Endpoint:** `GET /api/texts`

**Request Headers:**
```
Content-Type: application/json
```

**Success Response (200 OK):**
```json
[
  {
    "id": 2,
    "content": "Second text",
    "created_at": "2026-05-05T09:00:00.000Z"
  },
  {
    "id": 1,
    "content": "Hello, World!",
    "created_at": "2026-05-05T08:49:00.000Z"
  }
]
```

**Error Response (500 Internal Server Error):**
```json
{
  "error": "Internal server error"
}
```

**Example Request:**
```bash
curl https://dx-44t1.onrender.com/api/texts
```

---

## Data Models

### Text Object
```json
{
  "id": "integer (auto-generated)",
  "content": "string",
  "created_at": "string (ISO 8601 timestamp)"
}
```

---

## HTTP Status Codes

| Code | Description |
|------|-------------|
| 200  | Success |
| 201  | Created |
| 400  | Bad Request - Missing required fields |
| 500  | Internal Server Error |

---

## Notes

- No authentication is currently required
- The API automatically creates the database table on first run
- All timestamps are in UTC
- Texts are returned in descending order by creation date
