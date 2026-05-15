# PAPI Service API Documentation

## Overview

The **PAPI Service** is an orchestration layer that interacts with the **Pulse Open API**. It simplifies case management by automatically handling the complex sequence of API calls required for different stages of the case lifecycle, removing the need for developers to understand the underlying Rails OpenAPI orchestration patterns.

PAPI intelligently manages the order of operations required when:
- Creating new cases (establishing base case, then enriching with additional data)
- Updating existing cases at different lifecycle stages (scheduled, intraop, postop)
- Managing complex nested data structures that require specific API call sequences

PAPI accepts a **fully qualified case object**, determines the appropriate API calls and their sequence, executes them against Pulse, and returns an aggregated response of all operations performed.

### Integration with Subject Matching Service (SMS)

PAPI and SMS work together to provide comprehensive case management workflows:

**Common Integration Patterns:**
1. **No Match → Create**: When SMS returns no matches (`404`), use PAPI to create a new case
2. **Single Match → Update**: When SMS with `singleton_match: true` returns exactly one case, use the `case_id` with PAPI to update that specific case
3. **Multiple Matches → Batch Update**: When SMS with `singleton_match: false` returns multiple cases:
   - Iterate through the returned case array
   - Call PAPI serially for each `case_id` to update all matching cases
   - Or implement selection logic to determine which specific cases to update

**Typical Workflow Example:**
```
SMS search → No match (404) → PAPI create
SMS search → Single match → PAPI update with case_id
SMS search → Multiple matches → Loop through cases → PAPI update for each
```

---

## Request Format

### **Endpoint**

```http
POST => {api_host}/v1/
```

### **Headers**
```http
Content-Type: application/json
Authorization: Basic {base64({username}:{password})}
```

### **Request Body**
```json
{
  "case_json": {
    "case": {
      // Case object contents here
    }
  },
  "action": "create" | "update" | "delete",
  "api_host": "string",
  "api_token": "string"
}
```
**Important Note:** PAPI and SMS use identical `case_json` structures. This means you can:
- Use the same case object for both SMS matching and PAPI operations without modification
- Pass your complete case data between services seamlessly
- Maintain one consistent data structure across your entire workflow

#### **Required Fields for CRUD Operations**

| Field | Required | Description |
|-------|----------|-------------|
| `action` | **Yes** | Must be "create", "update", or "delete" |
| `api_host` | **Yes** | Pulse API endpoint URL |
| `api_token` | **Yes** | Pulse Open API authentication token |
| `case_json` | **Yes** | Contains the case object (see structure below) |

#### **Required Case Fields by Action**

| Action  | Required Fields | Highly Recommended Fields for Matching |
|---------|----------------|----------------------------------------|
| **Create**  | `case.location_id`, `case.patient_first_name`, `case.patient_last_name` | `case.number` (FIN), `case.patient_number` (MRN), `case.patient_dob`, `case.start_time` |
| **Update**  | `case.case_id` | Include matching fields to ensure correct case identification |
| **Delete**  | `case.case_id` | - |

**Note:** While updates and deletes require only `case_id`, including additional matching fields (MRN, FIN, DOB) is recommended as a safety measure to ensure you're modifying the correct case.

---

## Case Object Structure

The `"case_json"` field must contain a **fully qualified case object** wrapped in a `"case"` object, structured as follows. All included sections (dictionaries) will be processed. For a description of which elements are required for unique use-cases (e.g., schedule, PAT enrichment, 'postop' case creation, or demographics / attachment feeds), please contact Medaxion.

