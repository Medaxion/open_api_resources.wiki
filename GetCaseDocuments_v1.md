# Get Case Documents Endpoint

The **Get Case Documents** endpoint retrieves document metadata and time-limited, pre-signed S3 URLs for all documents associated with a case. This enables direct retrieval of original documents from S3 without base64 encoding overhead.

Documents returned include the current printed anesthesia record, captured images, executed forms, and printed encounter records (PACU Discharge and Post-op Rounding).

---

## HTTP Request

- **Method:** `GET`
- **Content-Type:** `application/json` or `application/xml`

### URL Format

```http
GET => X:{authorization_token}@{base_url}/open_api/v1/cases/{case_id}/case_documents.(xml|json)
```

### Path Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `case_id` | Yes | The numeric case ID |

---

## Response

### HTTP Status Codes

| Status Code | Description |
|-------------|-------------|
| `200` | Documents retrieved successfully. |
| `401` | Unauthorized - invalid or missing token. |
| `404` | Case not found. |
| `500` | Unexpected server error. |

### Response Structure

The response contains document metadata organized by type. Each document includes an `authenticated_url` field containing a pre-signed S3 URL for direct download.

**URL Expiration:**
- Printed cases and encounters: **60 seconds**
- Images and executable forms: **30 seconds**

#### Document Types

| Field | Description |
|-------|-------------|
| `current_printed_case` | The most recent full anesthesia record (PDF). Null if no printed record exists. |
| `images` | Array of captured images (photos, scanned documents). |
| `case_executable_forms` | Array of executed forms (consents, checklists). |
| `encounters` | Array of printed encounter records (PACU Discharge Note, Post-op Rounding only). |

---

## JSON Response Example

```json
{
  "case": {
    "id": 310125,
    "synthetic_case_id": "example-schema-310125",
    "current_printed_case": {
      "id": 12408,
      "synthetic_id": "example-schema-12408",
      "created_at": "2025-10-07T19:06:51Z",
      "updated_at": "2025-10-07T14:06:51-05:00",
      "authenticated_url": "https://example-site.medaxion.com/s3/production/example-schema/printed_cases/10000_19999/12408/pdf.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=...&X-Amz-Date=...&X-Amz-Expires=60&X-Amz-SignedHeaders=host&X-Amz-Signature=..."
    },
    "images": [
      {
        "id": 1976,
        "synthetic_id": "example-schema-1976",
        "sysid": "demographic_face_sheet",
        "label": "Demographic Face Sheet",
        "image_type": "document",
        "created_at": "2025-09-16T15:57:16Z",
        "updated_at": "2025-09-16T13:26:16-05:00",
        "included_in_billing_sheet": true,
        "display_in_case_perfection": true,
        "authenticated_url": "https://example-site.medaxion.com/s3/production/example-schema/case_images/0_9999/1976/original.jpeg?X-Amz-Expires=30&X-Amz-Date=...&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=...&X-Amz-SignedHeaders=host&X-Amz-Signature=..."
      }
    ],
    "case_executable_forms": [
      {
        "id": 1884,
        "synthetic_id": "example-schema-1884",
        "label": "Consent CCI",
        "sysid": "Consent_cci",
        "created_at": "2025-10-07T16:40:23Z",
        "updated_at": "2025-10-07T11:40:29-05:00",
        "attach_to_billing_sheet": true,
        "display_in_case_perfection": false,
        "authenticated_url": "https://example-site.medaxion.com/s3/production/example-schema/case_executable_forms/0_9999/1884/pdfupload.pdf?X-Amz-Expires=30&X-Amz-Date=...&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=...&X-Amz-SignedHeaders=host&X-Amz-Signature=..."
      }
    ],
    "encounters": [
      {
        "id": 12405,
        "synthetic_id": "example-schema-12405",
        "sysid": "discharge",
        "label": "Discharge",
        "encounter_type": "PACUDischargeNote",
        "encounter_id": 4641,
        "created_at": "2025-10-07T17:48:23Z",
        "updated_at": "2025-10-07T12:49:29-05:00",
        "authenticated_url": "https://example-site.medaxion.com/s3/production/example-schema/printed_cases/10000_19999/12405/pdf.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=...&X-Amz-Date=...&X-Amz-Expires=60&X-Amz-SignedHeaders=host&X-Amz-Signature=..."
      },
      {
        "id": 12404,
        "synthetic_id": "example-schema-12404",
        "sysid": "postop_inpatient_rounding",
        "label": "Day One",
        "encounter_type": "PostopRounding",
        "encounter_id": 4642,
        "created_at": "2025-10-07T17:48:55Z",
        "updated_at": "2025-10-07T12:49:29-05:00",
        "authenticated_url": "https://example-site.medaxion.com/s3/production/example-schema/printed_cases/10000_19999/12404/pdf.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=...&X-Amz-Date=...&X-Amz-Expires=60&X-Amz-SignedHeaders=host&X-Amz-Signature=..."
      }
    ]
  }
}
```

