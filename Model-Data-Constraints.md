### User Profile:
- Each profile has a unique user ID.
- Each user ID is at least 8 characters.
- Each profile has an email address.
- Each profile has a phone number.
- The email address should be in the format: (local-part)@(domain) 
  - Since we are not sending emails, I do not believe we need to strictly confirm the validity of emails.
- The phone number should in the format: XXX-XXX-XXXX
  - These numbers are assuming Canadian or US phone numbers.

### Problems:
- Problems have the following info:
  - Title, date started, and description
- Titles have a maximum length of 30 characters.
- Descriptions have a maximum length of 300 characters.
- Problems can be added, edited and deleted.

***
### Unrelated data constraints:
- Care Provider:
  - Has a list of patients.
- Patient: 
  - Has a list of care providers.
- Body Locations:
  - Has a back and front body photo.
  - There are at least 2 body location photos.
  - Had "body location" points.
