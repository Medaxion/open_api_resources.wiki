# Get Encounter Export Endpoint

The **Get Encounter Export** endpoint retrieves detailed, configurable encounter data using a specified encounter ID. The response can include various sections and content based on provided flags and optional parameters.

---

## HTTP Request

- **Method:** `POST`
- **Content-Type:** `application/json` or `application/xml`

### URL Format

```http
POST => X:{schedule_token}@{base_url}/open_api/v1/encounter_exports.(xml|json)
```

## Request Parameters

### Flags for Additional Content

When each flag is set, the corresponding content will be provided, otherwise it will be omitted.

| Flag                   | Default | Description                                                                                    |
|-----------------------|---------|------------------------------------------------------------------------------------------------|
| `include-privileged`  | false   | Include privileged items.                                                                     |
| `include-images`      | false   | Include images if generated.                                                                  |
| `generate-pdfs`       | false   | Generate Encounter Records if not generated yet. Requires `include-images=true`.              |

### Optional Sections

The following optional sections are supported:
- ops-data
- billing-data

---

## XML Request Examples

### No Flags (All defaults)

```xml
<encounter-export>
  <encounter-id>2571</encounter-id>
</encounter-export>
```

### Example Using All Available Flags and Sections

```xml
<encounter-export>
  <encounter-id>2571</encounter-id>
  <include-privileged type="boolean">true</include-privileged>
  <include-images type="boolean">true</include-images>
  <generate-pdfs type="boolean">true</generate-pdfs>
  <section>ops-data</section>
  <section>billing-data</section>
</encounter-export>
```

---

## JSON Request Examples

### No Flags (All defaults)

```json
{
  "encounter_export": {
    "encounter_id": "2571"
  }
}
```

### Example Using All Available Flags

```json
{
  "encounter_export": {
    "encounter_id": 2571,
    "include_privileged": true,
    "include_images": true,
    "generate_pdfs": true,
    "section": ["ops-data", "billing-data"]
  }
}
```

---

## Response

### HTTP Status Codes

| Status Code | Description                               |
|------------|-------------------------------------------|
| `201`      | Success.                                  |
| `401`      | Unauthorized.                             |
| `404`      | Case could not be located.                |
| `500`      | Something unexpected happened.            |

### XML Response Examples

#### Basic Response (No Flags)

```xml
<?xml version="1.0" encoding="utf-8"?>
<encounter>
  <type>postop-rounding</type>
  <encounter-id type="integer">2571</encounter-id>
  <synthetic-encounter-id>unnamed-database-2571</synthetic-encounter-id>
  <syslabel>General 2</syslabel>
  <completed-at nil="true" />
  <encountered-at type="dateTime">2022-02-22T21:35:49Z</encountered-at>
  <creator>
    <user>
      <user-id type="integer">5104</user-id>
      <first-name>David</first-name>
      <last-name>Oldis</last-name>
      <provider-type>CRNA</provider-type>
      <provider-number>1234567</provider-number>
      <primary-credential>MD</primary-credential>
      <national-provider-id></national-provider-id>
    </user>
  </creator>
  <updater>
    <user>
      <user-id type="integer">5104</user-id>
      <first-name>David</first-name>
      <last-name>Oldis</last-name>
      <provider-type>CRNA</provider-type>
      <provider-number>1234567</provider-number>
      <primary-credential>MD</primary-credential>
      <national-provider-id></national-provider-id>
    </user>
  </updater>
  <case>
    <case-id type="integer">297232</case-id>
    <schema>database-unnamed</schema>
    <synthetic-case-id>database-unnamed-297232</synthetic-case-id>
    <scheduled-at type="dateTime">2022-02-22T20:47:25Z</scheduled-at>
    <updated-at type="dateTime">2022-02-22T21:44:26Z</updated-at>
    <intraop-at type="dateTime">2022-02-22T21:28:26Z</intraop-at>
    <postop-at type="dateTime">2022-02-22T21:29:45Z</postop-at>
    <cancelled-at nil="true" />
    <abandoned-at nil="true" />
    <discharged-at type="dateTime">2022-02-22T21:44:26Z</discharged-at>
    <status>POSTOP</status>
  </case>
  <encounter-items type="array"></encounter-items>
  <encounter-record type="postop-rounding" sys-label="General 2" source-id="2571"></encounter-record>
</encounter>
```

#### Detailed Response (With Flags)

