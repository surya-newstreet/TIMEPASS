# ✅ NOTIFICATION ENGINE - FINAL TABLE DESIGN

## 📊 DATABASE ARCHITECTURE

### 🏢 Multi-Tenancy Strategy
```
✅ TENANT DATA ISOLATION (Per Speaker 2's requirement)

📁 Shared Schema: engine_control
   └── tenant_registry
   └── tenant_config  
   └── template_approvals

📁 Per-Tenant Schemas: tenant_{tenant_id}
   └── notification_requests
   └── notification_delivery_attempts
   └── activity_logs

Example:
- tenant_FEDERAL → stores Federal Bank's messages
- tenant_KVBANK → stores KV Bank's messages
- Complete data isolation ✅ No cross-tenant data leakage
```

---

## 📋 FINAL 6 TABLES

### 🔵 STATIC TABLES (Shared Schema: `engine_control`)

#### **1. tenant_registry**
**Purpose**: Master control - who can use the engine

| Column | Type | Description |
|--------|------|-------------|
| tenant_id | VARCHAR(50) PK | Unique identifier (e.g., "FEDERAL", "KVBANK") |
| tenant_name | VARCHAR(200) | Display name |
| status | ENUM | ACTIVE / BLOCKED / SUSPENDED |
| allowed_channels | JSON | ["EMAIL", "WHATSAPP", "SMS", "IN_APP"] |
| schema_name | VARCHAR(100) | tenant_FEDERAL, tenant_KVBANK |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

**⚠️ CRITICAL NOTE**: 
- Authentication/Authorization = **EXTERNAL** (UMS/IAM system)
- This table does **NOT** store credentials/API keys
- Engine receives **pre-authenticated** tenant_id in request headers
- This table only validates: "Is this tenant allowed to operate?"

---

#### **2. tenant_config**
**Purpose**: Complete configuration JSON per tenant

| Column | Type | Description |
|--------|------|-------------|
| tenant_id | VARCHAR(50) PK | References tenant_registry |
| config_json | JSONB | Full configuration (see structure below) |
| version | INT | For configuration versioning |
| updated_by | VARCHAR(100) | Admin user who updated |
| updated_at | TIMESTAMP | |

**✅ Without this table → Engine doesn't know:**
- Which providers to use (SES/Sendgrid/Meta)
- Where to send (endpoints)
- How to authenticate (credential refs)
- Fallback order
- Retry policy

---

#### **3. template_approvals**
**Purpose**: Gatekeeper for templates (combines registry + variants)

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT PK | Auto-increment |
| tenant_id | VARCHAR(50) | Which tenant owns this |
| template_id | VARCHAR(100) | Internal template ID |
| template_name | VARCHAR(200) | "OTP_EMAIL", "WELCOME_WA" |
| channel | ENUM | EMAIL / WHATSAPP / SMS / IN_APP |
| approval_status | ENUM | PENDING / APPROVED / REJECTED |
| vendor_template_mapping | JSON | Provider-specific IDs |
| created_at | TIMESTAMP | |
| approved_at | TIMESTAMP | |
| approved_by | VARCHAR(100) | |

**Vendor Template Mapping JSON**:
```json
{
  "META": "welcome_template_v2",
  "PINNACLE_DLT": "1107168286445133116",
  "SES": "federal-otp-email"
}
```

**Composite Unique Index**: `(tenant_id, template_id, channel)`

---

### 🟢 RUNTIME TABLES (Per-Tenant Schema: `tenant_{tenant_id}`)

#### **4. notification_requests**
**Purpose**: Master record for each message

| Column | Type | Description |
|--------|------|-------------|
| request_id | UUID PK | Unique message identifier |
| tenant_id | VARCHAR(50) | Always matches schema owner |
| channel | ENUM | EMAIL / WHATSAPP / SMS / IN_APP |
| template_id | VARCHAR(100) | References template_approvals |
| recipient | VARCHAR(255) | Email/phone/user_id |
| message_category | VARCHAR(50) | TRANSACTIONAL / MARKETING |
| payload | JSON | Template variables |
| status | ENUM | QUEUED → PROCESSING → SENT / FAILED |
| priority | INT | For future prioritization |
| created_at | TIMESTAMP | When request entered system |
| updated_at | TIMESTAMP | Last status change |

**Status Flow**:
```
QUEUED → PROCESSING → SENT
                   ↘ FAILED
```

---

#### **5. notification_delivery_attempts**
**Purpose**: Proof of retry/fallback logic

| Column | Type | Description |
|--------|------|-------------|
| attempt_id | BIGINT PK | Auto-increment |
| request_id | UUID FK | References notification_requests |
| attempt_number | INT | 1, 2, 3... |
| provider | VARCHAR(50) | SES, SENDGRID, META, PINNACLE |
| integration_id | VARCHAR(100) | From tenant_config |
| sender_identity | VARCHAR(255) | Actual sender used |
| vendor_request | JSON | Payload sent to vendor |
| vendor_response | JSON | Response from vendor |
| http_status | INT | 200, 400, 500... |
| status | ENUM | SUCCESS / FAILED / TIMEOUT |
| failure_reason | TEXT | Error message if failed |
| attempted_at | TIMESTAMP | When this attempt was made |
| response_time_ms | INT | Latency tracking |

