# PAPI Service API Documentation

## Overview

The **PAPI Service** is an orchestration layer that interacts with the **Pulse Open API**. It simplifies case management by determining the appropriate API calls required to create, update, or delete cases, removing the need for developers to handle multiple Pulse API endpoints manually.

PAPI accepts a **fully qualified case object**, processes it, and makes API calls to Pulse. The response aggregates the results of all executed API calls, providing a streamlined interface for managing case data.

---

## Request Format

### **Endpoint**

```http
POST => {api_host}/papi/v1/cases
```

### **Headers**
```http
Content-Type: application/json
Authorization: Bearer {api_token}
```

### **Request Body**
```json
{
  "case_json": {},
  "action": "create" | "update" | "delete",
  "api_host": "string",
  "api_token": "string"
}
```

#### **Required Fields for CRUD Operations**

| Action  | Required Fields |
|---------|----------------|
| **Create**  | `case.location_id`, `case.patient_first_name`, `case.patient_last_name` |
| **Update**  | `case.case_id` |
| **Delete**  | `case.case_id` |

---

## Case Object Structure

The `"case_json"` field must contain a **fully qualified case object**, structured as follows.  All  included sections (dictionaries) will be processed. For a description of which elements are required for unique use-cases (e.g., schedule, PAT enrichment, 'postop' case creation, or demographics / attachment feeds), please contact Medaxion.

```json
{
    "case":
    {
        "allergies":
        [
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
        "assignments_assistor":
        [
            {
                "assist_role_sysid": "2nd_attendance",
                "first_name": "George",
                "last_name": "Sands",
                "npi": "1680079396",
                "started_at": "2023-11-29T09:12:00"
            }
        ],
        "assignments_provider":
        [
            {
                "first_name": "Birdie",
                "last_name": "Collins",
                "npi": "1680079396",
                "started_at": "2023-11-29T09:12:00"
            }
        ],
        "assignments_supervisor":
        [
            {
                "first_name": "Proud",
                "last_name": "Jobe",
                "npi": "1194712907",
                "started_at": "2023-11-29T09:12:00"
            }
        ],
        "billing_data":
        [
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
        "billing_imports":
        [
            {
                "billing_account_number": "8675309",
                "billing_codes":
                [
                    {
                        "code": "AAAAA"
                    },
                    {
                        "code": "BBBBB",
                        "icd10_codes":
                        [
                            "G1",
                            "H2"
                        ],
                        "modifier_codes":
                        [
                            "1A",
                            "2B"
                        ]
                    }
                ],
                "cpts":
                [
                    {
                        "code": "11111"
                    },
                    {
                        "code": "22222",
                        "icd10_codes":
                        [
                            "D1",
                            "E2",
                            "F3"
                        ],
                        "modifier_codes":
                        [
                            "A1",
                            "B2",
                            "C3"
                        ]
                    }
                ],
                "custom_case_entries":
                [
                    {
                        "key": "Lorem",
                        "value": "Ipsum"
                    },
                    {
                        "key": "Foo",
                        "value": "Bar"
                    }
                ],
                "icd10_codes":
                [
                    "D1",
                    "E2",
                    "F3"
                ],
                "no_touch": true
            }
        ],
        "case_executable_forms":
        [
            {
                "executable_form_sysid": "Consent_cci",
                "executed_at": "2015-05-05 06:00:00 UTC",
                "pdf_bytes": "< BASE64-ENCODED-BYTES >"
            }
        ],
        "case_id": 134545,
        "case_items":
        [
            {
                "code": "4502",
                "code_system_sysid": "XXX",
                "comments":
                [
                    "Lorem Ipsum",
                    "Foo Bar"
                ],
                "end": "202107080242",
                "start": "202107080142",
                "value": "100"
            }
        ],
        "demographics_and_insurance_data":
        [
            {
                "key": "gt_relationship_to_patient",
                "value": "Self"
            }
        ],
        "diagnosis": "Osteoarthritis of right knee, unspecified osteoarthritis type",
        "email": "someone@somewhere.com",
        "emergency": "false",
        "ethnicity": "2135-2",
        "events":
        [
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
        "images":
        [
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
        "location_id": "370",
        "location_sensitive": false,
        "location_tag": "Atrium",
        "med_hx_items":
        [
            {
                "code": "704_7",
                "code_system_sysid": "preop_labs",
                "comments":
                [
                    "Lorem Ipsum",
                    "Foo Bar"
                ],
                "end": "202107080242",
                "start": "202107080142",
                "value": "0.04"
            }
        ],
        "medications":
        [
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
        "number": "1234456",
        "ops_data":
        [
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
        "patient_dob": "1947-01-28",
        "patient_first_name": "Tuna",
        "patient_last_name": "Casserole",
        "patient_number": "123456",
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
        "start_time": "2025-01-13T07:33:06-05:00",
        "status": "UNCONFIRMED",
        "stop_time": "2025-01-13T09:22:00-05:00",
        "surgeon_first_name": "Gordon",
        "surgeon_last_name": "Fisherman",
        "surgeon_npi": "8888888888",
        "weight": "86190"
    }
}```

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
| **`case_id`** | Pulse case ID associated with the request |
| **`requests`** | Array of responses from Pulse API calls |

Each request entry includes:
- **`http_method`**: API method used (e.g., `POST`, `PUT`)  
- **`endpoint`**: Pulse API endpoint targeted  
- **`metadata_type`**: Type of operation performed  
- **`payload_body`**: Data sent in the request  
- **`response_body`**: API response data  
- **`response_code`**: HTTP response code  

