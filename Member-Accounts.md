Member accounts should be created when they do not yet exist but are in CAPWATCH. The email ID (before the domain) should be the member's first initial followed by their last name. If there is already a user with that ID, manual intervention is required.

The following details should be mapped from CAPWATCH to the Google account.

|CAPWATCH Table|CAPWATCH Field|Google User Field|
|-----|-----|-----|
|Member|NameFirst|name.givenName|
|Member|NameLast|name.familyName|
|Member|CAPID|externalIds[].value|
||"organization"|externalIds[].type|
|Member|Type|organizations[].description|
||true"|organizations[].primary|
|Member|Unit|orgUnitPath|

Update using [`directory.users.insert`](https://developers.google.com/admin-sdk/directory/v1/reference/users/insert).