**Example Flow**:
```
Attempt 1: Provider=SES, Status=TIMEOUT → Retry
Attempt 2: Provider=SENDGRID, Status=SUCCESS ✅
```

**✅ Without this table**: 
- Cannot prove fallback happened
- Cannot debug "why did it fail?"
- Cannot track vendor performance

---

#### **6. activity_logs**
**Purpose**: Step-by-step execution timeline

| Column | Type | Description |
|--------|------|-------------|
| log_id | BIGINT PK | Auto-increment |
| request_id | UUID | References notification_requests |
| timestamp | TIMESTAMP | When this event occurred |
| event_type | VARCHAR(50) | KAFKA_PUBLISHED, WORKER_CONSUMED, PROVIDER_SELECTED, etc. |
| component | VARCHAR(50) | intake-api, kafka-worker, provider-client |
| message | TEXT | Human-readable log |
| metadata | JSON | Additional context |
| severity | ENUM | INFO / WARNING / ERROR |

**Example Logs**:
```
[KAFKA_PUBLISHED] Request queued to intake_topic
[WORKER_CONSUMED] Worker-3 picked up message
[PROVIDER_SELECTED] Using SES (priority 1)
[VENDOR_TIMEOUT] SES timeout after 60s
[FALLBACK_TRIGGERED] Switching to Sendgrid
[DELIVERY_SUCCESS] Message sent via Sendgrid
```

**✅ Used for**:
- Debugging production issues
- Audit trail
- Tracing Kafka flow
- Performance monitoring

---

## 🗑️ REMOVED TABLES (Now in JSON)

These **4 tables** merged into `tenant_config.config_json`:

| ❌ Old Table | ✅ Now In JSON As |
|-------------|------------------|
| provider_endpoints | `providers` object |
| tenant_provider_integrations | `integrations` array |
| integration_sender_identities | `senders` object |
| tenant_channel_routing_rules | `routing` object |

**Why?**
- Static configuration data
- No normalization needed
- Faster lookups (1 JSON read vs 4 table joins)
- Easier to version/rollback

---

## 📄 TENANT_CONFIG JSON STRUCTURE

```json
{
  "tenant_id": "FEDERAL",
  "status": "ACTIVE",
  "allowed_channels": ["EMAIL", "WHATSAPP", "SMS", "IN_APP"],
  
  "defaults": {
    "timeout_ms": 60000,
    "retry_policy": {
      "max_attempts": 3,
      "backoff_seconds": [10, 30, 60]
    }
  },

  "providers": {
    "SES": {
      "endpoint": "https://email.us-east-1.amazonaws.com",
      "method": "POST",
      "headers": {"Content-Type": "application/x-www-form-urlencoded"},
      "auth_type": "AWS_SIG_V4",
      "region": "us-east-1"
    },
    "SENDGRID": {
      "endpoint": "https://api.sendgrid.com/v3/mail/send",
      "method": "POST",
      "headers": {"Content-Type": "application/json"},
      "auth_type": "BEARER_TOKEN"
    },
    "META": {
      "endpoint": "https://graph.facebook.com/v19.0/{phone_number_id}/messages",
      "method": "POST",
      "headers": {"Content-Type": "application/json"},
      "auth_type": "BEARER_TOKEN"
    },
    "PINNACLE": {
      "endpoint": "https://sms.pinnacle.in/api/send",
      "method": "POST",
      "headers": {"Content-Type": "application/json"},
      "auth_type": "API_KEY"
    }
  },

  "integrations": [
    {
      "id": "FEDERAL_EMAIL_SES",
      "channel": "EMAIL",
      "provider": "SES",
      "priority": 1,
      "credential_ref": "aws_ses_prod"
    },
    {
      "id": "FEDERAL_EMAIL_SENDGRID",
      "channel": "EMAIL",
      "provider": "SENDGRID",
      "priority": 2,
      "credential_ref": "sendgrid_api_key"
    },
    {
      "id": "FEDERAL_WA_META",
      "channel": "WHATSAPP",
      "provider": "META",
      "priority": 1,
      "credential_ref": "meta_whatsapp"
    },
    {
      "id": "FEDERAL_SMS_PINNACLE",
      "channel": "SMS",
      "provider": "PINNACLE",
      "priority": 1,
      "credential_ref": "pinnacle_sms"
    }
  ],

  "senders": {
    "FED_EMAIL_SUPPORT": {
      "value": "support@federal.com",
      "integration": "FEDERAL_EMAIL_SES"
    },
    "FED_EMAIL_HR": {
      "value": "hr@federal.com",
      "integration": "FEDERAL_EMAIL_SES"
    },
    "FED_EMAIL_MARKETING": {
      "value": "marketing@federal.com",
      "integration": "FEDERAL_EMAIL_SENDGRID"
    },
    "FED_WA_SUPPORT": {
      "value": "+919999999999",
      "phone_number_id": "111111111111",
      "integration": "FEDERAL_WA_META"
    },
    "FED_WA_FIELD_FORCE": {
      "value": "+918888888888",
      "phone_number_id": "222222222222",
      "integration": "FEDERAL_WA_META"
    },
    "FED_SMS_TXN": {
      "value": "FEDBNK",
      "integration": "FEDERAL_SMS_PINNACLE"
    },
    "FED_SMS_PROMO": {
      "value": "FEDPRM",
      "integration": "FEDERAL_SMS_PINNACLE"
    }
  },

  "routing": {
    "EMAIL": {
      "TRANSACTIONAL": {
        "integrations": ["FEDERAL_EMAIL_SES", "FEDERAL_EMAIL_SENDGRID"],
        "default_sender": "FED_EMAIL_SUPPORT"
      },
      "MARKETING": {
        "integrations": ["FEDERAL_EMAIL_SENDGRID"],
        "default_sender": "FED_EMAIL_MARKETING"
      }
    },
    "WHATSAPP": {
      "TRANSACTIONAL": {
        "integrations": ["FEDERAL_WA_META"],
        "default_sender": "FED_WA_SUPPORT"
      }
    },
    "SMS": {
      "TRANSACTIONAL": {
        "integrations": ["FEDERAL_SMS_PINNACLE"],
        "default_sender": "FED_SMS_TXN"
      },
      "MARKETING": {
        "integrations": ["FEDERAL_SMS_PINNACLE"],
        "default_sender": "FED_SMS_PROMO"
      }
    }
  },

  "error_codes": {
    "AUTH_001": "Invalid tenant credentials",
    "AUTH_002": "Tenant blocked",
    "TMPL_001": "Template not approved for tenant",
    "TMPL_002": "Template not found",
    "VENDOR_001": "Provider timeout",
    "VENDOR_002": "Provider rate limit exceeded",
    "VENDOR_003": "Invalid credentials",
    "ROUTE_001": "No integration available for channel"
  },

  "validations": {
    "max_recipients_per_request": 1000,
    "max_retries": 3,
    "max_payload_size_kb": 100,
    "required_fields": ["template_id", "recipient", "channel"]
  }
}
```

