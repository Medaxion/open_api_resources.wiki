
# Billing Data Manipulation Endpoint (Deprecated)

The **Create Case** endpoint explicitly and authoritatively creates new cases. The caller must first ensure the case does not exist, or duplicate cases will result.

Please note the replacement endpoint: [CreateKeyValueData_v1](CreateKeyValueData_v1)

---
## HTTP Request

- **Method:** `POST`
- **Content-Type:** `application/json` or `application/xml`
### URL Format

```http
POST => X:{schedule_token}@{base_url}/open_api/v1/cases/{case_id}/billing_imports.(xml|json)
```

XML and JSON are supported, and the response will be in the same format as the request. As appropriate, include the 'Content-Type' header in your request with application/xml or application/json.

### Supported Elements:

|Element|Type|Notes and Constraints|
|---|---|---|
|`billing_account_number`|String|Unique account number associated with billing for the case.|
|`no_touch`|Boolean|Default: `false`. If `true`, the update won't affect the case's `updated_at`timestamp, preventing export triggering.|
|`icd10_codes`|Array|List of ICD-10 codes, independently or linked with CPT/billing codes.|
|`cpts`|Array|CPT codes, optionally linked with modifiers and ICD10 codes. Unrecognized codes will be reported in the response.|
|`billing_codes`|Array|Billing-specific codes, optionally linked with modifiers and ICD10 codes. Unrecognized codes will be reported in the response.|
|`custom_case_entries`|Array|Arbitrary key-value pairs for custom data associated with the case.|
|`ops_data`|Array|Operational state data. Supports a "hidden" attribute to control visibility in the UI.|
|`demographics_and_insurance_data`|Array|Patient demographic and insurance data, optionally hidden from UI.|
|`print_needed`|Boolean|Indicates whether printing is required after case updates.|

---
## No Touch Element

The `no_touch` flag allows updating a case without triggering a new export. This is particularly useful for scenarios where coding is done externally and imported for analysis without altering case timestamps.

- Default: `false`
- Set to `true` to prevent updating the `updated_at` timestamp

## Request Structure

The request supports both XML and JSON formats, allowing updates of specific elements as detailed below.
### XML Request

```xml
<case>
  <billing-account-number>8675309</billing-account-number>
  <no-touch>true</no-touch>
  <icd10-codes type="array">
    <icd10-code>Z22.7</icd10-code>
    <icd10-code>F00.13</icd10-code>
  </icd10-codes>
  <cpts type='array'>
    <cpt>
      <code>11111</code>
    </cpt>
    <cpt>
      <code>22222</code>
      <modifier-codes type='array'>
        <modifier-code>A1</modifier-code>
        <modifier-code>B2</modifier-code>
        <modifier-code>C3</modifier-code>
      </modifier-codes>
      <icd10-codes type='array'>
        <icd10-code>D1</icd10-code>
        <icd10-code>E2</icd10-code>
        <icd10-code>F3</icd10-code>
      </icd10-codes>
    </cpt>
  </cpts>
  <billing-codes type='array'>
    <billing-code>
      <code>AAAAA</code>
    </billing-code>
    <billing-code>
      <code>BBBBB</code>
      <modifier-codes type='array'>
        <modifier-code>1A</modifier-code>
        <modifier-code>2B</modifier-code>
      </modifier-codes>
      <icd10-codes type='array'>
        <icd10-code>G1</icd10-code>
        <icd10-code>H2</icd10-code>
      </icd10-codes>
    </billing-code>
  </billing-codes>
  <custom-case-entries type="array">
    <custom-case-entry>
      <key>Lorem</key>
      <value>Ipsum</value>
    </custom-case-entry>
    <custom-case-entry>
      <key>Foo</key>
      <value>Bar</value>
    </custom-case-entry>
  </custom-case-entries>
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
  <demographics-and-insurance-data type='array'>
    <demographics-and-insurance-datum hidden="true">
      <key>One</key>
      <value>1</value>
    </demographics-and-insurance-datum>
    <demographics-and-insurance-datum>
      <key>Two</key>
      <value>2</value>
    </demographics-and-insurance-datum>
  </demographics-and-insurance-data>
  <print-needed>true</print-needed>
</case>
```
### JSON Request 

