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

Normalizations temporarily modify inbound data to enhance matching accuracy. They do not affect data outside SMS.
NOTE: See the normalizations documentation endpoint shown above for the current active list of normalizations.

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