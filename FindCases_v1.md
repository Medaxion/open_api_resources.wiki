Find cases based on the following parameters:

* practice_ids (optional): The unique identifier of the practice(s) for which cases are to be retrieved.
* location_ids (optional): The unique identifier of the location(s) for which cases are to be retrieved.
* date_range begin (required): A datetime specifying the earlier time for cases to be retrieved.
* date_range end (optional): A datetime specifying the latest time for cases to be retrieved.
* date_target (optional): The Case's datetime element for scoping. Single paramater only. Allowed values are scheduled_at, intraop_at, cancelled_at, abandoned_at, or postop_at. When not included, the endpoint will assume scheduled_at as the default target scoping value
* status (optional): Filter cases by status. Multiple status parameters can be included. Allowed values are Unconfirmed, Prearrive, Preop, Intraop, Postop, Abandoned, or Cancelled. When not included, the endpoint will return cases with 'any' Status, except for Unconfirmed. Unconfirmed cases will only be returned if specifically requested.
* ops_data (optional): Filter cases by ops-data key-value pair, when case-identifier = true. Cases matching any of supplied datum will be returned.
* limit (required): Maximum number of cases to return. This cannot be greater than the Open API Find Cases Limit Max, currently set to 1000.
* offset(optional): The number of cases to be skipped in the response. When not supplied, it defaults to 0.

XML and JSON are supported. When both practice IDs and location IDs are supplied, cases matching the practices OR the locations are returned, that is, they are additive.

## URL

> POST https://X:authorization_token@your_site.medaxion.com/open_api/v1/paginated_case_queries.(xml|json)

Include the 'Content-Type' header in your request with 'application/xml' or 'application/json' as appropriate.
Include one of the following request structures in the body of your request.

## XML Request Structure

```xml
<paginated-case-query>
  <status type="array">
    <status>POSTOP</status>
    <status>INTRAOP</status>
    <status>UNCONFIRMED</status>
  </status>
  <practice-ids type="array">
    <practice-id type="integer">4</practice-id>
  </practice-ids>
  <location-ids type="array">
    <location-id type="integer">324</location-id>
    <location-id type="integer">325</location-id>
    <location-id type="integer">328</location-id>
  </location-ids>
  <date-target>scheduled_at</date-target>
  <date-range>
    <begin type="dateTime">2024-04-18T17:53:25-04:00</begin>
    <end type="dateTime">2025-04-18T17:53:25-04:00</end>
  </date-range>
  <ops-data type='array'>
    <ops-data-datum case_identifier="true">
      <key>lorem</key>
      <value>ipsum</value>
    </ops-data-datum>
    <ops-data-datum case_identifier="true">
      <key>foo</key>
      <value>bar</value>
    </ops-data-datum>
  </ops-data>
  <limit type="integer">100</limit>
  <offset type="integer">0</offset>
</paginated-case-query>
```

## JSON Request Structure

```json
{
  "paginated_case_query": {
    "status": [
      "POSTOP",
      "INTRAOP",
      "UNCONFIRMED"
    ],
    "practice_ids": [
      4
    ],
    "location_ids": [
      324,
      325,
      328
    ],
    "date_target": "scheduled_at",
    "date_range": {
      "begin": "20240418215325",
      "end": "20250418215325"
    },
    "ops_data": [
      {
        "case_identifier": "true",
        "key": "lorem",
        "value": "ipsum"
      },
      {
        "case_identifier": "true",
        "key": "foo",
        "value": "bar"
      }
    ],
    "limit": 100,
    "offset": 0
  }
}
```

## Response Codes

- 201 - Success
- 422 - Something is wrong with the query parameters (see errors in response body).
- 500 - Something unexpected happened.

## Response Format

