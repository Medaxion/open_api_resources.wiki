# Subject Matching Service

The Subject Matching Service (SMS) wraps the Pulse Open API Find Case endpoint, adding configurable normalization and matching rule functionality.

### **Functional Endpoint**

```http
POST => {api_host}/v1/
```

### **Documentation Endpoints**

```http
GET => {api_host}/v1/normalizations => will return all implemented normalizations available 
GET => {api_host}/v1/matching_rules => will return all implemented matching rules and the fields addressed by each rule
```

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
  "matching_rules": ["reduce_on_first_last", "reduce_on_mrn"],
  "case_json": { 
    ... 
  }
}
```

---
## Normalizations

Normalizations temporarily modify field values from the `case_json` request to enhance matching accuracy. They do not affect data outside SMS.

**Important:** The normalizations operate on the actual JSON field names you provide in your `case_json` request. Some normalizations internally map these fields for processing (e.g., `number` is treated as FIN, `patient_number` as MRN, and `start_time` is used for DOS comparisons).

### Field Name Mapping Reference

| JSON Field (what you provide) | Internal Reference | Common Name |
|-------------------------------|-------------------|-------------|
| `number` | case_number | FIN |
| `patient_number` | patient_number | MRN |
| `patient_first_name` | patient_first_name | First Name |
| `patient_last_name` | patient_last_name | Last Name |
| `patient_dob` | patient_dob | DOB |
| `gender` | gender | Gender |
| `start_time` | intraop_dos, postop_dos, scheduled_dos | DOS (Date of Service) |

### Available Normalizations

| Normalization Keyword | Description | Affected JSON Fields | Notes |
|-----------------------|-------------|---------------------|-------|
| `remove_suffixes` | Removes name suffixes: `jr.`, `sr.`, `jr`, `sr`, `iii` | `patient_first_name`, `patient_last_name` | |
| `remove_diacriticals` | Removes diacritical marks (é→e, ñ→n) using Unicode NFD decomposition | `patient_first_name`, `patient_last_name` | Enables matching regardless of accent marks |
| `remove_spaces_and_special` | Removes all non-alphanumeric characters `/[^a-zA-Z0-9]/g` | `patient_first_name`, `patient_last_name` | |
| `remove_non_alpha` | Removes all non-alphabetic characters except spaces `/[^a-zA-Z ]/g` | `patient_first_name`, `patient_last_name` | |
| `sanitize_dob` | Clears DOBs that are: future-dated, >100 years old, or today's date | `patient_dob` | Returns empty string for invalid dates |
| `remove_repeated_chars` | Removes consecutive duplicate characters `/(.)\1{1,}/g` | `number`, `patient_number` | e.g., "1112223" → "123" |
| `to_upper` | Converts all letters to uppercase | `patient_first_name`, `patient_last_name` | |
| `dob_blacklist` | Clears DOB if it matches blacklisted values: `9999-99-99`, `1900-01-01`, `0000-00-00` | `patient_dob` | Common placeholder dates |
| `abbreviate_gender` | Translates: `Male`→`M`, `Female`→`F`; clears unrecognized values | `gender` | Standardizes gender format |
| `mrn_fin_blacklist` | Clears field if it matches blacklisted values (see list below) | `number`, `patient_number` | Removes common non-ID values |
| **`dos_from_datetimes`** | **Extracts date portion from datetime for DOS comparisons** | **`start_time`** | **REQUIRED for all DOS-related matching rules** |

### Critical Note on DOS Matching

The `dos_from_datetimes` normalization is **required** for any matching rule that references DOS (Date of Service). Without this normalization:
- The system will attempt to match the full datetime string from `start_time`
- DOS-based matching rules will likely fail
- The normalization extracts just the date portion (e.g., `2024-01-01` from `2024-01-01T07:33:06-05:00`)

### MRN/FIN Blacklist Values

The following values in `number` or `patient_number` fields will be cleared when using `mrn_fin_blacklist`:

Common medical procedures mistakenly entered as IDs:
- `AQ`, `Lap chole`, `Ex lap`, `EGD`, `Labor`, `C/S`, `CS`, `C Section`
- `COLONOSCOPY`, `ERCP`, `Cardioversion`, `IUP`
- `Repeat C-Section`, `0Repeat C-Section`, `Repeat C/S`, `Repeat CS`
- `Labor Epidural`, `L ESWL`, `R ESWL`, `Lap apy`
- `SAR`, `Tvugor`, `CLE`

Single digits and symbols often used as placeholders:
- `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`
- `?`, `?-`

### Example Usage

```json
{
  "normalizations": [
    "dos_from_datetimes",  // Required for DOS matching rules
    "remove_diacriticals",
    "to_upper",
    "mrn_fin_blacklist"
  ],
  "matching_rules": ["intraop_dos_and_fin"],
  "case_json": {
    "number": "12345",
    "start_time": "2024-01-01T07:33:06-05:00",
    "patient_first_name": "José",
    "patient_last_name": "García"
  }
}
```

In this example:
- `dos_from_datetimes` extracts "2024-01-01" from the `start_time` field
- `remove_diacriticals` converts "José García" to "Jose Garcia"
- `to_upper` converts to "JOSE GARCIA"
- The matching rule then uses the normalized date and FIN values for comparison
---

## Matching Rules

Matching rules evaluate provided data against existing cases to find matches.
NOTE: See the matching rules documentation endpoint shown above for the current active list of matching rules.

| Matching Rule Keyword | Description |
|-----------------------|-------------|
| `reduce_on_first_last` | First and Last names |
| `reduce_on_fin` | FIN |
| `reduce_on_first_last_dob` | First Name, Last Name, DOB |
| `reduce_on_first_last_dob_dos_scheduled` | First Name, Last Name, DOB, Scheduled DOS |
| `reduce_on_mrn` | MRN |
| `reduce_on_mrn_dos_scheduled` | MRN, Scheduled DOS |
| `reduce_on_ops_data_aux_uid` | Ops Data Aux UID |
| `reduce_on_ops_data_case_uid` | Ops Data Case UID |
| `reduce_on_fin_dos_intraop` | FIN, IntraOp DOS |
| `reduce_on_fin_dos_postop` | FIN, PostOp DOS |
| `reduce_on_fin_dos_scheduled` | FIN, Scheduled DOS |
| `reduce_on_first_last_dob_dos_intraop` | First Name, Last Name, DOB, IntraOp DOS |
| `reduce_on_first_last_dob_dos_post_op` | First Name, Last Name, DOB, PostOp DOS |
| `reduce_on_first_last_dos_intraop` | First Name, Last Name, IntraOp DOS |
| `reduce_on_first_last_dos_postop` | First Name, Last Name, PostOp DOS |
| `reduce_on_first_last_dos_scheduled` | First Name, Last Name, Scheduled DOS |
| `reduce_on_mrn_dos_intraop` | MRN, IntraOp DOS |
| `reduce_on_mrn_dos_postop` | MRN, PostOp DOS |
| `reduce_on_mrn_first_last_dob_dos_intraop_gender` | MRN, First Name, Last Name, DOB, IntraOp DOS, Gender |
| `reduce_on_mrn_first_last_dos_intraop_gender` | MRN, First Name, Last Name, IntraOp DOS, Gender, FIN |
| `reduce_on_mrn_first_last_gender_fin_dob` | MRN, First Name, Last Name, Gender, FIN, DOB |
| `reduce_on_mrn_first_last_fin_dob_dos_intraop` | MRN, First Name, Last Name, FIN, DOB, IntraOp DOS |
| `reduce_on_fin_first3_last3_dob_dos_intraop_gender` | FIN, first 3 letters of First Name, first 3 letters of Last Name, DOB, IntraOp DOS, Gender |
| `reduce_on_first_last_dob_dos_intraop_gender` | First Name, Last Name, DOB, IntraOp DOS, Gender |

---

## Response Format

- **Content Type:** `application/json`

### HTTP Response Codes

| Code | Meaning |
|------|---------|
| `200` | One or more matches found. |
| `400` | Invalid input (details provided in response). |
| `404` | No matching cases found. |

### Response Body

| Field | Description |
|-------|-------------|
| `error` | Error message, if applicable. |
| `matching_synthetic_case_ids` | Matching case IDs. |
| `normalizations` | Normalizations applied. |
| `match_report` | Detailed results for each rule. |

## Matching Logic

Matching rules are applied sequentially to candidates returned from the initial Pulse Open API Find Case query. Matching stops after the first successful match if `singleton_match` is `true`; otherwise, evaluation continues. SMS returns `404 Not Found` if no successful match is found.