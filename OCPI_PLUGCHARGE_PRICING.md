# OCPI, Plug&Charge, and Dynamic Pricing Documentation

This document covers the OCPI roaming protocol implementation, Plug&Charge (ISO 15118) feature scaffolding, and dynamic pricing engine v1.

## OCPI (Open Charge Point Interface) Module

### Overview

OCPI enables roaming between different charge point networks. This implementation provides:
- Credential management for CPO/EMSP partnerships
- Location publishing for roaming networks
- Session and CDR (Charge Detail Record) sharing
- OCPI 2.2.1 compliant API endpoints

### Database Schema

#### ocpi_credentials
Stores authentication credentials for OCPI partners:
- `party_id` - Partner's party identifier
- `country_code` - ISO 3166-1 alpha-2 country code
- `role` - CPO, EMSP, HUB, NSP, or OTHER
- `token_a`, `token_b`, `token_c` - OCPI authentication tokens
- `url` - Partner's OCPI endpoint base URL
- `enabled` - Enable/disable partnership

#### ocpi_locations
Maps internal stations to OCPI location IDs:
- `station_id` - References stations table
- `ocpi_id` - Unique OCPI location identifier
- `publish_allowed` - Whether to share via OCPI
- `last_sync_at` - Last synchronization timestamp

#### ocpi_tariffs
OCPI tariff definitions:
- `ocpi_id` - Unique tariff identifier
- `currency` - ISO 4217 currency code
- `tariff_elements` - OCPI tariff structure (JSONB)
- `start_date_time`, `end_date_time` - Validity period

#### ocpi_sessions
Links internal sessions to OCPI session IDs for roaming:
- `session_id` - References charge_sessions table
- `ocpi_id` - OCPI session identifier
- `party_id`, `country_code` - Partner identification
- `status` - ACTIVE, COMPLETED, INVALID
- `cdr_token` - Token for CDR retrieval

#### ocpi_cdrs
Charge Detail Records for roaming sessions:
- `ocpi_session_id` - References ocpi_sessions
- `total_cost`, `total_energy`, `total_time` - Session totals
- `cdr_data` - Full OCPI CDR payload (JSONB)

### OCPI Endpoint

**Base URL:** `{SUPABASE_URL}/functions/v1/ocpi-endpoint`

#### Authentication

All requests must include an Authorization header:
```
Authorization: Token {your-token-a-or-token-b}
```

#### Endpoints

**GET /versions**
Returns supported OCPI versions:
```json
{
  "status_code": 1000,
  "status_message": "Success",
  "timestamp": "2024-01-01T12:00:00Z",
  "data": [
    {
      "version": "2.2.1",
      "url": "{base_url}/2.2.1"
    }
  ]
}
```

