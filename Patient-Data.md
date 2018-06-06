## URL

> POST https://X:authorization_token@your_site.medaxion.com/patient_portal_api/v1/patient_data
> We suggest utiltizing the 'Content-Type' 'application/xml' header.

## Parameters

| Name | Description | Type | Required/Optional |
|-|-|-|-|
| patient-identifier-hash | Medaxion Patient ID | [String](Data-Types) | Required |
| start-date | Date of earliest data inclusion - this date uses time of 00:00 of scheduled at date and time of case | [Date](Data-Types) | Required |
| end-date | Date of latest data inclusion - this date uses time of 23:59 of scheduled at date and time of case | [Date](Data-Types) | Required |
| section | List of [Section(s)](Data-Types) to include | [Section Item](Data-Types) | Optional |

## XML Request Structure

```xml
<patient>
	<patient-identifier-hash>f56ac1aa5b8525cffacb01bc96a76f76eddcb552</patient-identifier-hash>
	<start-date type="date">20180201</start-date>
	<end-date type="date">20180228</end-date>
	<section>immunizations</section>
</patient>
```

## Response Codes

- 200 - Successfully returned patient data
- 401 - Invalid or deactivated authentication token provided
- 404 - Invalid patient identifier hash provided
- 422 - Start or end date was provided but not vice versa

## Response Format

Data will be returned in standard C-CDA [format](http://hl7-c-cda-examples.herokuapp.com/sections) when a successful response code is received.