# Get Encounter Remediation Items Endpoint

The **Get Encounter Remediation Items** endpoint retrieves remediation assignments and notes associated with an encounter. Results are presented in reverse chronological order. This endpoint is used for RTP (Return to Provider) workflows and case perfection processes.

---

## HTTP Request

- **Method:** `GET`
- **Content-Type:** `application/json` or `application/xml`

### URL Format

```http
GET => X:{schedule_token}@{base_url}/open_api/v1/encounters/:encounter_id/encounter_remediation_items.(xml|json)
```

---

## Response

### HTTP Status Codes

| Status Code | Description                               |
|------------|-------------------------------------------|
| `200`      | Success.                                  |
| `404`      | Encounter not found.                      |
| `500`      | Something unexpected happened.            |

### XML Response Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<remediation-items type="array">
  <remediation-item>
    <encounter-remediation-note>
      <id type="integer">3</id>
      <synthetic-id>database-unnamed-3</synthetic-id>
      <amended-note-required type="boolean">false</amended-note-required>
      <remediation-note-reasons type="array">
        <remediation-note-reason>
          <sysid>DX MISSING</sysid>
          <syslabel>DX MISSING</syslabel>
        </remediation-note-reason>
      </remediation-note-reasons>
      <body>one two three</body>
      <created-by>Baz, Barbara</created-by>
      <created-at>2022-12-05T16:44:57-06:00</created-at>
    </encounter-remediation-note>
  </remediation-item>
  <remediation-item>
    <encounter-remediation-assignment>
      <id type="integer">1</id>
      <synthetic-id>database-unnamed-1</synthetic-id>
      <assigned-by>Baz, Barbara</assigned-by>
      <created-at>2022-12-05T16:39:34-06:00</created-at>
      <status>active</status>
      <user>
        <id type="integer">5126</id>
        <synthetic-id>database-unnamed-5126</synthetic-id>
        <first-name>Paul</first-name>
        <last-name>Alberstadt</last-name>
      </user>
      <encounter-remediation-notes type="array">
        <encounter-remediation-note>
          <id type="integer">2</id>
          <synthetic-id>database-unnamed-2</synthetic-id>
          <amended-note-required type="boolean">false</amended-note-required>
          <remediation-note-reasons type="array">
            <remediation-note-reason>
              <sysid>DX MISSING</sysid>
              <syslabel>DX MISSING</syslabel>
            </remediation-note-reason>
          </remediation-note-reasons>
          <body>two three four</body>
          <created-by>Foo, Frances</created-by>
          <created-at>2022-12-05T16:43:40-06:00</created-at>
        </encounter-remediation-note>
        <encounter-remediation-note>
          <id type="integer">1</id>
          <synthetic-id>database-unnamed-1</synthetic-id>
          <amended-note-required type="boolean">false</amended-note-required>
          <remediation-note-reasons type="array">
            <remediation-note-reason>
              <sysid>DX MISSING</sysid>
              <syslabel>DX MISSING</syslabel>
            </remediation-note-reason>
          </remediation-note-reasons>
          <body>one two three</body>
          <created-by>Baz, Barbara</created-by>
          <created-at>2022-12-05T16:39:34-06:00</created-at>
        </encounter-remediation-note>
      </encounter-remediation-notes>
      <case-changes type="array">
        <case-change>
          <timestamp>2022-12-05T16:49:28-06:00</timestamp>
          <title>Postop Rounding Day One Completed at</title>
          <action>update</action>
          <auditable-type>Encounter</auditable-type>
          <value>12/05/22 16:49</value>
          <previous-value></previous-value>
        </case-change>
        <case-change>
          <timestamp>2022-12-05T16:49:28-06:00</timestamp>
          <title>Postop Rounding Day One Title for audit</title>
          <action>update</action>
          <auditable-type>Encounter</auditable-type>
          <value>Day One</value>
          <previous-value nil="true" />
        </case-change>
        <case-change>
          <timestamp>2022-12-05T16:49:28-06:00</timestamp>
          <title>Day One: Patient Details: Patient is able to answer questions?</title>
          <action>update</action>
          <auditable-type>EncounterItem</auditable-type>
          <value>No</value>
          <previous-value nil="true" />
        </case-change>
      </case-changes>
    </encounter-remediation-assignment>
  </remediation-item>
