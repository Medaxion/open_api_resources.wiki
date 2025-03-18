# Subject Matching Service (SMS)

The Subject Matching Service (SMS) wraps the Pulse Open API Find Case endpoint, adding configurable normalization and matching rule functionality.

## Request Format

- **HTTP Method:** `POST`
- **Content Type:** `application/json`

### Request Parameters

| Parameter             | Required | Description |
|-----------------------|----------|-------------|
| `api_token`           | **Yes**  | Pulse Open API authentication token. |
| `api_host`            | **Yes**  | Pulse API endpoint URL. |
| `pulse_location_ids`  | No       | Array of integers to limit matching to specific locations. |
| `normalizations`      | No       | Array of normalization keywords (see details below). |
| `singleton_match`     | No       | Boolean; defaults to `false`. If `true`, matching succeeds only if exactly one case matches. |
| `matching_rules`      | **Yes**  | Array of matching rule keywords (see below); evaluated in order. |
| `case_json`           | **Yes**  | JSON object representing a case with required metadata per matching rules. |

### Example Request

```json
{
  "api_token": "your_token",
  "api_host": "your_api_host",
  "pulse_location_ids": [1, 2, 3],
  "normalizations": ["remove_diacriticals", "to_upper"],
  "singleton_match": true,
  "matching_rules": ["FINDOS", "MRNDOS", "MRNFirstLastDOS"],
  "case_json": { 
    ... 
  }
}
```

---

## Normalizations

Normalizations temporarily modify inbound data to enhance matching accuracy. They do not affect data outside SMS.

| Normalization Keyword | Behavior | Affected Fields |
|-----------------------|----------|-----------------------|
| `remove_suffixes`     | Removes name suffixes: `jr.`, `sr.`, `iii` | First Name, Last Name |
| `remove_diacriticals` | Removes non-ASCII characters using regex: `[^\p{ASCII}]` | First Name, Last Name |
| `remove_spaces_and_special` | Removes special chars using regex: `/[^a-zA-Z0-9]/g` | First Name, Last Name |
| `remove_non_alpha`    | Removes non-alpha characters using regex: `/[^a-zA-Z ]/g` | First Name, Last Name |
| `sanitize_dob`        | Removes DOBs that are future-dated, greater than 100 years old, or equal to today | DOB |
| `remove_repeated_chars` | Removes repeated characters matching regex: `/(.)\1{1,}/g` | FIN, MRN |
| `to_upper`            | Converts all characters to uppercase | First Name, Last Name |
| `dob_blacklist`       | Clears DOB if matched: `9999-99-99`, `1900-01-01`, `0000-00-00` | DOB |
| `abbreviate_gender`   | Translates gender (`Male` → `M`, `Female` → `F`) or clears if not recognized | Gender |
| `mrn_fin_blacklist`   | Clears MRN/FIN fields matching any value: `AQ`, `Lap chole`, `Ex lap`, `EGD`, `Labor`, etc. | MRN, FIN |

---

## Matching Rules

Matching rules evaluate provided data against existing cases to find matches.

| Matching Rule Keyword        | Matching Criteria |
|------------------------------|-------------------|
| `FINDOS`                     | First initial, Last Name, Date of Surgery |
| `MRNDOS`                     | Patient MRN, Date of Surgery |
| `MRNFirstLastDOS`            | MRN, First Name, Last Name, Date of Surgery |
| `FINOnly`                    | Financial Identifier (FIN) only |
| `DOBFirstLastDOS`            | DOB, First Name, Last Name, Date of Surgery |
| `MRNOnly`                    | MRN only |
| `NameOnly`                   | First Name, Last Name |
| `LastNameDOB`                | Last Name, Date of Birth |
| `MRNLastNameDOB`             | MRN, Last Name, DOB |
| `LocationTagDOS`             | Location Tag, Date of Surgery |
| `PatientNumber`              | Patient Number |
| `DOSRoom`                    | Date of Surgery, Room |

## Response Format

- **Content Type:** `application/json`

### HTTP Response Codes

| Code | Meaning |
|------|---------|
| `200` | One or more matches found. |
| `400` | Invalid input (details provided in response). |
| `404` | No matching cases found. |

### Response Body

| Field                       | Description |
|-----------------------------|-------------|
| `error`                     | Error message, if applicable. |
| `matching_synthetic_case_ids` | Array of matching case IDs. |
| `normalizations`            | Normalizations applied. |
| `match_report`              | Detailed results for each rule. |

### Example Response

```json
{
  "error": "",
  "matching_synthetic_case_ids": ["prod-amg-1345"],
  "normalizations": ["remove_repeated_chars"],
  "match_report": [
    {
      "matching_rule": "intraop_dos_and_mrn",
      "is_success": true,
      "matching_synthetic_case_ids": ["prod-amg-1345"],
      "candidate_results": [
        {
          "synthetic_case_id": "prod-amg-1345",
          "is_match": false,
          "comparisons": [
            {
              "name": "intraop_dos",
              "inbound": {
                "path": "start_time",
                "raw": "2020-01-01",
                "normalized": "2020-01-01"
              },
              "candidate": {
                "path": "intraop-at",
                "raw": "2020-01-01",
                "normalized": "2020-01-01"
              },
              "is_match": true
            },
            {
              "name": "mrn",
              "inbound": {
                "path": "patient_number",
                "raw": "1234",
                "normalized": "1234"
              },
              "candidate": {
                "path": "patient.patient-number",
                "raw": "12355",
                "normalized": "1235"
              },
              "is_match": false
            }
          ]
        }
      ]
    }
  ]
}
```

## Matching Logic

Matching rules are applied sequentially to candidates returned from the initial Pulse Open API Find Case query. Matching rules stop evaluation after the first successful match if `singleton_match` is `true`; otherwise, evaluation continues. If no successful match is found, SMS returns `404 Not Found`.

