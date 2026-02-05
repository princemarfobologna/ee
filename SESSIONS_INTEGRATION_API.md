# Sessions Integration API Documentation

## Overview

The WATTSC Sessions Integration API allows third-party systems to integrate with your EV charging platform. This REST API enables external applications to:

- List and monitor charging sessions in real-time
- Start new charging sessions programmatically
- Update session details and status
- Retrieve charging statistics and KPIs
- Access station and connector information

**Base URL:** `https://your-supabase-url.supabase.co/functions/v1/sessions-api`

## Authentication

All API requests require authentication using an API key. Include your API key in the request header:

```http
X-API-Key: wattsc_your_api_key_here
```

### Creating API Keys

API keys can be created from the Settings page in your WATTSC dashboard:

1. Navigate to **Settings > API Integration**
2. Click **Create API Key**
3. Configure:
   - **Name**: Descriptive name for the key
   - **Permissions**: Select required permissions
   - **Rate Limits**: Set hourly and daily limits
   - **Expiration**: Optional expiration date
4. Save and **copy the key immediately** (it won't be shown again)

### Permissions

API keys support granular permissions:

- `read_sessions` - View charging sessions
- `write_sessions` - Create and update sessions
- `delete_sessions` - Delete sessions
- `read_stations` - View stations and connectors

### Rate Limiting

Default rate limits:
- **1,000 requests per hour**
- **10,000 requests per day**

Custom limits can be configured per API key.

## Endpoints

### 1. List Sessions

Retrieve a paginated list of charging sessions.

**Endpoint:** `GET /sessions`

**Query Parameters:**
- `status` (optional) - Filter by status: `started`, `charging`, `completed`, `failed`, `stopped`
- `station_id` (optional) - Filter by station UUID
- `limit` (optional) - Results per page (default: 100, max: 500)
- `offset` (optional) - Pagination offset (default: 0)

**Example Request:**
```bash
curl -X GET \
  'https://your-supabase-url.supabase.co/functions/v1/sessions-api/sessions?status=charging&limit=50' \
  -H 'X-API-Key: wattsc_your_api_key_here'
```

**Example Response:**
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "org_id": "123e4567-e89b-12d3-a456-426614174000",
      "user_id": "789e4567-e89b-12d3-a456-426614174000",
      "station_id": "321e4567-e89b-12d3-a456-426614174000",
      "evse_id": "456e7890-e89b-12d3-a456-426614174000",
      "connector_id": "654e7890-e89b-12d3-a456-426614174000",
      "status": "charging",
      "start_time": "2024-02-05T10:30:00Z",
      "energy_kwh": 15.5,
      "cost": 7.75,
      "meter_start": 1000.0,
      "station": {
        "id": "321e4567-e89b-12d3-a456-426614174000",
        "name": "Downtown Charging Station",
        "address": "123 Main St",
        "city": "Casablanca",
        "lat": 33.5731,
        "lng": -7.5898
      },
      "connector": {
        "id": "654e7890-e89b-12d3-a456-426614174000",
        "connector_type": "Type2",
        "power_kw": 22.0
      },
      "created_at": "2024-02-05T10:30:00Z",
      "updated_at": "2024-02-05T11:45:00Z"
    }
  ],
  "pagination": {
    "total": 150,
    "limit": 50,
    "offset": 0
  }
}
```

### 2. Get Session Details

Retrieve detailed information about a specific session.

**Endpoint:** `GET /sessions/:id`

**Path Parameters:**
- `id` (required) - Session UUID

**Example Request:**
```bash
curl -X GET \
  'https://your-supabase-url.supabase.co/functions/v1/sessions-api/sessions/550e8400-e29b-41d4-a716-446655440000' \
  -H 'X-API-Key: wattsc_your_api_key_here'
