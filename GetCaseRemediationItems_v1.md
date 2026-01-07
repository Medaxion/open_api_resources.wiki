# Get Case Remediation Items Endpoint

The **Get Case Remediation Items** endpoint retrieves remediation assignments and notes associated with a case. Results are presented in reverse chronological order. This endpoint is used for RTP (Return to Provider) workflows and case perfection processes.

---

## HTTP Request

- **Method:** `GET`
- **Content-Type:** `application/json` or `application/xml`

### URL Format

```http
GET => X:{schedule_token}@{base_url}/open_api/v1/cases/:case_id/case_remediation_items.(xml|json)
```

---

## Response

### HTTP Status Codes

| Status Code | Description                               |
|------------|-------------------------------------------|
| `200`      | Success.                                  |
| `404`      | Case not found.                           |
| `500`      | Something unexpected happened.            |

### XML Response Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<remediation-items type="array">
  <remediation-item>
    <case-remediation-assignment>
      <id type="integer">436</id>
      <synthetic-id>database-unnamed-436</synthetic-id>
      <assigned-by>Alberstadt, Paul</assigned-by>
      <created-at>2022-02-22T13:56:52-06:00</created-at>
      <status>active</status>
      <user>
        <id type="integer">5126</id>
        <synthetic-id>database-unnamed-5126</synthetic-id>
        <first-name>Paul</first-name>
        <last-name>Alberstadt</last-name>
      </user>
      <case-remediation-notes type="array">
        <case-remediation-note>
          <id type="integer">638</id>
          <synthetic-id>database-unnamed-638</synthetic-id>
          <amended-note-required nil="true" />
          <remediation-note-reasons type="array" />
          <body>A note on the assigment</body>
          <billing_queue>nil</billing_queue>
          <created-by>Test10-CLSMITHSON, Paul</created-by>
          <created-at>2022-12-05T16:20:17-06:00</created-at>
        </case-remediation-note>
        <case-remediation-note>
          <id type="integer">618</id>
          <synthetic-id>database-unnamed-618</synthetic-id>
          <amended-note-required type="boolean">true</amended-note-required>
          <remediation-note-reasons type="array">
            <remediation-note-reason>
              <sysid>DX MISSING</sysid>
              <syslabel>DX MISSING</syslabel>
            </remediation-note-reason>
          </remediation-note-reasons>
          <body>test</body>
          <billing_queue>nil</billing_queue>
          <created-by>Alberstadt, Paul</created-by>
          <created-at>2022-02-22T13:56:52-06:00</created-at>
        </case-remediation-note>
      </case-remediation-notes>
      <case-changes type="array">
        <case-change>
          <timestamp>2022-02-22T13:57:04-06:00</timestamp>
          <title>Print</title>
          <action>print</action>
          <auditable-type>Case</auditable-type>
          <value>completed by web queue</value>
          <previous-value nil="true" />
        </case-change>
        <case-change>
          <timestamp>2022-02-22T13:57:48-06:00</timestamp>
          <title>Asa</title>
          <action>update</action>
          <auditable-type>Case</auditable-type>
          <value>1</value>
          <previous-value></previous-value>
        </case-change>
        <case-change>
          <timestamp>2022-02-22T13:57:48-06:00</timestamp>
          <title>Hold for rounds</title>
          <action>update</action>
          <auditable-type>Case</auditable-type>
          <value>false</value>
          <previous-value>true</previous-value>
        </case-change>
        <case-change>
          <timestamp>2022-02-22T13:57:55-06:00</timestamp>
          <title>Patient phone</title>
          <action>update</action>
          <auditable-type>Patient</auditable-type>
          <value>5678901234</value>
          <previous-value></previous-value>
        </case-change>
        <case-change>
          <timestamp>2022-02-22T13:58:05-06:00</timestamp>
          <title>Height</title>
          <action>update</action>
          <auditable-type>Case</auditable-type>
          <value>193.0</value>
          <previous-value></previous-value>
        </case-change>
        <case-change>
          <timestamp>2022-02-22T13:58:05-06:00</timestamp>
          <title>Weight</title>
          <action>update</action>
          <auditable-type>Case</auditable-type>
          <value>75749.9</value>
          <previous-value></previous-value>
        </case-change>
        <case-change>
          <timestamp>2022-02-22T13:58:14-06:00</timestamp>
          <title>Patient email</title>
          <action>update</action>
          <auditable-type>Patient</auditable-type>
          <value>test@test.com</value>
          <previous-value></previous-value>
        </case-change>
        <case-change>
          <timestamp>2022-02-22T13:58:40-06:00</timestamp>
          <title>Case - Paul: Each Data Type: Free Text</title>
          <action>create</action>
          <auditable-type>CaseItem</auditable-type>
          <value>test</value>
          <previous-value nil="true" />
        </case-change>
      </case-changes>
    </case-remediation-assignment>
  </remediation-item>
  <remediation-item>
    <case-remediation-note>
      <id type="integer">617</id>
      <synthetic-id>database-unnamed-617</synthetic-id>
      <amended-note-required nil="true" />
      <remediation-note-reasons type="array" />
      <body>just do it</body>
      <billing_queue>nil</billing_queue>
      <created-by>Alberstadt, Paul</created-by>
      <created-at>2022-02-22T13:56:51-06:00</created-at>
    </case-remediation-note>
  </remediation-item>