```json
{
  "case":
  {
    "billing_account_number": "8675309",
    "no_touch": true,
    "icd10_codes":
    [
      "D1",
      "E2",
      "F3"
    ],
    "cpts":
    [
      {
        "code": "11111"
      },
      {
        "code": "22222",
        "modifier_codes":
        [
          "A1",
          "B2",
          "C3"
        ],
        "icd10_codes":
        [
          "D1",
          "E2",
          "F3"
        ]
      }
    ],
    "custom_case_entries":
    [
      {
        "key": "Lorem",
        "value": "Ipsum"
      },
      {
        "key": "Foo",
        "value": "Bar"
      }
    ],
    "billing_codes":
    [
      {
        "code": "AAAAA"
      },
      {
        "code": "BBBBB",
        "modifier_codes":
        [
          "1A",
          "2B"
        ],
        "icd10_codes":
        [
          "G1",
          "H2"
        ]
      }
    ],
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
    "demographics_and_insurance_data":
    [
      {
        "hidden": "true",
        "key": "One",
        "value": "1"
      },
      {
        "key": "Two",
        "value": "2"
      }
    ],
    "print_needed": "true"
  }
}
```
### HTTP Status Codes

|   |   |
|---|---|
|Status Code|Description|
|`201`|Import completed successfully.|
|`400`|Invalid request parameters (bad request).|
|`404`|Case not found.|
|`500`|Unexpected server error.|

## Response Format

If any CPTs or modifiers were unrecognized, the response XML will
include unrecognized codes in a 

### XML Response

```xml
<case>
  <billing-account-number>8675309</billing-account-number>
  <no-touch>true</no-touch>
  <icd10-codes type="array">
    <icd10-code>Z22.7</icd10-code>
    <icd10-code>F00.13</icd10-code>
  </icd10-codes>
  <cpts type='array'>
    <cpt>
      <code>11111</code>
    </cpt>
    <cpt>
      <code>22222</code>
      <modifier-codes type='array'>
        <modifier-code>A1</modifier-code>
        <modifier-code>B2</modifier-code>
        <modifier-code>C3</modifier-code>
      </modifier-codes>
      <icd10-codes type='array'>
        <icd10-code>D1</icd10-code>
        <icd10-code>E2</icd10-code>
        <icd10-code>F3</icd10-code>
      </icd10-codes>
    </cpt>
  </cpts>
  <billing-codes type='array'>
    <billing-code>
      <code>AAAAA</code>
    </billing-code>
    <billing-code>
      <code>BBBBB</code>
      <modifier-codes type='array'>
        <modifier-code>1A</modifier-code>
        <modifier-code>2B</modifier-code>
      </modifier-codes>
      <icd10-codes type='array'>
        <icd10-code>G1</icd10-code>
        <icd10-code>H2</icd10-code>
      </icd10-codes>
    </billing-code>
  </billing-codes>
  <custom-case-entries type="array">
    <custom-case-entry>
      <key>Lorem</key>
      <value>Ipsum</value>
    </custom-case-entry>
    <custom-case-entry>
      <key>Foo</key>
      <value>Bar</value>
    </custom-case-entry>
  </custom-case-entries>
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
  <demographics-and-insurance-data type='array'>
    <demographics-and-insurance-datum hidden="true">
      <key>One</key>
      <value>1</value>
    </demographics-and-insurance-datum>
    <demographics-and-insurance-datum>
      <key>Two</key>
      <value>2</value>
    </demographics-and-insurance-datum>
  </demographics-and-insurance-data>
  <print-needed>true</print-needed>
</case>
```

### JSON Response

```json
{
  "case":
  {
    "billing_account_number": "8675309",
    "no_touch": true,
    "icd10_codes":
    [
      "D1",
      "E2",
      "F3"
    ],
    "cpts":
    [
      {
        "code": "11111"
      },
      {
        "code": "22222",
        "modifier_codes":
        [
          "A1",
          "B2",
          "C3"
        ],
        "icd10_codes":
        [
          "D1",
          "E2",
          "F3"
        ]
      }
    ],
    "custom_case_entries":
    [
      {
        "key": "Lorem",
        "value": "Ipsum"
      },
      {
        "key": "Foo",
        "value": "Bar"
      }
    ],
    "billing_codes":
    [
      {
        "code": "AAAAA"
      },
      {
        "code": "BBBBB",
        "modifier_codes":
        [
          "1A",
          "2B"
        ],
        "icd10_codes":
        [
          "G1",
          "H2"
        ]
      }
    ],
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
    "demographics_and_insurance_data":
    [
      {
        "hidden": "true",
        "key": "One",
        "value": "1"
      },
      {
        "key": "Two",
        "value": "2"
      }
    ],
    "print_needed": "true"
  }
}
```