```

**Example Response:**
```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "org_id": "123e4567-e89b-12d3-a456-426614174000",
    "station_id": "321e4567-e89b-12d3-a456-426614174000",
    "status": "completed",
    "start_time": "2024-02-05T10:30:00Z",
    "end_time": "2024-02-05T12:00:00Z",
    "energy_kwh": 25.8,
    "cost": 12.90,
    "duration_minutes": 90,
    "meter_start": 1000.0,
    "meter_end": 1025.8,
    "station": {
      "id": "321e4567-e89b-12d3-a456-426614174000",
      "name": "Downtown Charging Station",
      "address": "123 Main St",
      "city": "Casablanca"
    },
    "connector": {
      "id": "654e7890-e89b-12d3-a456-426614174000",
      "connector_type": "CCS",
      "power_kw": 50.0
    },
    "status_events": [
      {
        "id": "event-1",
        "session_id": "550e8400-e29b-41d4-a716-446655440000",
        "status": "started",
        "timestamp": "2024-02-05T10:30:00Z"
      },
      {
        "id": "event-2",
        "session_id": "550e8400-e29b-41d4-a716-446655440000",
        "status": "charging",
        "timestamp": "2024-02-05T10:31:00Z"
      },
      {
        "id": "event-3",
        "session_id": "550e8400-e29b-41d4-a716-446655440000",
        "status": "completed",
        "timestamp": "2024-02-05T12:00:00Z"
      }
    ],
    "payment": {
      "id": "payment-1",
      "status": "completed",
      "amount": 12.90,
      "currency": "MAD"
    }
  }
}
```

### 3. Start New Session

Create a new charging session.

**Endpoint:** `POST /sessions`

**Required Permission:** `write_sessions`

**Request Body:**
```json
{
  "connector_id": "654e7890-e89b-12d3-a456-426614174000",
  "user_id": "789e4567-e89b-12d3-a456-426614174000",
  "id_tag": "RFID-123456",
  "meter_start": 1000.0
}
```

**Field Descriptions:**
- `connector_id` (required) - UUID of the connector to use
- `user_id` (optional) - UUID of the user starting the session
- `id_tag` (optional) - RFID tag or authorization identifier
- `meter_start` (optional) - Initial meter reading in kWh (default: 0)

**Example Request:**
```bash
curl -X POST \
  'https://your-supabase-url.supabase.co/functions/v1/sessions-api/sessions' \
  -H 'X-API-Key: wattsc_your_api_key_here' \
  -H 'Content-Type: application/json' \
  -d '{
    "connector_id": "654e7890-e89b-12d3-a456-426614174000",
    "id_tag": "RFID-123456",
    "meter_start": 1000.0
  }'
```

**Example Response:**
```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "org_id": "123e4567-e89b-12d3-a456-426614174000",
    "station_id": "321e4567-e89b-12d3-a456-426614174000",
    "evse_id": "456e7890-e89b-12d3-a456-426614174000",
    "connector_id": "654e7890-e89b-12d3-a456-426614174000",
    "status": "started",
    "start_time": "2024-02-05T14:30:00Z",
    "energy_kwh": 0,
    "cost": 0,
    "meter_start": 1000.0,
    "created_at": "2024-02-05T14:30:00Z"
  }
}
```

### 4. Update Session

Update session details including status, energy, and cost.

**Endpoint:** `PATCH /sessions/:id` or `PUT /sessions/:id`

**Required Permission:** `write_sessions`

**Path Parameters:**
- `id` (required) - Session UUID

**Request Body:** (all fields optional)
```json
{
  "status": "completed",
  "end_time": "2024-02-05T15:30:00Z",
  "meter_end": 1025.8,
  "energy_kwh": 25.8,
  "cost": 12.90,
  "duration_minutes": 60
}
```

**Example Request:**
```bash
curl -X PATCH \
  'https://your-supabase-url.supabase.co/functions/v1/sessions-api/sessions/550e8400-e29b-41d4-a716-446655440000' \
  -H 'X-API-Key: wattsc_your_api_key_here' \
  -H 'Content-Type: application/json' \
  -d '{
    "status": "completed",
    "end_time": "2024-02-05T15:30:00Z",
    "meter_end": 1025.8,
    "energy_kwh": 25.8,
    "cost": 12.90
  }'
```

**Example Response:**
```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "status": "completed",
    "start_time": "2024-02-05T14:30:00Z",
    "end_time": "2024-02-05T15:30:00Z",
    "energy_kwh": 25.8,
    "cost": 12.90,
    "meter_start": 1000.0,
    "meter_end": 1025.8,
    "duration_minutes": 60,
    "updated_at": "2024-02-05T15:30:00Z"
  }
}
```

### 5. Delete Session

Delete a charging session.

**Endpoint:** `DELETE /sessions/:id`

**Required Permission:** `delete_sessions`

**Path Parameters:**
- `id` (required) - Session UUID

**Example Request:**
```bash
curl -X DELETE \
  'https://your-supabase-url.supabase.co/functions/v1/sessions-api/sessions/550e8400-e29b-41d4-a716-446655440000' \
  -H 'X-API-Key: wattsc_your_api_key_here'
