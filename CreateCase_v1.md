# Create Case Endpoint (`CreateCase_v1`)

The **Create Case** endpoint explicitly and authoritatively creates new cases. The caller must first ensure the case does not already exist, or duplicate cases will result.

---

## HTTP Request

- **Method:** `POST`
- **Content-Type:** `application/json` or `application/xml`

### URL Format

```http
POST => X:{schedule_token}@{base_url}/open_api/v1/cases.(xml|json)
```

## Request Body

The request body can be sent in XML or JSON formats and must include specific required fields as detailed below.

### Complete XML Example

[See complete XML example here](#complete-xml-example)

### Complete JSON Example

[See complete JSON example here](#complete-json-example)

### Required and Optional Elements:

| Field                  | Type     | Required               | Notes and Constraints                                                                                                                                                   |
| ---------------------- | -------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `location_id`          | String   | ✅ Yes                  | Schema/customer-specific row ID. Contact Medaxion for your dictionary.                                                                                                  |
| `location_tag`         | String   | Conditionally Required | Schema/customer-specific sysid. Required if tags are configured for the specified location.                                                                             |
| `source`               | String   | Optional               | Auditing source description (e.g., "CPT Backfill").                                                                                                                     |
| `status`               | String   | Optional               | Default: `confirmed`. If set to `unconfirmed`, the case will not appear on the schedule board. Only valid value: `unconfirmed`.                                         |
| `start_time`           | Datetime | Preferred              | Future datetime (UTC required). Invalid or missing format sets case to `unconfirmed` at 00:00 today. See [Date and Datetime Formatting](#date-and-datetime-formatting). |
| `stop_time`            | Datetime | Optional               | Must be after `start_time`. Invalid formats or times before `start_time` will be rejected (422). See [Date and Datetime Formatting](#date-and-datetime-formatting).     |
| `number`               | String   | Optional (Recommended) | Unique case, FIN, or encounter number. Special characters must be XML/JSON encoded.                                                                                     |
| `patient_number`       | String   | Optional               | Patient MRN identifier; alphanumeric, 255 character limit.                                                                                                              |
| `patient_first_name`   | String   | ✅ Yes                  | Minimum two characters; alphanumeric.                                                                                                                                   |
| `patient_last_name`    | String   | ✅ Yes                  | Minimum two characters; alphanumeric.                                                                                                                                   |
| `patient_dob`          | Date     | Optional               | Format: YYYYMMDD. Invalid format results in a 400 error.                                                                                                                |
| `anesthetic_type`      | String   | Optional               | Schema-specific sysid; invalid sysids create a case with a warning (201).                                                                                               |
| `asa`                  | Integer  | Optional               | Acceptable values: `1-6`.                                                                                                                                               |
| `in_out_patient`       | String   | Optional               | Acceptable values: `IN`, `OUT`, `23h`.                                                                                                                                  |
| `room`                 | String   | Optional               | Schema-specific sysid; case-insensitive match required.                                                                                                                 |
| `postop_room`          | String   | Optional               | Alphanumeric, 5 characters max.                                                                                                                                         |
| `procedure`            | String   | Optional               | Human-readable procedure description.                                                                                                                                   |
| `diagnosis`            | String   | Optional               | Human-readable pre-surgical diagnosis description.                                                                                                                      |
| `phone`                | String   | Optional               | Formats: `(555) 555-5555`, `555-555-5555`, `5555555555`.                                                                                                                |
| `height`               | Integer  | Optional               | In centimeters; must be greater than 0.                                                                                                                                 |
| `weight`               | Integer  | Optional               | In grams; must be greater than 0.                                                                                                                                       |
| `language`             | String   | Optional               | [ISO 639-2](https://www.loc.gov/standards/iso639-2/php/code_list.php).                                                                                                  |
| `smoking_status`       | String   | Optional               | SNOMED codes only (e.g., `449868002`: Current every day smoker).                                                                                                        |
| `ethnicity`            | String   | Optional               | [CDCREC v1 ethnicity list](https://www.cdc.gov/phin/resources/vocabulary/index.html).                                                                                   |
| `race`                 | String   | Optional               | [CDCREC v1 race list](https://www.cdc.gov/phin/resources/vocabulary/index.html).                                                                                        |
| `email`                | String   | Optional               | Valid email format required.                                                                                                                                            |
| `ops_data`             | Array    | Optional               | Key-value pairs for non-clinical state information; supports "hidden" attribute to control UI visibility.                                                               |
| `billing_data`         | Array    | Optional               | Key-value pairs for billing-specific information; supports "hidden" attribute.                                                                                          |
| `no_current_allergies` | Boolean  | Optional               | Defaults to `false`; set to `true` after reconciliation if no allergies are reported.                                                                                   |
| `no_current_meds`      | Boolean  | Optional               | Defaults to `false`; set to `true` after reconciliation if no medications are reported.                                                                                 |
| `created_from`         | String   | Optional               | Only valid value for external API callers is `API`.                                                                                                                     |

## Response

### HTTP Status Codes

| Status Code | Description                               |
|-------------|-------------------------------------------|
| `201`       | Case created successfully (possible warnings included). |
| `400`       | Invalid request parameters.               |
| `422`       | Unprocessable entity (validation error).  |
| `401`       | Unauthorized (invalid credentials).       |

### Response Body

Returns identifiers for the created case:

```json
{
  "case_id": "12345",
  "synthetic_case_id": "prod-amg-12345",
  "warnings": []
}
```

### Response Attributes

| Attribute               | Type   | Description                         |
|-------------------------|--------|-------------------------------------|
| `case_id`               | String | Pulse-generated unique ID for the case. |
| `synthetic_case_id`     | String | Synthetic schema-based identifier. |
| `warnings`              | Array  | Validation warnings, if applicable. |

## Date and Datetime Formatting

Pulse stores all datetimes in UTC. Callers must format datetime elements with a timezone offset or represent them directly in UTC. Incorrectly formatted datetimes will be rejected with a validation error.

### Detailed Examples

- `<start-time type="datetime">2015-06-24T07:00:00-05:00</start-time>` stored as `2015-06-24 12:00:00 UTC`
- `<start-time type="datetime">2015-06-24T10:00:00Z</start-time>` stored as `2015-06-24 10:00:00 UTC`
- `<start-time type="datetime">Wed Jun 24 15:00:00 UTC 2015</start-time>` stored as `2015-06-24 15:00:00 UTC`
- `<start-time type="datetime">201506241700</start-time>` stored as `2015-06-24 17:00:00 UTC`

## Complete XML Example

```xml
<case>
  <location-id>232</location-id>
  <location-tag>Atrium</location-tag>
  <source>channel name</source>
  <emergency>true</emergency>
  <created-from>api</created-from>
  <status>unconfirmed</status>
  <number>21120</number>
  <patient-number>15041</patient-number>
  <procedure>Hemispherectomy</procedure>
  <diagnosis>TBI</diagnosis>
  <anesthetic-type>General</anesthetic-type>
  <asa>1</asa>
  <in-out-patient>IN</in-out-patient>
  <room>A1</room>
  <start-time type="datetime">20150505060000</start-time>
  <stop-time type="datetime">20150505080000</stop-time>
  <patient-first-name>John</patient-first-name>
  <patient-last-name>Doe</patient-last-name>
  <patient-dob type="datetime">19470616</patient-dob>
  <surgeon-first-name>Lanny</surgeon-first-name>
  <surgeon-last-name>Cutright</surgeon-last-name>
  <surgeon-npi>546362</surgeon-npi> 
  <skip-ad-hoc-surgeon-creation type="boolean">true</skip-ad-hoc-surgeon-creation>
  <provider-first-name>Ted</provider-first-name>
  <provider-last-name>Slicer</provider-last-name>
  <provider-npi>789624</provider-npi>
  <supervisor-first-name>Ben</supervisor-first-name>
  <supervisor-last-name>Bigboss</supervisor-last-name>
  <supervisor-npi>426987</supervisor-npi>
  <gender>M</gender>
  <height>180</height>
  <weight>86190</weight>
  <language>eng</language>
  <smoking-status>44986800</smoking-status>
  <ethnicity>2135-2</ethnicity>
  <race>2054-2</race>
  <email>SR@comcast.net</email>
  <phone>(303) 699-6681</phone>
  <postop-room>PO1</postop-room>
  <ops-data type="array">
    <ops-datum hidden="true">
      <key>Recurring Case</key>
      <value>RCR</value>
    </ops-datum>
    <ops-datum hidden="true">
      <key>qgenda_id</key>
      <value>1994234</value>
    </ops-datum>
  </ops-data>
  <billing-data type="array">
    <billing-datum hidden="true">
      <key>Recurring Case</key>
      <value>RCR</value>
    </billing-datum>
    <billing-datum hidden="true">
      <key>qgenda_id</key>
      <value>1994234</value>
    </billing-datum>
  </billing-data>
  <no-current-allergies></no-current-allergies>
  <no-current-meds></no-current-meds>
  <print-needed>true</print-needed>
</case>
```

## Complete JSON Example

```json
{
  "case":
  {
    "location_id": "232",
    "location_tag": "Atrium",
    "source": "channel name",
    "created_from": "api",
    "status": "unconfirmed",
    "number": "21120",
    "patient_number": "15041",
    "procedure": "Hemispherectomy",
    "diagnosis": "TBI",
    "anesthetic_type": "General",
    "asa": "1",
    "in_out_patient": "IN",
    "room": "A1",
    "start_time": "20150505060000",
    "stop_time": "20150505080000",
    "patient_first_name": "John",
    "patient_last_name": "Doe",
    "patient_dob": "19470616",
    "surgeon_first_name": "Lanny",
    "surgeon_last_name": "Cutright",
    "surgeon_npi": "546362",
    "skip_ad_hoc_surgeon_creation": true,
    "provider_first_name": "Ted",
    "provider_last_name": "Slicer",
    "provider_npi": "789624",
    "supervisor_first_name": "Ben",
    "supervisor_last_name": "Bigboss",
    "supervisor_npi": "426987",
    "gender": "M",
    "height": "180",
    "weight": "86190",
    "language": "eng",
    "smoking_status": "44986800",
    "ethnicity": "2135-2",
    "race": "2054-2",
    "email": "SR@comcast.net",
    "phone": "(303) 699-6681",
    "postop_room": "PO1",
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
    "no_current_allergies": "true",
    "no_current_meds": "true",
    "print_needed": "true"
  }
}
```

---

For further support, contact Medaxion support or refer to detailed documentation.

