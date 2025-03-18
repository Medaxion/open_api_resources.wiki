# Get Case Export Endpoint (`GetCase`)

The **Get Case Export** endpoint retrieves detailed, configurable case data using a specified case ID. The response can include various sections and content based on provided flags and optional parameters.

---

## HTTP Request

- **Method:** `POST`
- **Content-Type:** `application/json` or `application/xml`

### URL Format

```http
POST => X:{schedule_token}@{base_url}/open_api/v1/case_exports.(xml|json)
```

## Request Parameters

### Flags for Additional Content

When each flag is set, the corresponding content will be provided, otherwise it will be omitted.

| Flag                                 | Default | Description                                                                                                                                                                      |
|--------------------------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `include-privileged`                 | false   | Includes privileged case/history items.                                                                                                                                          |
| `include-images`                     | false   | Includes images and anesthesia records (if generated).                                                                                                                           |
| `include-past-records`               | false   | Includes all printed cases associated with a 'full' print document.                                                                                                              |
| `generate-pdfs`                      | false   | Generates Anesthesia/Encounter PDFs if not already generated. Requires `include-images=true`.                                                                                    |
| `include-separate-page-sections`     | false   | Includes individual PDFs for each section marked for separate page printing.                                                                                                     |
| `include-billing-forms`              | false   | Includes base64 encoded executable forms attached to billing sheets. Requires `include-images=true`.                                                                             |
| `regenerate-pdfs`                    | false   | Regenerates Anesthesia Records PDFs. Requires `include-images=true`. Regenerates only if `cases.print_needed` is TRUE, otherwise retrieves latest.                              |
| `include-executable-forms-sysids`    | blank   | Includes specified executable forms by sysid. Use 'all' or 'latest' for each sysid. Requires `include-images=true`.                                                               |

### Base and Optional Sections

When no optional sections are specified, all sections (base and optional) are returned. To receive only base sections, specify a dummy optional section such as `base-only`.
#### Base Sections

Includes fundamental details like:
- schema
- custom-entries
- scheduled-at
- synthetic-case-id
- case-id
- status
- practice
- scheduled-procedure
- emergency
- created-from
- updated-at
- arrived-at
- intraop-at
- postop-at
- discharged-at
- ready-at
- abandoned-case-alert-sent-at
- most-recent-event-at
- most-recent-event-id
- preop-assessment-complete
- reviewed
- has-errors
- has-changes
- cancelled-at
- abandoned-at
- asa-classification
- is-complete
- practice-template-id
- current-meds-reconciled-at
- current-allergies-reconciled-at
- problems-reconciled-at
- location
- case-number
- weight
- height
- bmi
- billing-account-number
- sex
- no-current-allergies
- no-current-meds
- age-when-scheduled
- billing-codes
- scheduled-diagnosis
- in-out-status
- record-starts-at
- record-stops-at
- scheduled-end-at
- patient

#### Optional Sections

Additional detailed data, including:
- allergies
- anesthetic-types
- assignments
- assistor
- billing-data
- blood-product-administrations
- care-plan
- case-items
- cds-alerts
- cognitive-statuses
- comments
- cpts
- crystalloid-administrations
- current-medications
- demographics-and-insurance-data
- drug-administrations
- encounters
- ethnicity
- events
- fluids-out
- functional-statuses
- handheld-notes
- handheld-notes-updated-at
- hl7-messages
- icd9s
- icd10s
- immunizations
- labs
- lab-tests
- language
- medical-history-items
- medication-orders
- monitors
- operating-room
- ops-data
- patient-label
- pharmacy
- procedures
- primary-clinician
- provider
- qa-form
- races
- radiology-orders
- reason-for-referral
- signatures
- smoking-started-at
- smoking-stopped-at
- smoking-status
- supervisor
- surgeons
- transition-of-care-documents
- vitals
- anesthesia-record (if include-images is sent)
- billing-images (if include-images is sent)
- billing-sheet (if include-images is sent)
---

## XML Request Examples

### Complete Export (All defaults)

```xml
<case-export>
  <case-id>291100</case-id>
</case-export>
```

### Base Sections Plus Specific Optional Sections and Forms

```xml
<case-export>
  <case-id>291100</case-id>
  <include-privileged type="boolean">true</include-privileged>
  <section>assignments</section>
  <section>assistor</section>
  <include-images type="boolean">true</include-images>
  <include-executable-forms-sysids>
    <latest>Consent_cci</latest>
    <latest>OSA Info</latest>
    <all>MultipleWitnesses</all>
    <all>mcapc</all>
  </include-executable-forms-sysids>
</case-export>
```