```

**Example Response:**
```json
{
  "message": "Session deleted successfully"
}
```

### 6. List Stations

Retrieve all charging stations with their EVSEs and connectors.

**Endpoint:** `GET /stations`

**Required Permission:** `read_sessions` or `read_stations`

**Example Request:**
```bash
curl -X GET \
  'https://your-supabase-url.supabase.co/functions/v1/sessions-api/stations' \
  -H 'X-API-Key: wattsc_your_api_key_here'
```

**Example Response:**
```json
{
  "data": [
    {
      "id": "321e4567-e89b-12d3-a456-426614174000",
      "name": "Downtown Charging Station",
      "description": "Fast charging in city center",
      "address": "123 Main St",
      "city": "Casablanca",
      "country": "Morocco",
      "latitude": 33.5731,
      "longitude": -7.5898,
      "status": "available",
      "access_type": "public",
      "evses": [
        {
          "id": "456e7890-e89b-12d3-a456-426614174000",
          "evse_id": "EVSE-001",
          "status": "available",
          "connectors": [
            {
              "id": "654e7890-e89b-12d3-a456-426614174000",
              "connector_id": "CONN-001",
              "connector_type": "CCS",
              "power_kw": 50.0,
              "status": "available"
            },
            {
              "id": "654e7890-e89b-12d3-a456-426614174001",
              "connector_id": "CONN-002",
              "connector_type": "Type2",
              "power_kw": 22.0,
              "status": "occupied"
            }
          ]
        }
      ]
    }
  ]
}
```

### 7. Get Station Details

Retrieve detailed information about a specific station.

**Endpoint:** `GET /stations/:id`

**Required Permission:** `read_sessions` or `read_stations`

**Path Parameters:**
- `id` (required) - Station UUID

**Example Request:**
```bash
curl -X GET \
  'https://your-supabase-url.supabase.co/functions/v1/sessions-api/stations/321e4567-e89b-12d3-a456-426614174000' \
  -H 'X-API-Key: wattsc_your_api_key_here'
```

### 8. Get Statistics

Retrieve organization-wide charging statistics.

**Endpoint:** `GET /stats`

**Required Permission:** `read_sessions`

**Example Request:**
```bash
curl -X GET \
  'https://your-supabase-url.supabase.co/functions/v1/sessions-api/stats' \
  -H 'X-API-Key: wattsc_your_api_key_here'
```

**Example Response:**
```json
{
  "data": {
    "total_sessions": 1250,
    "active_sessions": 15,
    "completed_sessions": 1200,
    "total_energy_kwh": 32500.5,
    "total_revenue": 16250.25,
    "avg_energy_per_session": 27.1
  }
}
```

## Error Responses

All errors follow this format:

```json
{
  "error": "Error description"
}
```

### HTTP Status Codes

- `200 OK` - Request successful
- `201 Created` - Resource created successfully
- `400 Bad Request` - Invalid request parameters
- `401 Unauthorized` - Missing or invalid API key
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource not found
- `429 Too Many Requests` - Rate limit exceeded
- `500 Internal Server Error` - Server error

### Common Error Messages

**Missing API Key:**
```json
{
  "error": "Missing X-API-Key header"
}
```

**Invalid API Key:**
```json
{
  "error": "Invalid or expired API key"
}
```

**Permission Denied:**
```json
{
  "error": "Permission denied: write_sessions required"
}
```

**Rate Limit Exceeded:**
```json
{
  "error": "Daily rate limit exceeded"
}
```

## Integration Examples

### Python

```python
import requests
import json

API_BASE_URL = "https://your-supabase-url.supabase.co/functions/v1/sessions-api"
API_KEY = "wattsc_your_api_key_here"

headers = {
    "X-API-Key": API_KEY,
    "Content-Type": "application/json"
}

# List active sessions
response = requests.get(
    f"{API_BASE_URL}/sessions?status=charging",
    headers=headers
)
sessions = response.json()
print(f"Active sessions: {len(sessions['data'])}")

# Start new session
new_session = {
    "connector_id": "654e7890-e89b-12d3-a456-426614174000",
    "id_tag": "RFID-123456",
    "meter_start": 1000.0
}

response = requests.post(
    f"{API_BASE_URL}/sessions",
    headers=headers,
    json=new_session
)
session = response.json()
print(f"Created session: {session['data']['id']}")

