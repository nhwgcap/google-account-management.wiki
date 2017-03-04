Member accounts should be created when they do not yet exist but are in CAPWATCH. The email ID (before the domain) should be the member's first initial followed by their last name. If there is already a user with that ID, manual intervention is required.

The following details should be mapped from CAPWATCH to the Google account.

|CAPWATCH Table|CAPWATCH Field|Google User Field|
|-----|-----|-----|
|Member|NameFirst|`name.givenName`|
|Member|NameLast|`name.familyName`|
|Member|CAPID|`externalIds[].value` where `externalIds[].type == "organization"`|
|Member|Type|`organizations[].description` where `organizations[].primary == true`|
|Member|Unit|`orgUnitPath`|
|MbrContact|Type="EMAIL" and Priority="PRIMARY"|`primaryEmail`|

Get using [`directory.users.list`](https://developers.google.com/admin-sdk/directory/v1/reference/users/list)
Update using [`directory.users.insert`](https://developers.google.com/admin-sdk/directory/v1/reference/users/insert)