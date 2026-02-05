# CitrineOS Integration Guide

This document explains how to integrate your EV charging platform with CitrineOS for OCPP protocol support.

## Overview

The CitrineOS integration provides:
- Real-time connector status synchronization
- Remote start/stop charging commands
- Webhook notifications for charging events
- Automatic mapping between internal IDs and CitrineOS identifiers

## Architecture

### Components

1. **Database Tables**
   - `citrine_os_settings` - Organization-level configuration
   - `citrine_os_mappings` - ID mappings between systems
   - `citrine_os_events` - Event log from webhooks

2. **Edge Functions**
   - `citrineos-webhook` - Receives events from CitrineOS
   - `citrineos-sync` - Syncs connector statuses on demand
   - `citrineos-remote-start` - Initiates charging remotely
   - `citrineos-remote-stop` - Stops charging remotely

3. **Admin UI**
   - Settings configuration
   - Connector mapping management
   - Event monitoring

## Setup Instructions

### 1. Configure CitrineOS Settings

Navigate to `/citrineos` in your dashboard and configure:

- **API URL**: Your CitrineOS instance URL (e.g., `https://citrineos.example.com`)
- **API Key**: Authentication key for CitrineOS API
- **Webhook Secret**: Shared secret for webhook verification
- **Sync Interval**: How often to sync statuses (minutes)
- **Enabled**: Toggle integration on/off

### 2. Configure Webhook in CitrineOS

Set your CitrineOS instance to send webhooks to:

```
https://your-supabase-url.supabase.co/functions/v1/citrineos-webhook
```

Webhook payload format:
```json
{
  "org_id": "uuid-of-your-organization",
  "event_type": "status_notification",
  "citrine_id": "connector-id-in-citrineos",
  "webhook_secret": "your-webhook-secret",
  "payload": {
    "connector_status": "Available",
    "timestamp": "2024-01-01T12:00:00Z"
  }
}
```

### 3. Create Connector Mappings

Map your internal connector IDs to CitrineOS connector IDs in the Mappings tab:

1. Click "Add Mapping"
2. Select entity type (connector, evse, or station)
3. Enter your internal UUID
4. Enter the corresponding CitrineOS ID
5. Save

### 4. Test the Integration

1. Click "Sync Now" to test API connectivity
2. Check the Events tab for incoming webhooks
3. Monitor connector status updates in your stations view

## API Integration

### Remote Start Charging