</remediation-items>
```

### JSON Response Example

```json
{
  "remediation_items": [
    {
      "encounter_remediation_note": {
        "id": 3,
        "synthetic_id": "database-unnamed-3",
        "amended_note_required": false,
        "remediation_note_reasons": [
          {
            "sysid": "DX MISSING",
            "syslabel": "DX MISSING"
          }
        ],
        "body": "one two three",
        "created_by": "Baz, Barbara",
        "created_at": "2022-12-05T16:44:57-06:00"
      }
    },
    {
      "encounter_remediation_assignment": {
        "id": 1,
        "synthetic_id": "database-unnamed-1",
        "assigned_by": "Baz, Barbara",
        "created_at": "2022-12-05T16:39:34-06:00",
        "status": "active",
        "user": {
          "id": 5126,
          "synthetic_id": "database-unnamed-5126",
          "first_name": "Paul",
          "last_name": "Alberstadt"
        },
        "encounter_remediation_notes": [
          {
            "id": 2,
            "synthetic_id": "database-unnamed-2",
            "amended_note_required": false,
            "remediation_note_reasons": [
              {
                "sysid": "DX MISSING",
                "syslabel": "DX MISSING"
              }
            ],
            "body": "two three four",
            "created_by": "Foo, Frances",
            "created_at": "2022-12-05T16:43:40-06:00"
          },
          {
            "id": 1,
            "synthetic_id": "database-unnamed-1",
            "amended_note_required": false,
            "remediation_note_reasons": [
              {
                "sysid": "DX MISSING",
                "syslabel": "DX MISSING"
              }
            ],
            "body": "one two three",
            "created_by": "Baz, Barbara",
            "created_at": "2022-12-05T16:39:34-06:00"
          }
        ],
        "case_changes": [
          {
            "timestamp": "2022-12-05T16:49:28-06:00",
            "title": "Postop Rounding Day One Completed at",
            "action": "update",
            "auditable_type": "Encounter",
            "value": "12/05/22 16:49",
            "previous_value": ""
          },
          {
            "timestamp": "2022-12-05T16:49:28-06:00",
            "title": "Postop Rounding Day One Title for audit",
            "action": "update",
            "auditable_type": "Encounter",
            "value": "Day One",
            "previous_value": null
          },
          {
            "timestamp": "2022-12-05T16:49:28-06:00",
            "title": "Day One: Patient Details: Patient is able to answer questions?",
            "action": "update",
            "auditable_type": "EncounterItem",
            "value": "No",
            "previous_value": null
          }
        ]
      }
    }
  ]
}
```

---

## Response Structure

### Remediation Items

Each remediation item contains either an `encounter-remediation-assignment` or a standalone `encounter-remediation-note`.

### Encounter Remediation Assignment Fields

| Field | Description |
|-------|-------------|
| `id` | Unique identifier for the assignment |
| `synthetic-id` | Database-prefixed identifier |
| `assigned-by` | Name of user who created the assignment |
| `created-at` | Timestamp when assignment was created |
| `status` | Assignment status (e.g., "active") |
| `user` | The provider assigned to remediate |
| `encounter-remediation-notes` | Array of notes attached to this assignment |
| `case-changes` | Audit trail of changes made after assignment |

### Encounter Remediation Note Fields

| Field | Description |
|-------|-------------|
| `id` | Unique identifier for the note |
| `synthetic-id` | Database-prefixed identifier |
| `amended-note-required` | Whether an amended note is required |
| `remediation-note-reasons` | Array of reason codes (sysid/syslabel) |
| `body` | The note text content |
| `created-by` | Name of user who created the note |
| `created-at` | Timestamp when note was created |

### Case Change Fields

| Field | Description |
|-------|-------------|
| `timestamp` | When the change occurred |
| `title` | Description of what changed |
| `action` | Type of change (create, update, destroy) |
| `auditable-type` | Entity type (Encounter, EncounterItem) |
| `value` | New value |
| `previous-value` | Previous value (if applicable) |

---

## Important Notes

- Results are returned in reverse chronological order.
- The `remediation_note_reasons` array contains practice-configured reason codes.
- The `case_changes` array provides a complete audit trail of modifications made to the encounter after the assignment was created.

---

For further support, contact Medaxion support or refer to detailed documentation.