---

## XML Response Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<case>
  <id type="integer">310125</id>
  <synthetic-case-id>example-schema-310125</synthetic-case-id>
  <current-printed-case>
    <id type="integer">12408</id>
    <synthetic-id>example-schema-12408</synthetic-id>
    <created-at type="dateTime">2025-10-07T19:06:51Z</created-at>
    <updated-at>2025-10-07T14:06:51-05:00</updated-at>
    <authenticated-url>https://example-site.medaxion.com/s3/production/example-schema/printed_cases/10000_19999/12408/pdf.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&amp;X-Amz-Credential=...&amp;X-Amz-Date=...&amp;X-Amz-Expires=60&amp;X-Amz-SignedHeaders=host&amp;X-Amz-Signature=...</authenticated-url>
  </current-printed-case>
  <images type="array">
    <image>
      <id type="integer">1976</id>
      <synthetic-id>example-schema-1976</synthetic-id>
      <sysid>demographic_face_sheet</sysid>
      <label>Demographic Face Sheet</label>
      <image-type>document</image-type>
      <created-at type="dateTime">2025-09-16T15:57:16Z</created-at>
      <updated-at>2025-09-16T13:26:16-05:00</updated-at>
      <included-in-billing-sheet type="boolean">true</included-in-billing-sheet>
      <display-in-case-perfection type="boolean">true</display-in-case-perfection>
      <authenticated-url>https://example-site.medaxion.com/s3/production/example-schema/case_images/0_9999/1976/original.jpeg?X-Amz-Expires=30&amp;X-Amz-Date=...&amp;X-Amz-Algorithm=AWS4-HMAC-SHA256&amp;X-Amz-Credential=...&amp;X-Amz-SignedHeaders=host&amp;X-Amz-Signature=...</authenticated-url>
    </image>
  </images>
  <case-executable-forms type="array">
    <case-executable-form>
      <id type="integer">1884</id>
      <synthetic-id>example-schema-1884</synthetic-id>
      <label>Consent CCI</label>
      <sysid>Consent_cci</sysid>
      <created-at type="dateTime">2025-10-07T16:40:23Z</created-at>
      <updated-at>2025-10-07T11:40:29-05:00</updated-at>
      <attach-to-billing-sheet type="boolean">true</attach-to-billing-sheet>
      <display-in-case-perfection type="boolean">false</display-in-case-perfection>
      <authenticated-url>https://example-site.medaxion.com/s3/production/example-schema/case_executable_forms/0_9999/1884/pdfupload.pdf?X-Amz-Expires=30&amp;X-Amz-Date=...&amp;X-Amz-Algorithm=AWS4-HMAC-SHA256&amp;X-Amz-Credential=...&amp;X-Amz-SignedHeaders=host&amp;X-Amz-Signature=...</authenticated-url>
    </case-executable-form>
  </case-executable-forms>
  <encounters type="array">
    <encounter>
      <id type="integer">12405</id>
      <synthetic-id>example-schema-12405</synthetic-id>
      <sysid>discharge</sysid>
      <label>Discharge</label>
      <encounter-type>PACUDischargeNote</encounter-type>
      <encounter-id type="integer">4641</encounter-id>
      <created-at type="dateTime">2025-10-07T17:48:23Z</created-at>
      <updated-at>2025-10-07T12:49:29-05:00</updated-at>
      <authenticated-url>https://example-site.medaxion.com/s3/production/example-schema/printed_cases/10000_19999/12405/pdf.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&amp;X-Amz-Credential=...&amp;X-Amz-Date=...&amp;X-Amz-Expires=60&amp;X-Amz-SignedHeaders=host&amp;X-Amz-Signature=...</authenticated-url>
    </encounter>
    <encounter>
      <id type="integer">12404</id>
      <synthetic-id>example-schema-12404</synthetic-id>
      <sysid>postop_inpatient_rounding</sysid>
      <label>Day One</label>
      <encounter-type>PostopRounding</encounter-type>
      <encounter-id type="integer">4642</encounter-id>
      <created-at type="dateTime">2025-10-07T17:48:55Z</created-at>
      <updated-at>2025-10-07T12:49:29-05:00</updated-at>
      <authenticated-url>https://example-site.medaxion.com/s3/production/example-schema/printed_cases/10000_19999/12404/pdf.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&amp;X-Amz-Credential=...&amp;X-Amz-Date=...&amp;X-Amz-Expires=60&amp;X-Amz-SignedHeaders=host&amp;X-Amz-Signature=...</authenticated-url>
    </encounter>
  </encounters>