```xml
<?xml version="1.0" encoding="utf-8"?>
<encounter>
  <type>postop-rounding</type>
  <encounter-id type="integer">2571</encounter-id>
  <synthetic-encounter-id>unnamed-database-2571</synthetic-encounter-id>
  <syslabel>General 2</syslabel>
  <completed-at nil="true" />
  <encountered-at type="dateTime">2022-02-22T21:35:49Z</encountered-at>
  <creator>
    <user>
      <user-id type="integer">5104</user-id>
      <first-name>David</first-name>
      <last-name>Oldis</last-name>
      <provider-type>CRNA</provider-type>
      <provider-number>1234567</provider-number>
      <primary-credential>MD</primary-credential>
      <national-provider-id></national-provider-id>
    </user>
  </creator>
  <updater>
    <user>
      <user-id type="integer">5104</user-id>
      <first-name>David</first-name>
      <last-name>Oldis</last-name>
      <provider-type>CRNA</provider-type>
      <provider-number>1234567</provider-number>
      <primary-credential>MD</primary-credential>
      <national-provider-id></national-provider-id>
    </user>
  </updater>
  <case>
    <case-id type="integer">297232</case-id>
    <schema>database-unnamed</schema>
    <synthetic-case-id>database-unnamed-297232</synthetic-case-id>
    <scheduled-at type="dateTime">2022-02-22T20:47:25Z</scheduled-at>
    <updated-at type="dateTime">2022-02-22T21:44:26Z</updated-at>
    <intraop-at type="dateTime">2022-02-22T21:28:26Z</intraop-at>
    <postop-at type="dateTime">2022-02-22T21:29:45Z</postop-at>
    <cancelled-at nil="true" />
    <abandoned-at nil="true" />
    <discharged-at type="dateTime">2022-02-22T21:44:26Z</discharged-at>
    <status>POSTOP</status>
  </case>
  <encounter-items type="array"></encounter-items>
  <encounter-record type="postop-rounding" sys-label="General 2" source-id="2571">
    <status>generated</status>
    <file-format>pdf</file-format>
    <file-contents encoding="base64">
      ...SNIP...
    </file-contents>
  </encounter-record>
  <ops-data type="array">
    <ops-datum hidden="false">
      <key>foo</key>
      <value>bar</value>
    </ops-datum>
  </ops-data>
  <billing-data type="array">
    <billing-datum hidden="false">
      <key>bar</key>
      <value>baz</value>
    </billing-datum>
  </billing-data>
</encounter>
```

### JSON Response Examples

#### Basic Response (No Flags)

```json
{
  "encounter": {
    "type": "postop-rounding",
    "encounter_id": 2571,
    "synthetic_encounter_id": "unnamed-database-2571",
    "syslabel": "General 2",
    "completed_at": null,
    "encountered_at": "2022-02-22T21:35:49Z",
    "creator": {
      "user": {
        "user_id": 5104,
        "first_name": "David",
        "last_name": "Oldis",
        "provider_type": "CRNA",
        "provider_number": "1234567",
        "primary_credential": "MD",
        "national_provider_id": ""
      }
    },
    "updater": {
      "user": {
        "user_id": 5104,
        "first_name": "David",
        "last_name": "Oldis",
        "provider_type": "CRNA",
        "provider_number": "1234567",
        "primary_credential": "MD",
        "national_provider_id": ""
      }
    },
    "case": {
      "case_id": 297232,
      "schema": "database-unnamed",
      "synthetic_case_id": "database-unnamed-297232",
      "scheduled_at": "2022-02-22T20:47:25Z",
      "updated_at": "2022-02-22T21:44:26Z",
      "intraop_at": "2022-02-22T21:28:26Z",
      "postop_at": "2022-02-22T21:29:45Z",
      "cancelled_at": null,
      "abandoned_at": null,
      "discharged_at": "2022-02-22T21:44:26Z",
      "status": "POSTOP",
      "user_group": {
        "sysid": "Bode_Fake_Main",
        "syslabel": "Bode Fake Main"
      }
    },
    "encounter_items": [],
    "encounter_record": {
      "type": "postop-rounding",
      "sys_label": "General 2",
      "source_id": "2571",
      "__content__": "\n"
    }
  }
}
```

#### Detailed Response (With Flags)

```json
{
  "encounter": {
    "type": "postop-rounding",
    "encounter_id": 2571,
    "synthetic_encounter_id": "unnamed-database-2571",
    "syslabel": "General 2",
    "completed_at": null,
    "encountered_at": "2022-02-22T21:35:49Z",
    "creator": {
      "user": {
        "user_id": 5104,
        "first_name": "David",
        "last_name": "Oldis",
        "provider_type": "CRNA",
        "provider_number": "1234567",
        "primary_credential": "MD",
        "national_provider_id": ""
      }
    },
    "updater": {
      "user": {
        "user_id": 5104,
        "first_name": "David",
        "last_name": "Oldis",
        "provider_type": "CRNA",
        "provider_number": "1234567",
        "primary_credential": "MD",
        "national_provider_id": ""
      }
    },
    "case": {
      "case_id": 297232,
      "schema": "database-unnamed",
      "synthetic_case_id": "database-unnamed-297232",
      "scheduled_at": "2022-02-22T20:47:25Z",
      "updated_at": "2022-02-22T21:44:26Z",
      "intraop_at": "2022-02-22T21:28:26Z",
      "postop_at": "2022-02-22T21:29:45Z",
      "cancelled_at": null,
      "abandoned_at": null,
      "discharged_at": "2022-02-22T21:44:26Z",
      "status": "POSTOP"
    },
    "ops_data": [
      {
        "hidden": "false",
        "key": "foo",
        "value": "bar"
      }
    ],
    "billing_data": [
      {
        "hidden": "false",
        "key": "bar",
        "value": "baz"
      }
    ],
    "encounter_items": [],
    "encounter_record": {
      "type": "postop-rounding",
      "sys_label": "General 2",
      "source_id": "2571",
      "status": "generated",
      "file_format": "pdf",
      "file_contents": "...SNIP..."
    }
  }
}
```

---

## Important Notes

- All datetime values must be formatted in UTC.
- Flags control the inclusion of additional content and must be explicitly set to `true` to include the corresponding data.

---

For further support, contact Medaxion support or refer to detailed documentation.
