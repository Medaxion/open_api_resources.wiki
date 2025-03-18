# Update Case Endpoint (`UpdateCase_v1`)

The **Update Case** endpoint updates existing cases by accepting new values for specific case elements. Updates are additive, and explicitly provided blank values (empty XML elements or JSON empty strings/null) replace existing values, provided they satisfy the model's validation constraints.

---

## HTTP Request

- **Method:** `PUT`
- **Content-Type:** `application/json` or `application/xml`

### URL Format

```http
PUT => X:{schedule_token}@{base_url}/open_api/v1/cases/{case_id}.(xml|json)
```
Replace `{case_id}` with the actual case identifier.

---

## Request Parameters

Parameters are as described in the [CreateCase documentation](CreateCase_v1).

### Elements Allowing Blank Updates

Blank values can replace current values for the following elements:
- `room`
- `postop-room`
- `number`
- `patient-number`
- `in-out-patient`
- `procedure`
- `diagnosis`
- `anesthetic-type`
- `height`
- `weight`

---

## Element Specifics (Different from CreateCase)

|Element|Required?|Notes and Constraints|
|---|---|---|
|**Location ID**|Conditionally Required|Required only if moving the case to a new location.|
|**Location Tag**|Conditionally Required|Optional unless moving to a new `location-tag`. Must align with a valid sysid for the location or the entire request will be rejected (`422`). An empty `location-tag` is often configured as the default for the 'base location' in Pulse.|
|**Status**|Optional|Valid values: `confirmed`, `unconfirmed`, or `cancelled`.|
|**cancellation-reason-sysid**|Optional|Updates cancellation reason when status is `cancelled`. Defaults to `facility_schedule_feed` if not explicitly provided.|


---

## Cancelling a Case

Sending `<status>cancelled</status>` sets the following:
- Status
- `cancelled_at` timestamp
- `cancellation_reason.sysid` defaults to "facility_schedule_feed" unless explicitly provided

### Cancellation Response Status Codes
- **200**: Cancellation successful
- **309**: Cannot cancel (case is in progress, already cancelled, or abandoned)

---

## Response

### HTTP Status Codes

| Response Code | Response Message                            |
|---------------|---------------------------------------------|
| `200`         | Case updated or cancelled successfully.     |
| `202`         | Accepted with minor issues (custom behavior).|
| `309`         | Case cannot be cancelled.                   |
| `312`         | Partially processed; invalid data ignored.¹ |
| `400`         | Error parsing JSON or XML request.          |
| `404`         | Case not found.                             |
| `422`         | Unprocessable entity (validation errors).   |

¹ The `312` status is returned if invalid data is sent but can be ignored, allowing partial updates. The response includes descriptions of affected (rejected) attributes.

---

### XML Response Example
```xml
<case>
  <id>1235</id>
  <synthetic-id>prod-gca-1235</synthetic-id>
</case>
```

### JSON Response Example
```json
{
  "case": {
    "id": "1235",
    "synthetic_id": "prod-gca-1235"
  }
}
```

---

## Important Notes

- Blank values must adhere strictly to validation constraints.
- Location updates require explicit location identifiers.
- Ensure correct formatting to prevent validation errors.

---

For additional assistance, please contact Medaxion support or refer to detailed documentation.