</case>
```

---

## Field Reference

### Current Printed Case

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Printed case record ID |
| `synthetic_id` | string | Schema-prefixed unique identifier |
| `created_at` | datetime | When the record was printed |
| `updated_at` | datetime | Last update timestamp |
| `authenticated_url` | string | Pre-signed S3 URL (60s expiry) |

### Images

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Image record ID |
| `synthetic_id` | string | Schema-prefixed unique identifier |
| `sysid` | string | Image label system identifier |
| `label` | string | Human-readable image label |
| `image_type` | string | Type classification (e.g., "document", "photo") |
| `created_at` | datetime | When the image was captured |
| `updated_at` | datetime | Last update timestamp |
| `included_in_billing_sheet` | boolean | Whether image is configured for billing sheet inclusion |
| `display_in_case_perfection` | boolean | Whether image displays in Case Perfection |
| `authenticated_url` | string | Pre-signed S3 URL (30s expiry) |

### Case Executable Forms

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Executable form record ID |
| `synthetic_id` | string | Schema-prefixed unique identifier |
| `label` | string | Form display label |
| `sysid` | string | Form system identifier |
| `created_at` | datetime | When the form was executed |
| `updated_at` | datetime | Last update timestamp |
| `attach_to_billing_sheet` | boolean | Whether form is configured for billing sheet attachment |
| `display_in_case_perfection` | boolean | Whether form displays in Case Perfection |
| `authenticated_url` | string | Pre-signed S3 URL (30s expiry) |

### Encounters

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Printed encounter record ID |
| `synthetic_id` | string | Schema-prefixed unique identifier |
| `sysid` | string | Encounter type system identifier |
| `label` | string | Encounter display label |
| `encounter_type` | string | Encounter class (`PACUDischargeNote` or `PostopRounding`) |
| `encounter_id` | integer | Source encounter record ID |
| `created_at` | datetime | When the encounter was created |
| `updated_at` | datetime | When the encounter was printed |
| `authenticated_url` | string | Pre-signed S3 URL (60s expiry) |

---

## Important Notes

- **URL Expiration**: Pre-signed URLs are time-limited. Fetch documents promptly after receiving the response. If a URL expires, call the endpoint again to obtain fresh URLs.
- **No Request Body**: Unlike most Open API endpoints, this is a GET request with no body — the case ID is specified in the URL path.
- **Encounters Limited**: Only PACU Discharge Note and Post-op Rounding encounter types with printed records are returned.
- **Empty Arrays**: If no documents exist for a category, an empty array is returned (images, case_executable_forms, encounters). The `current_printed_case` field will be null if no printed anesthesia record exists.

---

For further support, contact Medaxion support or refer to detailed documentation.
