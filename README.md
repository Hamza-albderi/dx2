# Text API

A simple Node.js API with two endpoints for storing and retrieving text using Neon PostgreSQL.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Start the server:
```bash
npm start
```

The server will run on port 3000 by default.

## API Endpoints

### 1. POST /api/texts
Save text to the database.

**Request:**
```json
{
  "text": "Your text here"
}
```

**Response:**
```json
{
  "id": 1,
  "content": "Your text here",
  "created_at": "2024-01-01T00:00:00.000Z"
}
```

### 2. GET /api/texts
Retrieve all texts from the database.

**Response:**
```json
[
  {
    "id": 1,
    "content": "Your text here",
    "created_at": "2024-01-01T00:00:00.000Z"
  }
]
```

## Testing with cURL

Save text:
```bash
curl -X POST https://dx-44t1.onrender.com/api/texts \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello, World!"}'
```

Get all texts:
```bash
curl https://dx-44t1.onrender.com/api/texts
```

## Deploy to Render

1. Push your code to a GitHub repository
2. Go to [render.com](https://render.com) and sign up/log in
3. Click "New +" and select "Web Service"
4. Connect your GitHub repository
5. Render will automatically detect the Node.js project using `render.yaml`
6. Click "Deploy Web Service"

Your API will be deployed and accessible at `https://dx-44t1.onrender.com`

**Note:** The database connection string is already configured in `db.js`. Make sure your Neon database is accessible from Render's network.