---

## 🔑 KEY PRINCIPLES

### ✅ Authentication/Authorization Model
```
┌─────────────────┐
│   Client App    │
│  (Federal Bank) │
└────────┬────────┘
         │ 1. Login
         ▼
┌─────────────────┐
│   UMS/IAM       │ ← External System (NOT part of engine)
│   (External)    │
└────────┬────────┘
         │ 2. Returns JWT with tenant_id
         ▼
┌─────────────────┐
│ Notification    │
│    Engine       │ ← Validates tenant_id exists in tenant_registry
│                 │ ← Checks if status = ACTIVE
└─────────────────┘
```

**Engine does NOT**:
- Store passwords/API keys for tenant authentication
- Generate tenant access tokens
- Handle user login

**Engine ONLY**:
- Receives pre-authenticated `tenant_id`
- Validates tenant is ACTIVE
- Loads their config JSON
- Executes message delivery

---

### ✅ Configuration Flow
```
Load tenant_config JSON → Find provider → Find sender → Call vendor
```

**Example**:
```
Request: Send EMAIL to user@example.com
         channel=EMAIL, category=TRANSACTIONAL

Step 1: Load FEDERAL's config JSON
Step 2: routing.EMAIL.TRANSACTIONAL → ["FEDERAL_EMAIL_SES", "FEDERAL_EMAIL_SENDGRID"]
Step 3: integrations[0] → FEDERAL_EMAIL_SES (priority 1)
Step 4: senders.FED_EMAIL_SUPPORT → support@federal.com
Step 5: providers.SES → https://email.us-east-1.amazonaws.com
Step 6: Call SES API
```

---

### ✅ Execution Flow
```
1. Request arrives → notification_requests (QUEUED)
2. Kafka worker picks up → activity_logs (WORKER_CONSUMED)
3. Try SES → notification_delivery_attempts (attempt 1)
4. SES timeout → notification_delivery_attempts (FAILED)
5. Fallback to Sendgrid → notification_delivery_attempts (attempt 2)
6. Sendgrid success → notification_requests (SENT)
```

---

## 📊 SUMMARY

| Aspect | Approach |
|--------|----------|
| **Total Tables** | 6 (down from 12) |
| **Static Config** | JSON (not normalized tables) |
| **Multi-tenancy** | Separate schemas per tenant |
| **Authentication** | External UMS/IAM (not engine's job) |
| **Retry/Fallback Proof** | notification_delivery_attempts |
| **Debug Trail** | activity_logs |
| **Template Control** | template_approvals (gatekeeper) |

---

## 🎯 ONE-LINE SUMMARY

**JSON = HOW TO SEND (config/settings)**  
**Tables = WHAT HAPPENED (execution/proof/tracking)**


calling external api at the start