```json
{
  "case_json": {
    "case": {
        "allergies": [
            {
                "allergy_type": "419199007",
                "code": "4502",
                "name": "Flurbiprofen",
                "reaction": "271807003",
                "severity": "255604002",
                "status": "55561003"
            }
        ],
        "anesthetic_type": "GENERAL",
        "asa": "2",
        "assignments_assistor": [
            {
                "assist_role_sysid": "2nd_attendance",
                "first_name": "George",
                "last_name": "Sands",
                "npi": "1680079396",
                "started_at": "2023-11-29T09:12:00"
            }
        ],
        "assignments_provider": [
            {
                "first_name": "Birdie",
                "last_name": "Collins",
                "npi": "1680079396",
                "started_at": "2023-11-29T09:12:00"
            }
        ],
        "assignments_supervisor": [
            {
                "first_name": "Proud",
                "last_name": "Jobe",
                "npi": "1194712907",
                "started_at": "2023-11-29T09:12:00"
            }
        ],
        "billing_data": [
            {
                "hidden": "true",
                "key": "Recurring Case",
                "value": "RCR"
            },
            {
                "hidden": "true",
                "key": "qgenda_id",
                "value": "1994234"
            }
        ],
        "billing_imports": [
            {
                "billing_account_number": "8675309",
                "billing_codes": [
                    {
                        "code": "AAAAA"
                    },
                    {
                        "code": "BBBBB",
                        "icd10_codes": ["G1", "H2"],
                        "modifier_codes": ["1A", "2B"]
                    }
                ],
                "cpts": [
                    {
                        "code": "11111"
                    },
                    {
                        "code": "22222",
                        "icd10_codes": ["D1", "E2", "F3"],
                        "modifier_codes": ["A1", "B2", "C3"]
                    }
                ],
                "custom_case_entries": [
                    {
                        "key": "Lorem",
                        "value": "Ipsum"
                    },
                    {
                        "key": "Foo",
                        "value": "Bar"
                    }
                ],
                "icd10_codes": ["D1", "E2", "F3"],
                "no_touch": true
            }
        ],
        "case_executable_forms": [
            {
                "executable_form_sysid": "Consent_cci",
                "executed_at": "2015-05-05 06:00:00 UTC",
                "pdf_bytes": "< BASE64-ENCODED-BYTES >"
            }
        ],
        "case_id": 134545,  // Required for update/delete operations
        "case_items": [
            {
                "code": "4502",
                "code_system_sysid": "XXX",
                "comments": ["Lorem Ipsum", "Foo Bar"],
                "end": "202107080242",
                "start": "202107080142",
                "value": "100"
            }
        ],
        "demographics_and_insurance_data": [
            {
                "key": "gt_relationship_to_patient",
                "value": "Self"
            }
        ],
        "diagnosis": "Osteoarthritis of right knee, unspecified osteoarthritis type",
        "email": "someone@somewhere.com",
        "emergency": "false",
        "ethnicity": "2135-2",
        "events": [
            {
                "event_type_sysid": "anesthesia_start",
                "performed_at": "2023-11-29T09:12:00"
            },
            {
                "event_type_sysid": "anesthesia_stop",
                "performed_at": "2023-11-29T11:13:00"
            }
        ],
        "gender": "F",
        "height": "180",
        "images": [
            {
                "image_attributes": "loose tooth, missing tooth,top",
                "image_bytes": "<BASE64-ENCODED-BYTES>",
                "image_label_sysid": "hipaa",
                "notes": "These are some notes.",
                "taken_at": "2015-05-05 06:00:00 UTC"
            }
        ],
        "in_out_patient": "OUT",
        "language": "eng",
        "location_id": "370",  // Required for create operations
        "location_sensitive": false,
        "location_tag": "Atrium",
        "med_hx_items": [
            {
                "code": "704_7",
                "code_system_sysid": "preop_labs",
                "comments": ["Lorem Ipsum", "Foo Bar"],
                "end": "202107080242",
                "start": "202107080142",
                "value": "0.04"
            }
        ],
        "medications": [
            {
                "administration_unit": "mg",
                "code": "1191",
                "dose": "81.0",
                "dose_unit": "mg",
                "instructions": "81 mg ORAL DAILY",
                "last_taken": "2023-12-15",
                "name": "aspirin 81 MG Chewable Tablet [Bayer Aspirin]",
                "route": "C38288",
                "signatura": "Twice a day",
                "start_date": "2024-06-26",
                "status": "active",
                "time_last_taken": "15:00"
            }
        ],
        "no_current_allergies": true,
        "no_current_meds": true,
        "number": "1234456",  // FIN - Highly recommended for matching
        "ops_data": [
            {
                "hidden": "true",
                "key": "Recurring Case",
                "value": "RCR"
            },
            {
                "hidden": "true",
                "key": "qgenda_id",
                "value": "1994234"
            }
        ],
        "patient_dob": "1947-01-28",  // Highly recommended for matching
        "patient_first_name": "Tuna",  // Required for create operations
        "patient_last_name": "Casserole",  // Required for create operations
        "patient_number": "123456",  // MRN - Highly recommended for matching
        "phone": "(919) 919-9199",
        "postop_room": "P01",
        "print_needed": true,
        "procedure": "RIGHT TOTAL KNEE REPLACEMENT (Right: Knee)",
        "provider_first_name": "Proud",
        "provider_last_name": "Jobe",
        "provider_npi": "9999999999",
        "race": "2054-2",
        "room": "MOR 03",
        "smoking_status": "44986800",
        "source": "AC HCA Case Handler",
        "start_time": "2025-01-13T07:33:06-05:00",  // Highly recommended for matching
        "status": "UNCONFIRMED",
        "stop_time": "2025-01-13T09:22:00-05:00",
        "surgeon_first_name": "Gordon",
        "surgeon_last_name": "Fisherman",
        "surgeon_npi": "8888888888",
        "weight": "86190"
    }
  }
}
```

---

## Response Format

PAPI's response provides a consolidated view of all API calls made to Pulse, including the highest HTTP status code encountered.

### **Response Body Example**

```json
{
  "max_status_code": 204,
  "case_id": 123455,
  "requests": [
    {
      "http_method": "PUT",
      "endpoint": "/open_api/v1/cases/123455/billing_imports",
      "metadata_type": "billing_imports",
      "payload_body": { "billing_account_number": "8675309" },
      "response_body": { "message": "Updated successfully" },
      "response_code": 204
    }
  ]
}
```

### **Response Fields**

| Field | Description |
|-------|------------|
| **`max_status_code`** | Highest HTTP status code returned from Pulse |
| **`case_id`** | Pulse case ID (returned for all operations: create, update, and delete) |
| **`requests`** | Array of responses from Pulse API calls |

Each request entry includes:
- **`http_method`**: API method used (e.g., `POST`, `PUT`)  
- **`endpoint`**: Pulse API endpoint targeted  
- **`metadata_type`**: Type of operation performed  
- **`payload_body`**: Data sent in the request  
- **`response_body`**: API response data  
- **`response_code`**: HTTP response code