</remediation-items>
```

### JSON Response Example

```json
{
  "remediation_items": [
    {
      "case_remediation_assignment": {
        "id": 436,
        "synthetic_id": "database-unnamed-436",
        "assigned_by": "Alberstadt, Paul",
        "created_at": "2022-02-22T13:56:52-06:00",
        "status": "active",
        "user": {
          "id": 5126,
          "synthetic_id": "database-unnamed-5126",
          "first_name": "Paul",
          "last_name": "Alberstadt"
        },
        "case_remediation_notes": [
          {
            "id": 638,
            "synthetic_id": "database-unnamed-638",
            "amended_note_required": null,
            "remediation_note_reasons": [],
            "body": "A note on the assigment",
            "billing_queue": null,
            "created_by": "Test10-CLSMITHSON, Paul",
            "created_at": "2022-12-05T16:20:17-06:00"
          },
          {
            "id": 618,
            "synthetic_id": "database-unnamed-618",
            "amended_note_required": true,
            "remediation_note_reasons": [
              {
                "sysid": "DX MISSING",
                "syslabel": "DX MISSING"
              }
            ],
            "body": "test",
            "billing_queue": null,
            "created_by": "Alberstadt, Paul",
            "created_at": "2022-02-22T13:56:52-06:00"
          }
        ],
        "case_changes": [
          {
            "timestamp": "2022-02-22T13:57:04-06:00",
            "title": "Print",
            "action": "print",
            "auditable_type": "Case",
            "value": "completed by web queue",
            "previous_value": null
          },
          {
            "timestamp": "2022-02-22T13:57:48-06:00",
            "title": "Asa",
            "action": "update",
            "auditable_type": "Case",
            "value": "1",
            "previous_value": ""
          },
          {
            "timestamp": "2022-02-22T13:57:48-06:00",
            "title": "Hold for rounds",
            "action": "update",
            "auditable_type": "Case",
            "value": "false",
            "previous_value": "true"
          },
          {
            "timestamp": "2022-02-22T13:57:55-06:00",
            "title": "Patient phone",
            "action": "update",
            "auditable_type": "Patient",
            "value": "5678901234",
            "previous_value": ""
          },
          {
            "timestamp": "2022-02-22T13:58:05-06:00",
            "title": "Height",
            "action": "update",
            "auditable_type": "Case",
            "value": "193.0",
            "previous_value": ""
          },
          {
            "timestamp": "2022-02-22T13:58:05-06:00",
            "title": "Weight",
            "action": "update",
            "auditable_type": "Case",
            "value": "75749.9",
            "previous_value": ""
          },
          {
            "timestamp": "2022-02-22T13:58:14-06:00",
            "title": "Patient email",
            "action": "update",
            "auditable_type": "Patient",
            "value": "test@test.com",
            "previous_value": ""
          },
          {
            "timestamp": "2022-02-22T13:58:40-06:00",
            "title": "Case - Paul: Each Data Type: Free Text",
            "action": "create",
            "auditable_type": "CaseItem",
            "value": "test",
            "previous_value": null
          }
        ]
      }
    },
    {
      "case_remediation_note": {
        "id": 617,
        "synthetic_id": "database-unnamed-617",
        "amended_note_required": null,
        "remediation_note_reasons": [],
        "body": "just do it",
        "billing_queue": null,
        "created_by": "Alberstadt, Paul",
        "created_at": "2022-02-22T13:56:51-06:00"
      }
    }
  ]
}
```

---

## Response Structure

### Remediation Items

Each remediation item contains either a `case-remediation-assignment` or a standalone `case-remediation-note`.

### Case Remediation Assignment Fields

| Field | Description |
|-------|-------------|
| `id` | Unique identifier for the assignment |
| `synthetic-id` | Database-prefixed identifier |
| `assigned-by` | Name of user who created the assignment |
| `created-at` | Timestamp when assignment was created |
| `status` | Assignment status (e.g., "active") |
| `user` | The provider assigned to remediate |
| `case-remediation-notes` | Array of notes attached to this assignment |
| `case-changes` | Audit trail of changes made after assignment |

### Case Remediation Note Fields

| Field | Description |
|-------|-------------|
| `id` | Unique identifier for the note |
| `synthetic-id` | Database-prefixed identifier |
| `amended-note-required` | Whether an amended note is required |
| `remediation-note-reasons` | Array of reason codes (sysid/syslabel) |
| `body` | The note text content |
| `billing_queue` | Billing queue sysid string (e.g., "coder_note", "return_to_provider") |
| `created-by` | Name of user who created the note |
| `created-at` | Timestamp when note was created |

### Case Change Fields

| Field | Description |
|-------|-------------|
| `timestamp` | When the change occurred |
| `title` | Description of what changed |
| `action` | Type of change (create, update, destroy, print) |
| `auditable-type` | Entity type (Case, Patient, CaseItem, MedicalHistoryItem) |
| `value` | New value |
| `previous-value` | Previous value (if applicable) |

---

## Important Notes

- Results are returned in reverse chronological order.
- The `billing_queue` field contains the billing queue sysid when the note is associated with a specific queue (e.g., coder notes).
- The `remediation_note_reasons` array contains practice-configured reason codes.
- The `case_changes` array provides a complete audit trail of modifications made after the assignment was created.

---

For further support, contact Medaxion support or refer to detailed documentation.
