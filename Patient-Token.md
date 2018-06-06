## URL

> POST https://X:authorization_token@your_site.medaxion.com/patient_portal_api/v1/patient_token
> We suggest utiltizing the 'Content-Type' 'application/xml' header.
## Parameters

| Name | Description | Type | Required/Optional |
|-|-|-|-|
| patient-last-name | Last name of the patient | [String](Data-Types) | Required |
| patient-first-name | First name of the patient | [String](Data-Types) | Required |
| patient-dob | Date of birth of the patient | [Date](Data-Types) | Required |

## XML Request Structure

```xml
<patient>
	<patient-last-name>last name here</patient-last-name>
	<patient-first-name>first name here</patient-first-name>
	<patient-dob type="date">19900630</patient-dob>	
</patient>
```

## Response Codes

- 200 - Patient has been successfully located
- 401 - Invalid or deactivated authorization token provided
- 404 - Patient could not be located

## Response Format

| Name | Description | Type |
|-|-|-|
| patient-identifier-hash | patient identifier to be passed into the [patient_data](Patient-Data) api call | [String](Data-Types) |