**GET /2.2.1/**
Returns available module endpoints:
```json
{
  "status_code": 1000,
  "data": {
    "version": "2.2.1",
    "endpoints": [
      {
        "identifier": "credentials",
        "role": "SENDER",
        "url": "{base_url}/2.2.1/credentials"
      },
      {
        "identifier": "locations",
        "role": "SENDER",
        "url": "{base_url}/2.2.1/locations"
      }
    ]
  }
}
```

**GET /2.2.1/locations**
Returns published charging locations

**GET /2.2.1/sessions**
Returns active and recent charging sessions

**GET /2.2.1/tariffs**
Returns pricing tariffs

### Admin Interface

Navigate to `/advanced` and select the "OCPI Integration" tab to:
- View configured OCPI credentials
- See OCPI endpoint URL for partner configuration
- Monitor connection status

### TODO: OCPI Implementation

#### Credentials Module
- Implement POST /credentials for registration handshake
- Add PUT /credentials for credential updates
- Support DELETE /credentials for unregistration

#### Locations Module
- Map internal station data to OCPI Location object format
- Include EVSEs and Connectors in proper OCPI structure
- Sync location updates to partners (push model)
- Handle GET by location_id for pull model

#### Sessions Module
- Implement PUT /sessions/{session_id} for remote start
- Add PATCH /sessions/{session_id} for charging parameters
- Support session status updates from roaming partners

#### CDRs Module
- Generate OCPI-compliant CDR when session completes
- POST CDRs to partner systems for roaming sessions
- Implement GET /cdrs/{cdr_id} for CDR retrieval

#### Tariffs Module
- Convert internal pricing rules to OCPI Tariff format
- Support TariffElements with price components
- Handle multiple currencies and tax rates

## Plug&Charge (ISO 15118)

### Overview

Plug&Charge enables automatic authentication and authorization using vehicle certificates. This is a feature-flagged scaffold for ISO 15118 support.

### Database Schema

#### feature_flags
Generic feature flag system:
- `feature_name` - Unique feature identifier
- `enabled` - Feature toggle
- `config` - Feature-specific configuration (JSONB)

Default flag created: `plug_and_charge` with ISO 15118 version in config

#### pnc_certificates
X.509 certificates for Plug&Charge:
- `certificate_type` - V2G (Vehicle to Grid), OEM, or MO (Mobility Operator)
- `certificate_data` - PEM encoded certificate
- `serial_number` - Certificate serial number
- `issuer` - Certificate authority
- `valid_from`, `valid_until` - Validity period
- `status` - VALID, EXPIRED, REVOKED

#### pnc_contracts
EMI3 (e-Mobility ID) contracts:
- `contract_id` - EMI3 contract identifier
- `emaid` - eMA ID (e.g., DE-ABC-123456-X)
- `certificate_id` - Associated certificate
- `provider_name` - Mobility service provider
- `status` - ACTIVE, SUSPENDED, TERMINATED
- `start_date`, `end_date` - Contract validity

#### pnc_authorization_cache
Authorization cache for performance:
- `emaid` - eMA ID to authorize
- `contract_id` - Associated contract
- `authorized` - Authorization result
- `reason` - Denial reason if not authorized
- `expires_at` - Cache expiration

### Helper Functions

**is_feature_enabled(org_id, feature_name)**
Check if a feature is enabled for an organization

**clean_expired_pnc_auth_cache()**
Remove expired authorization cache entries

### Admin Interface

Navigate to `/advanced` and select the "Feature Flags" tab to:
- Enable/disable Plug&Charge feature
- View feature configuration

### TODO: Plug&Charge Implementation

#### Certificate Management
- Implement certificate installation workflow
- Add certificate validation against root CA chain
- Support certificate update and renewal
- Handle certificate revocation checks (OCSP/CRL)

#### Contract Management
- Implement contract provisioning API
- Link contracts to user accounts
- Support contract lifecycle (activation, suspension, termination)
- Validate eMAID format and checksum

#### Authorization Flow
1. Vehicle presents certificate during charge session start
2. Extract eMAID from certificate
3. Check authorization cache first
4. If not cached, validate certificate chain
5. Look up contract status
6. Cache authorization result
7. Start or deny session based on result

#### ISO 15118 Protocol
- Implement SDP (Service Discovery Protocol) for IPv6 discovery
- Handle V2G messages (session setup, authorization, charging parameters)
- Support both AC and DC charging workflows
- Integrate with OCPP for backend communication

#### Security Considerations
- Store private keys in hardware security module (HSM)
- Implement certificate pinning
- Use TLS for all V2G communication
- Validate certificate chains properly
- Implement rate limiting on authorization attempts

## Dynamic Pricing Engine v1

### Overview

The dynamic pricing engine automatically adjusts charging rates based on configurable rules. Pricing is calculated when a session starts and saved as a snapshot.

### Database Schema

#### pricing_rules
Pricing rule definitions:
- `name` - Descriptive rule name
- `rule_type` - time_of_day, day_of_week, demand_based, seasonal, station_specific, connector_type
- `priority` - Higher values override lower (0-1000)
- `active` - Enable/disable rule
- `conditions` - Rule matching conditions (JSONB)
- `pricing_adjustments` - Price modifications (JSONB)
- `valid_from`, `valid_until` - Rule validity period

**Example Rule (Peak Hours):**
```json
{
  "name": "Peak Hours Premium",
  "rule_type": "time_of_day",
  "priority": 100,
  "conditions": {
    "start_hour": 17,
    "end_hour": 21
  },
  "pricing_adjustments": {
    "multiplier": 1.5
  }
}
```

**Example Rule (Demand-Based):**
```json
{
  "name": "High Demand Surcharge",
  "rule_type": "demand_based",
  "priority": 200,
  "conditions": {
    "threshold": 80
  },
  "pricing_adjustments": {
    "multiplier": 1.3
  }
}
```

#### pricing_snapshots
Per-session pricing capture:
- `session_id` - References charge_sessions (unique)
- `base_rate_kwh`, `base_rate_minute` - Base rates
- `applied_rules` - Array of rules that were applied (JSONB)
- `final_rate_kwh`, `final_rate_minute` - Calculated rates
- `discount_percent`, `surcharge_percent` - Additional adjustments
- `snapshot_at` - When pricing was calculated

#### demand_metrics
Real-time demand tracking:
- `station_id` - Station being measured
- `timestamp` - Measurement time
- `active_sessions` - Currently charging vehicles
- `available_connectors` - Free connectors
- `utilization_percent` - Station utilization (0-100)

### Pricing Calculation Function

**calculate_dynamic_pricing(org_id, station_id, connector_type, timestamp)**

Returns:
```json
{
  "base_rate_kwh": 0.30,
  "base_rate_minute": 0.02,
  "final_rate_kwh": 0.45,
  "final_rate_minute": 0.03,
  "multiplier": 1.5,
  "applied_rules": [
    {
      "rule_id": "uuid",
      "rule_name": "Peak Hours Premium",
      "rule_type": "time_of_day",
      "adjustment": 1.5
    }
  ]
}
```

### Edge Function

**POST /functions/v1/calculate-pricing**

Request:
```json
{
  "org_id": "uuid",
  "station_id": "uuid",
  "connector_type": "Type2"
}
```

Response: Same as function above

### Integration with Sessions

When a charge session is created:
1. Session is inserted into `charge_sessions`
2. Pricing is calculated using `calculate-pricing` edge function
3. Pricing snapshot is saved to `pricing_snapshots`
4. Session references the snapshot (for audit trail)
5. Final cost is calculated using snapshot rates when session ends

**Session Cost Calculation:**
```
total_cost = (energy_kwh * final_rate_kwh) + (duration_minutes * final_rate_minute)
```

### Admin Interface

Navigate to `/advanced` and select the "Dynamic Pricing" tab to:
- View all pricing rules
- See rule priority and status
- Enable/disable rules
- View rule types and multipliers

### Default Pricing Rules

Three default rules are created for each organization:

1. **Peak Hours Premium** (5 PM - 9 PM)
   - Priority: 100
   - Multiplier: 1.5x

2. **Off-Peak Discount** (12 AM - 6 AM)
   - Priority: 50
   - Multiplier: 0.7x

3. **High Demand Surcharge** (>80% utilization)
   - Priority: 200
   - Multiplier: 1.3x

### Demand Metrics Collection

**record_demand_metrics(org_id, station_id)**

Call this function periodically (every 5 minutes) to:
- Count active sessions per station
- Calculate utilization percentage
- Store metrics for demand-based pricing rules

### TODO: Dynamic Pricing Enhancements

#### Additional Rule Types
- **Seasonal Rules**: Summer vs winter pricing
- **Station-Specific**: Different rates per location
- **Connector-Type**: DC fast charging premium
- **Loyalty Tiers**: Discounts for frequent users
- **Event-Based**: Special pricing during events

#### Advanced Features
- **Price Forecasting**: Show predicted prices to users
- **Dynamic Base Rates**: Adjust base rate based on grid electricity cost
- **Load Balancing**: Lower prices on underutilized stations
- **Group Discounts**: Fleet operator pricing
- **Promotional Codes**: Temporary discount codes

#### Real-Time Updates
- Push pricing changes to active sessions
- Notify users of upcoming price changes
- Send alerts when better pricing is available nearby

#### Analytics
- Track pricing rule effectiveness
- A/B test different pricing strategies
- Revenue optimization recommendations
- Demand elasticity analysis

#### External Data Integration
- Grid load data for dynamic base rates
- Weather data for seasonal adjustments
- Event calendars for event-based pricing
- Traffic data for demand prediction

## Testing Checklist

### OCPI
- [ ] Register partner credentials
- [ ] Publish location to OCPI endpoint
- [ ] Retrieve locations via OCPI API
- [ ] Test token authentication
- [ ] Verify OCPI 2.2.1 compliance

### Plug&Charge
- [ ] Enable feature flag
- [ ] Import test certificate
- [ ] Create test contract
- [ ] Test authorization flow
- [ ] Verify cache expiration

### Dynamic Pricing
- [ ] Create custom pricing rule
- [ ] Verify rule priority ordering
- [ ] Test time-based pricing
- [ ] Test demand-based pricing
- [ ] Verify session snapshot creation
- [ ] Validate cost calculation

## Security Notes

- OCPI tokens must be kept secret
- Use HTTPS for all OCPI communication
- Validate partner credentials on every request
- PnC certificates require secure storage
- Pricing snapshots are immutable once created
- All tables have RLS enabled with proper policies