# Update session
update = {
    "status": "completed",
    "energy_kwh": 25.8,
    "cost": 12.90
}

response = requests.patch(
    f"{API_BASE_URL}/sessions/{session['data']['id']}",
    headers=headers,
    json=update
)
print("Session updated successfully")
```

### Node.js

```javascript
const axios = require('axios');

const API_BASE_URL = 'https://your-supabase-url.supabase.co/functions/v1/sessions-api';
const API_KEY = 'wattsc_your_api_key_here';

const headers = {
  'X-API-Key': API_KEY,
  'Content-Type': 'application/json'
};

// List stations
async function getStations() {
  try {
    const response = await axios.get(`${API_BASE_URL}/stations`, { headers });
    console.log('Stations:', response.data.data);
    return response.data.data;
  } catch (error) {
    console.error('Error:', error.response?.data || error.message);
  }
}

// Start session
async function startSession(connectorId) {
  try {
    const response = await axios.post(
      `${API_BASE_URL}/sessions`,
      {
        connector_id: connectorId,
        meter_start: 1000.0
      },
      { headers }
    );
    console.log('Session started:', response.data.data.id);
    return response.data.data;
  } catch (error) {
    console.error('Error:', error.response?.data || error.message);
  }
}

// Get stats
async function getStats() {
  try {
    const response = await axios.get(`${API_BASE_URL}/stats`, { headers });
    console.log('Statistics:', response.data.data);
  } catch (error) {
    console.error('Error:', error.response?.data || error.message);
  }
}

// Run examples
(async () => {
  await getStations();
  await getStats();
})();
```

### cURL

```bash
#!/bin/bash

API_BASE_URL="https://your-supabase-url.supabase.co/functions/v1/sessions-api"
API_KEY="wattsc_your_api_key_here"

# List all sessions
curl -X GET "${API_BASE_URL}/sessions" \
  -H "X-API-Key: ${API_KEY}"

# Get statistics
curl -X GET "${API_BASE_URL}/stats" \
  -H "X-API-Key: ${API_KEY}"

# Start new session
curl -X POST "${API_BASE_URL}/sessions" \
  -H "X-API-Key: ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "connector_id": "654e7890-e89b-12d3-a456-426614174000",
    "meter_start": 1000.0
  }'
```

## Best Practices

### 1. Error Handling

Always implement proper error handling:

```javascript
try {
  const response = await fetch(url, options);
  if (!response.ok) {
    const error = await response.json();
    console.error('API Error:', error.error);
    // Handle specific error codes
    if (response.status === 429) {
      // Rate limit exceeded - implement backoff
    }
  }
  const data = await response.json();
  // Process data
} catch (error) {
  console.error('Network error:', error);
}
```

### 2. Rate Limit Management

Implement exponential backoff when rate limits are exceeded:

```javascript
async function apiCallWithRetry(url, options, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    const response = await fetch(url, options);

    if (response.status !== 429) {
      return response;
    }

    // Wait before retrying (exponential backoff)
    const waitTime = Math.pow(2, i) * 1000; // 1s, 2s, 4s
    await new Promise(resolve => setTimeout(resolve, waitTime));
  }

  throw new Error('Max retries exceeded');
}
```

### 3. Secure Key Storage

Never hardcode API keys in your source code:

```javascript
// ❌ Bad - hardcoded key
const API_KEY = 'wattsc_abc123...';

// ✅ Good - environment variable
const API_KEY = process.env.WATTSC_API_KEY;
```

### 4. Webhook Integration

Instead of polling for session updates, configure webhooks for real-time notifications (see Settings > Webhooks).

### 5. Pagination

Always handle pagination for large datasets:

```javascript
async function getAllSessions() {
  let allSessions = [];
  let offset = 0;
  const limit = 100;

  while (true) {
    const response = await fetch(
      `${API_BASE_URL}/sessions?limit=${limit}&offset=${offset}`,
      { headers }
    );
    const data = await response.json();

    allSessions = allSessions.concat(data.data);

    if (data.data.length < limit) {
      break; // No more results
    }

    offset += limit;
  }

  return allSessions;
}
```

## Support

For API support or questions:
- Email: support@wattsc.com
- Documentation: https://docs.wattsc.com
- Status Page: https://status.wattsc.com

## Changelog

### Version 1.0 (2024-02-05)
- Initial release
- Sessions CRUD operations
- Stations listing
- Statistics endpoint
- API key authentication
- Rate limiting
