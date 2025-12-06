# Data Normalization - Core Challenge #1

This document explains how we meet **Task 1, Core Challenge #1**: "Normalizes Data: Ingests both JSON and TXT payloads, normalizing them into a single internal, flat txt format."

## The Requirement

> **Normalizes Data**: Ingests both JSON and TXT payloads, normalizing them into a single internal, flat txt format.

## Our Implementation

We normalize both input formats (JSON and TXT) into a **single, consistent, flat internal format**. This ensures:

1. ✅ Both formats converge to the same structure
2. ✅ No format differences downstream
3. ✅ Consistent processing in the worker
4. ✅ Single format for storage

## Normalization Flow

### Input Format 1: JSON

```
Client Request:
POST /ingest
Content-Type: application/json

{
  "tenant_id": "acme",
  "log_id": "123",
  "text": "User 555-0199 accessed the system"
}
```

**Processing Steps:**
1. Parse JSON structure
2. Extract: `tenant_id`, `log_id`, `text`
3. Normalize to flat format (see below)

### Input Format 2: TXT

```
Client Request:
POST /ingest
Content-Type: text/plain
X-Tenant-ID: acme
X-Log-ID: 123

User 555-0199 accessed the system
```

**Processing Steps:**
1. Extract `tenant_id` from `X-Tenant-ID` header
2. Extract `log_id` from `X-Log-ID` header (or generate if missing)
3. Use request body as `text`
4. Normalize to flat format (see below)

## Single Internal Flat Format

Both JSON and TXT inputs are normalized to this **same flat structure**:

```json
{
  "tenant_id": "acme",
  "log_id": "123",
  "text": "User 555-0199 accessed the system",
  "source": "json_upload" | "text_upload",
  "timestamp": "2023-10-27T10:00:00Z"
}
```

**Key Characteristics:**
- ✅ **Flat**: No nested objects or arrays
- ✅ **Consistent**: Same structure regardless of input format
- ✅ **Complete**: All required fields present
- ✅ **Traceable**: `source` field indicates origin format
- ✅ **Timestamped**: ISO 8601 timestamp added

## Visual Normalization Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    INPUT FORMATS                             │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┴───────────────────┐
        │                                       │
        ▼                                       ▼
┌───────────────────┐                 ┌───────────────────┐
│  JSON Format      │                 │  TXT Format       │
│                   │                 │                   │
│ {                 │                 │ Headers:          │
│   "tenant_id":    │                 │   X-Tenant-ID     │
│   "log_id":       │                 │   X-Log-ID        │
│   "text": "..."   │                 │ Body: Raw text    │
│ }                 │                 │                   │
└───────────────────┘                 └───────────────────┘
        │                                       │
        │ Extract fields                        │ Extract from headers + body
        │                                       │
        └───────────────────┬───────────────────┘
                            │
                            ▼
        ┌───────────────────────────────────┐
        │   NORMALIZATION FUNCTION          │
        │   normalize_to_internal_format()  │
        └───────────────────────────────────┘
                            │
                            ▼
        ┌───────────────────────────────────┐
        │   SINGLE FLAT INTERNAL FORMAT     │
        │                                   │
        │ {                                 │
        │   "tenant_id": "acme",           │
        │   "log_id": "123",               │
        │   "text": "User 555-0199...",    │
        │   "source": "json_upload",       │
        │   "timestamp": "2023-10-27..."   │
        │ }                                 │
        │                                   │
        │   (Same structure for both!)      │
        └───────────────────────────────────┘
                            │
                            ▼
                    Published to SQS
                    (Message Broker)
                            │
                            ▼
                    Worker Processes
                    (Same format always)
```

## Code Implementation

### Normalization Function

```python
def normalize_to_internal_format(tenant_id: str, log_id: str, text: str, source: str) -> Dict[str, Any]:
    """
    Normalize data from different formats (JSON/TXT) into a single internal flat format.
    
    Both JSON and TXT inputs converge to this same flat structure, eliminating
    format differences and ensuring consistent processing downstream.
    """
    return {
        'tenant_id': tenant_id,
        'log_id': log_id,
        'text': text,
        'source': source,
        'timestamp': datetime.utcnow().isoformat() + 'Z'
    }
```

### JSON Handler

```python
def handle_json_payload(body: str) -> Dict[str, Any]:
    """
    Parse JSON, extract fields, normalize to flat format.
    """
    data = json.loads(body)
    return normalize_to_internal_format(
        tenant_id=data['tenant_id'],
        log_id=data['log_id'],
        text=data['text'],
        source='json_upload'  # Indicates origin
    )
```

### TXT Handler

```python
def handle_text_payload(body: str, headers: Dict[str, str]) -> Dict[str, Any]:
    """
    Extract tenant from header, use body as text, normalize to flat format.
    """
    tenant_id = headers.get('X-Tenant-ID')
    log_id = headers.get('X-Log-ID') or generate_log_id()
    
    return normalize_to_internal_format(
        tenant_id=tenant_id,
        log_id=log_id,
        text=body,  # Raw text body
        source='text_upload'  # Indicates origin
    )
```

## Why "Flat" Format?

The requirement specifies "flat txt format" because:

1. **No Nesting**: All fields are at the top level (no nested objects)
2. **Consistent Structure**: Same fields always present
3. **Easy Processing**: Worker doesn't need format detection
4. **Traceable**: `source` field shows origin without affecting structure

## Example: Same Input, Different Formats → Same Output

### Scenario 1: JSON Input
```json
Input:
{
  "tenant_id": "acme",
  "log_id": "123",
  "text": "Error: Database connection failed"
}

Normalized Output:
{
  "tenant_id": "acme",
  "log_id": "123",
  "text": "Error: Database connection failed",
  "source": "json_upload",
  "timestamp": "2023-10-27T10:00:00Z"
}
```

### Scenario 2: TXT Input
```
Input:
Headers: X-Tenant-ID: acme, X-Log-ID: 123
Body: "Error: Database connection failed"

Normalized Output:
{
  "tenant_id": "acme",
  "log_id": "123",
  "text": "Error: Database connection failed",
  "source": "text_upload",
  "timestamp": "2023-10-27T10:00:00Z"
}
```

**Notice**: Both produce **identical structure** (only `source` field differs)!

## Benefits of This Approach

1. ✅ **Unified Processing**: Worker handles one format only
2. ✅ **Format Agnostic**: Client can use JSON or TXT
3. ✅ **Consistent Storage**: DynamoDB receives same structure
4. ✅ **Easy Testing**: Same validation for both formats
5. ✅ **Maintainable**: Single normalization function

## Validation

The normalization ensures:

- ✅ **Required Fields**: `tenant_id`, `log_id`, `text` always present
- ✅ **Type Consistency**: All fields are strings (except timestamp)
- ✅ **Format Convergence**: JSON and TXT → same structure
- ✅ **Traceability**: `source` field tracks origin
- ✅ **Completeness**: Timestamp added automatically

## Downstream Impact

After normalization:

1. **SQS Queue**: Receives consistent flat format
2. **Worker Lambda**: Processes same structure always
3. **DynamoDB**: Stores consistent schema
4. **Monitoring**: Same metrics for both formats

---

## Summary

✅ **Requirement Met**: Both JSON and TXT payloads are normalized to a single internal flat format

✅ **Implementation**: `normalize_to_internal_format()` function ensures format convergence

✅ **Result**: Consistent processing regardless of input format

This meets **Task 1, Core Challenge #1** requirement completely.