```typescript
const response = await fetch(
  `${SUPABASE_URL}/functions/v1/citrineos-remote-start`,
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${SUPABASE_ANON_KEY}`,
    },
    body: JSON.stringify({
      org_id: 'your-org-id',
      connector_id: 'internal-connector-uuid',
      id_tag: 'optional-rfid-tag',
      charging_profile: { /* optional */ }
    })
  }
);
```

### Remote Stop Charging

```typescript
const response = await fetch(
  `${SUPABASE_URL}/functions/v1/citrineos-remote-stop`,
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${SUPABASE_ANON_KEY}`,
    },
    body: JSON.stringify({
      org_id: 'your-org-id',
      transaction_id: 'citrineos-transaction-id'
    })
  }
);
```

### Manual Status Sync

```typescript
const response = await fetch(
  `${SUPABASE_URL}/functions/v1/citrineos-sync`,
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${SUPABASE_ANON_KEY}`,
    },
    body: JSON.stringify({
      org_id: 'your-org-id'
    })
  }
);
```

## Environment Variables

The following environment variables are automatically configured in Supabase Edge Functions:

- `SUPABASE_URL` - Your Supabase project URL
- `SUPABASE_SERVICE_ROLE_KEY` - Service role key for database access

You do NOT need to manually configure these.

## TODO: CitrineOS API Implementation

The current implementation includes stub endpoints that need to be completed with actual CitrineOS API calls:

### Remote Start (`citrineos-remote-start/index.ts`)

**Current Endpoint**: `POST ${apiUrl}/ocpp/remotestart`

**TODO**:
1. Verify the correct CitrineOS API endpoint URL
2. Confirm request payload format matches CitrineOS OCPP specifications
3. Add proper error handling for OCPP-specific error codes
4. Implement retry logic for failed requests
5. Add transaction ID tracking in database

**Expected Request Format**:
```json
{
  "connectorId": "citrine-connector-id",
  "idTag": "optional-rfid-tag",
  "chargingProfile": {
    // OCPP 1.6/2.0 charging profile structure
  }
}
```

### Remote Stop (`citrineos-remote-stop/index.ts`)

**Current Endpoint**: `POST ${apiUrl}/ocpp/remotestop`

**TODO**:
1. Verify the correct CitrineOS API endpoint URL
2. Confirm request payload format matches CitrineOS OCPP specifications
3. Add proper error handling for OCPP-specific error codes
4. Implement retry logic for failed requests
5. Update session status in database after successful stop

**Expected Request Format**:
```json
{
  "transactionId": "citrine-transaction-id"
}
```

### Status Sync (`citrineos-sync/index.ts`)

**Current Endpoint**: `GET ${apiUrl}/api/connectors/${citrineId}/status`

**TODO**:
1. Verify the correct CitrineOS API endpoint for batch status retrieval
2. Optimize to fetch all statuses in one request instead of per-connector
3. Add support for EVSE-level and station-level status
4. Implement exponential backoff for rate limiting
5. Cache status results to reduce API calls

**Expected Response Format**:
```json
{
  "status": "Available|Occupied|Reserved|Unavailable|Faulted",
  "timestamp": "2024-01-01T12:00:00Z",
  "errorCode": "NoError",
  "info": "Additional status information"
}
```

### Webhook Receiver (`citrineos-webhook/index.ts`)

**Current Implementation**: Handles `status_notification` events

**TODO**:
1. Add support for additional OCPP message types:
   - `start_transaction` - Create charge session
   - `stop_transaction` - End charge session and record energy
   - `meter_values` - Update session with energy readings
   - `authorize` - Validate RFID tags
   - `boot_notification` - Station comes online
   - `heartbeat` - Keep-alive from stations
2. Implement message queuing for high-volume events
3. Add webhook signature verification using HMAC
4. Implement duplicate event detection
5. Add comprehensive error logging and alerting

**Additional Event Types to Support**:
```typescript
interface StartTransactionEvent {
  event_type: 'start_transaction';
  payload: {
    connector_id: string;
    id_tag: string;
    meter_start: number;
    timestamp: string;
  };
}

interface StopTransactionEvent {
  event_type: 'stop_transaction';
  payload: {
    transaction_id: string;
    meter_stop: number;
    timestamp: string;
    reason: string;
  };
}

interface MeterValuesEvent {
  event_type: 'meter_values';
  payload: {
    connector_id: string;
    transaction_id: string;
    meter_value: Array<{
      timestamp: string;
      sampled_value: Array<{
        value: string;
        measurand: string;
        unit: string;
      }>;
    }>;
  };
}
```

## Status Mapping

The integration maps CitrineOS statuses to internal statuses:

| CitrineOS Status | Internal Status |
|-----------------|----------------|
| Available       | available      |
| Occupied        | charging       |
| Reserved        | reserved       |
| Unavailable     | offline        |
| Faulted         | faulted        |

## Security Considerations

1. **API Keys**: Stored in database, never exposed to client
2. **Webhook Secret**: Validates incoming webhook requests
3. **Row Level Security**: Ensures organizations only access their own data
4. **Service Role**: Edge functions use elevated permissions for webhook processing

## Troubleshooting

### Webhook Not Receiving Events

1. Check CitrineOS webhook configuration
2. Verify webhook URL is correct
3. Check webhook secret matches
4. Review events table for errors

### Status Sync Failing

1. Verify API URL and key are correct
2. Check CitrineOS API is accessible
3. Confirm connector mappings exist
4. Review sync endpoint logs

### Remote Commands Not Working

1. Verify CitrineOS integration is enabled
2. Check connector has valid mapping
3. Confirm CitrineOS supports the command
4. Review edge function logs for errors

## Support

For CitrineOS-specific questions, refer to:
- CitrineOS Documentation: https://citrineos.github.io/
- OCPP Specification: https://www.openchargealliance.org/

For integration issues, check:
- Edge function logs in Supabase dashboard
- citrine_os_events table for error messages
- Network connectivity between services