### XML
```xml
<?xml version="1.0" encoding="utf-8"?>
<cases type="array">
  <case>
    <case-id type="integer">306125</case-id>
    <abandoned-at nil="true" />
    <arrived-at nil="true" />
    <billing-account-number nil="true" />
    <cancelled-at nil="true" />
    <case-number></case-number>
    <custom-entries type="array">
      <custom-entry>
        <label>Prepay Acct</label>
        <sysid>prepay_acct</sysid>
        <value></value>
      </custom-entry>
      <custom-entry>
        <label>Insurance Co.</label>
        <sysid>insurance_company</sysid>
        <value></value>
      </custom-entry>
    </custom-entries>
    <discharged-at nil="true" />
    <intraop-at nil="true" />
    <location>
      <location-id type="integer">324</location-id>
      <location-tag>
        <name>Main</name>
        <number>1902</number>
        <sysid>1902</sysid>
        <syslabel>1902</syslabel>
      </location-tag>
      <name>Alpha</name>
      <number nil="true" />
    </location>
    <ops-data type="array">
      <ops-datum>
        <hidden type="boolean">false</hidden>
        <key>location_status</key>
        <value>Active</value>
      </ops-datum>
      <ops-datum>
        <hidden type="boolean">false</hidden>
        <key>location_product</key>
        <value>Pulse Chart</value>
      </ops-datum>
      <ops-datum>
        <hidden type="boolean">false</hidden>
        <key>foo</key>
        <value>bar</value>
      </ops-datum>
    </ops-data>
    <patient>
      <date-of-birth nil="true" />
      <email></email>
      <first-name>Test</first-name>
      <last-name>Smith</last-name>
      <middle-name nil="true" />
      <patient-id type="integer">311852</patient-id>
      <patient-number></patient-number>
      <phone-number></phone-number>
      <zip-code></zip-code>
    </patient>
    <postop-at nil="true" />
    <practice>
      <practice-id type="integer">1</practice-id>
      <name>TEST</name>
    </practice>
    <provider>
      <user-id nil="true" />
      <first-name nil="true" />
      <last-name nil="true" />
      <provider-type nil="true" />
      <provider-number nil="true" />
      <primary-credential nil="true" />
      <national-provider-id nil="true" />
      <locum-tenens>no</locum-tenens>
    </provider>
    <ready-at nil="true" />
    <scheduled-at type="dateTime">2024-08-30T13:00:00Z</scheduled-at>
    <scheduled-end-at type="dateTime">2024-08-30T14:00:00Z</scheduled-end-at>
    <scheduled-procedure></scheduled-procedure>
    <schema>database-unnamed</schema>
    <status>UNCONFIRMED</status>
    <supervisor>
      <user-id nil="true" />
      <first-name nil="true" />
      <last-name nil="true" />
      <provider-type nil="true" />
      <provider-number nil="true" />
      <primary-credential nil="true" />
      <national-provider-id nil="true" />
      <locum-tenens>no</locum-tenens>
    </supervisor>
    <synthetic-case-id>database-unnamed-306125</synthetic-case-id>
    <updated-at type="dateTime">2024-08-30T20:46:46Z</updated-at>
  </case>
...
</cases>
```

### JSON
```json
{
  "cases": [
    {
      "case_id": 306125,
      "abandoned_at": null,
      "arrived_at": null,
      "billing_account_number": null,
      "cancelled_at": null,
      "case_number": "",
      "custom_entries": [
        {
          "label": "Prepay Acct",
          "sysid": "prepay_acct",
          "value": ""
        },
        {
          "label": "Insurance Co.",
          "sysid": "insurance_company",
          "value": ""
        }
      ],
      "discharged_at": null,
      "intraop_at": null,
      "location": {
        "location_id": 324,
        "location_tag": {
          "name": "Main",
          "number": "1902",
          "sysid": "1902",
          "syslabel": "1902"
        },
        "name": "Alpha",
        "number": null
      },
      "ops_data": [
        {
          "hidden": false,
          "key": "location_status",
          "value": "Active"
        },
        {
          "hidden": false,
          "key": "location_product",
          "value": "Pulse Chart"
        },
        {
          "hidden": false,
          "key": "foo",
          "value": "bar"
        }
      ],
      "patient": {
        "date_of_birth": null,
        "email": "",
        "first_name": "Test",
        "last_name": "Smith",
        "middle_name": null,
        "patient_id": 311852,
        "patient_number": "",
        "phone_number": "",
        "zip_code": ""
      },
      "postop_at": null,
      "practice": {
        "practice_id": 1,
        "name": "TEST"
      },
      "provider": {
        "user_id": null,
        "first_name": null,
        "last_name": null,
        "provider_type": null,
        "provider_number": null,
        "primary_credential": null,
        "national_provider_id": null,
        "locum_tenens": "no"
      },
      "ready_at": null,
      "scheduled_at": "2024-08-30T13:00:00Z",
      "scheduled_end_at": "2024-08-30T14:00:00Z",
      "scheduled_procedure": "",
      "schema": "database-unnamed",
      "status": "UNCONFIRMED",
      "supervisor": {
        "user_id": null,
        "first_name": null,
        "last_name": null,
        "provider_type": null,
        "provider_number": null,
        "primary_credential": null,
        "national_provider_id": null,
        "locum_tenens": "no"
      },
      "synthetic_case_id": "database-unnamed-306125",
      "updated_at": "2024-08-30T20:46:46Z"
    },
    ...
  ]
}
```