### Base Sections Only

```xml
<case-export>
  <case-id>291100</case-id>
  <section>base-only</section>
</case-export>
```

---

## JSON Request Examples

### Complete Export (All defaults)

```json
{"case_export":{"case_id":291100}}
```

### Base Sections Plus Specific Optional Sections and Forms

```json
{
  "case_export":{
    "case_id":291100,
    "include_privileged":true,
    "section":["assignments","assistor"],
    "include_images":true,
    "include_executable_forms_sysids":{
      "latest":["Consent_cci","OSA Info"],
      "all":["MultipleWitnesses", "mcapc"]
    }
  }
}
```

### Base Sections Only

```json
{"case_export":{"case_id":291100,"section":["base_only"]}}
```

---

## Response

### HTTP Status Codes

| Status Code | Description                           |
|-------------|---------------------------------------|
| `201`       | Case export retrieved successfully.   |
| `404`       | Case not found.                       |
| `500`       | Unexpected server error.              |

### XML Response Example

Returns detailed XML representation of the case:

```xml
<case>
	<schema>database-unnamed</schema>
	<custom-entries type="array"></custom-entries>
	<case-info>
		<scheduled-at>2020-10-30T13:46:56-04:00</scheduled-at>
		<synthetic-case-id>database-unnamed-291100</synthetic-case-id>
		<case-id>291100</case-id>
		<status>PREARRIVE</status>
		<practice>
			<name>TEST</name>
			<address1>Phymed</address1>
			<address2>110 29th Avenue North, Suite 202</address2>
			<city>Nashville</city>
			<state>TN</state>
			<zip>37203</zip>
			<tin>123456789</tin>
			<ccn></ccn>
		</practice>
		<scheduled-procedure/>
		<emergency>no</emergency>
		<created-from>mobile</created-from>
		<updated-at>2020-10-30T13:47:35-04:00</updated-at>
		<arrived-at/>
		<intraop-at/>
		<postop-at/>
		<discharged-at/>
		<ready-at/>
		<abandoned-case-alert-sent-at/>
		<most-recent-event-at/>
		<most-recent-event-id/>
		<preop-assessment-complete>no</preop-assessment-complete>
		<reviewed>no</reviewed>
		<has-errors>no</has-errors>
		<has-changes>no</has-changes>
		<cancelled-at/>
		<abandoned-at/>
		<is-complete>no</is-complete>
		<practice-template-id/>
		<current-meds-reconciled-at/>
		<current-allergies-reconciled-at/>
		<problems-reconciled-at/>
		<location>
			<name>CMC Atrium</name>
			<number>PR TEST</number>
		</location>
		<case-number/>
		<height/>
		<weight/>
		<bmi/>
		<billing-account-number/>
		<sex/>
		<no-current-allergies/>
		<no-current-meds/>
		<age-when-scheduled>120.83</age-when-scheduled>
		<billing-codes type="array"></billing-codes>
		<assignments type="array">
			<assignment>
				<role>Provider</role>
				<start-time>2024-08-30T09:11:00-05:00</start-time>
				<end-time>2024-08-30T09:12:00-05:00</end-time>
				<assignee>
					<user>
						<user-id>5126</user-id>
						<first-name>Paul</first-name>
						<last-name>Alberstadt</last-name>
						<provider-type>Physician</provider-type>
						<provider-number>0</provider-number>
						<primary-credential>MD</primary-credential>
						<national-provider-id>2021012619</national-provider-id>
						<locum-tenens>no</locum-tenens>
					</user>
				</assignee>
				<assist-role />
				<signed-at />
				<assigned-by>
					<user>
						<user-id>2</user-id>
						<first-name>Tracy Poythress</first-name>
						<last-name>*Medaxion</last-name>
						<provider-type></provider-type>
						<provider-number>00392129792</provider-number>
						<primary-credential>Mdxn</primary-credential>
						<national-provider-id></national-provider-id>
						<locum-tenens>no</locum-tenens>
					</user>
				</assigned-by>
			</assignment>
		</assignments>
		<scheduled-diagnosis/>
		<patient>
			<patient-id>296235</patient-id>
			<first-name>Smart Set</first-name>
			<last-name>Smith</last-name>
			<middle-name/>
			<date-of-birth>1900-01-01</date-of-birth>
			<phone-number/>
			<zip-code/>
			<email/>
			<age>120 yr</age>
			<patient-number/>
			<location>
				<name>CMC Atrium</name>
				<number>PR TEST</number>
			</location>
		</patient>
		<in-out-status/>
		<asa-classification>
			<class>6</class>
			<reason></reason>
		</asa-classification>
		<billing-data>
			<billing-datum hidden="false">
				<key>Lorem</key>
				<value>Ipsum</value>
			</billing-datum>
			<billing-datum hidden="false">
				<key>Foo</key>
				<value>Bar</value>
			</billing-datum>
		</billing-data>
		<record-starts-at>2020-10-30T13:45:00-04:00</record-starts-at>
		<record-stops-at/>
		<scheduled-end-at/>
	</case-info>
</case>
```

### JSON Response Example

Returns detailed JSON representation of the case:

```json
{
  "case":
  {
    "schema": "database-unnamed",
    "custom_entries":
    [],
    "case_info":
    {
      "scheduled_at": "2020-10-30T13:46:56-04:00",
      "synthetic_case_id": "database-unnamed-291100",
      "case_id": "291100",
      "status": "PREARRIVE",
      "practice":
      {
        "name": "TEST",
        "address1": "Phymed",
        "address2": "110 29th Avenue North, Suite 202",
        "city": "Nashville",
        "state": "TN",
        "zip": "37203",
        "tin": "123456789",
        "ccn": null
      },
      "scheduled_procedure": null,
      "emergency": "no",
      "created_from": "mobile",
      "updated_at": "2020-10-30T13:47:35-04:00",
      "arrived_at": null,
      "intraop_at": null,
      "postop_at": null,
      "discharged_at": null,
      "ready_at": null,
      "abandoned_case_alert_sent_at": null,
      "most_recent_event_at": null,
      "most_recent_event_id": null,
      "preop_assessment_complete": "no",
      "reviewed": "no",
      "has_errors": "no",
      "has_changes": "no",
      "cancelled_at": null,
      "abandoned_at": null,
      "is_complete": "no",
      "practice_template_id": null,
      "current_meds_reconciled_at": null,
      "current_allergies_reconciled_at": null,
      "problems_reconciled_at": null,
      "assistor": "\n    ",
      "location":
      {
        "name": "CMC Atrium",
        "number": "PR TEST"
      },
      "case_number": null,
      "height": null,
      "weight": null,
      "bmi": null,
      "billing_account_number": null,
      "sex": null,
      "no_current_allergies": null,
      "no_current_meds": null,
      "age_when_scheduled": "120.83",
      "billing_codes":
      [],
      "assignments":
      [
        {
          "role": "Provider",
          "start_time": "2024-08-30T09:11:00-05:00",
          "end_time": "2024-08-30T09:12:00-05:00",
          "assignee":
          {
            "user":
            {
              "user_id": "5126",
              "first_name": "Paul",
              "last_name": "Alberstadt",
              "provider_type": "Physician",
              "provider_number": "0",
              "primary_credential": "MD",
              "national_provider_id": "2021012619",
              "locum_tenens": "no"
            }
          },
          "assist_role": "",
          "signed_at": "",
          "assigned_by":
          {
            "user":
            {
              "user_id": "2",
              "first_name": "Tracy Poythress",
              "last_name": "*Medaxion",
              "provider_type": "",
              "provider_number": "00392129792",
              "primary_credential": "Mdxn",
              "national_provider_id": "",
              "locum_tenens": "no"
            }
          }
        }
      ],
      "scheduled_diagnosis": "diagnosis text",
      "patient":
      {
        "patient_id": "296235",
        "first_name": "Smart Set",
        "last_name": "Smith",
        "middle_name": null,
        "date_of_birth": "1900-01-01",
        "phone_number": "555-555-5555",
        "zip_code": "99999",
        "email": "someone@somewhere.com",
        "age": "120 yr",
        "patient_number": "M00123456",
        "location":
        {
          "name": "CMC Atrium",
          "number": "PR TEST"
        }
      },
      "in_out_status": "IN",
      "asa_classification":
      {
        "class": "6",
        "reason": "comment on reason"
      },
      "billing_data":
      [
        {
          "Lorem": "Ipsum"
        }
      ],
      "record_starts_at": "2020-10-30T13:45:00-04:00",
      "record_stops_at": null,
      "scheduled_end_at": null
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

