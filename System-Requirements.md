User functional requirements consist of functionality that the user will (almost) directly interact with. System performance requirements consist of any back-end functionality that the system must perform.

![Help!](https://github.com/CMPUT301F18T24/Mark-Me/blob/master/doc/301SystemHierarchy.png)

Note: There is a mistake on this diagram, 1 patient can have more than 1 care provider and vice versa.

To make it easier to understand the system, I created a concrete representation of some objects and how they will interact with each other. The requirements are organized per what that object will perform.

# User Functional Requirements
## Patient
### User Profile
* Each patient has one user profile.
* Each profile has a **unique user ID** (of at least 8 characters) and contact information consisting of a **email address** and a **phone number**.
* Each patient can edit the contact information on their profile.
* The contact information corresponding to a username should be retrievable by patients or care providers. Note: This is only applicable whenever we list usernames. ie. We do not have to design an address book.

## Care Provider
### Care Provider
* Keep track of a list of their patients.
* Edit their list of patients.
* Browse problems of each patient that exists in their list of patients.
* Add comment records to each patient's problems that exist in their list of patients.

### Patient Assigned
* Keeps track of a list of their care providers.
* A patient must add the care provider, to allow the care provider to view the patient's information.
Note: This requirement was introduced from forum discussion feedback.

## Human body
### Body locations
* Patient can upload front and back photos for the body representation.
* Body locations reference a body-location photo and a point location on the photo.
* When patient views body location, there should be a clear indicator of a point on a body-location picture.
* Patient will save at least 2 body location pictures. **Quest**: What happens if you have more than two body pictures?

## Problems
### Task basics (ie. problems)
* (US 01.01.01) Patients can record new problems.
* (US 01.01.01) Problems include the following information: Title, date started and a brief description
  1. (US 01.02.01) Titles have a maximum length of 30 characters.
  2. (US 01.03.01) Descriptions have a maximum length of 300 characters.
* (US 01.02.01) Patients can view a list of their problems.
  1. Each list item will have a title, date and number of records.
* (US 01.03.01) Patients can edit the details associated with a problem.
* (US 01.04.01) Patients can delete problems.
* (US 01.05.01) Patients can add records to a problem. (See records.)

Note: I interpreted the requirements here as only relevant to the problem, not the records.

### Searching
* Users can specify a set of keywords to search for all **problems** or **records** that:
   1. Contain all keywords or,
   2. Are "near" a particular geo-location or,
   3. Are "near" a particular body location.
* Patients can search for only their problems and records.
* Care providers can search for only the problem and records of their patients.

### W2: Search history
* The system remembers the last 3 searches.
* The user can select any of the last 3 searches to search again.

## Records
### Record Details
* Patient can add records to problems.
* Patient and care provider can view all information for a record.
* Care provider can add a new comment to the problem.
* Records will include the following information: Title, time-stamp and optional description, photo, geo-location, body location, and comment.
* Slideshow mode for records with photos which can be browsed by clicking. This slideshow mode will effectively "animate" the changes of a problem to a doctor.

**Quest**: The US 02.05.01 suggests that title is optional. Perhaps it would be best to ask which fields are mandatory? Additionally, it is not clearly stated that the description is optional,

### Adding photographs
* Patients can (optionally) attach one or more photos to a record as further view-able details.
* Only a maximum of 10 photos can be attached to a record.
* Patients and care providers can view any photographs attached to a record.

### W3: Phone gallery integration
* Patient can add a photo to a record from the image gallery.

### W4: Update Consistency
* Patient is reminded on a set interval to take a photo for a problem.
* The patient should be able to specify the frequency of this reminder per problem.

#### Geo-location and Maps
* Patients can specify a geo-location for each record, found using a map.
* Patients and care providers can view any location for a record, on a map.
* Patients and care providers can see a map containing all records for a patient. (If that record has a location specified to it.)

## Photos
### Taking photographs
* Photos will be taken using the live camera.

### Photograph Consistency
* When taking photos, an overlay of the previous image is shown to help take photos in a consistent orientation.

## Dashboard
### W5: Statistics
* Patient can see how many of their problems have not been viewed by a care provider.

# System Performance Requirements
### Photo Requirements
* Each photo must have a max size of 64KB when stored in the cloud.
**Quest**: It is undecided whether this will be accomplished through, compression, scaling, cropping or a combination of above.

### Server (cloud) integration
* Store information in online database.

### Offline behavior
* Patient can add/edit their problems and records offline.
* Changes should synchronize to the online database when the patient is online.

### W1: Encryption
* Any data stored online is encrypted with a modern strong encryption algorithm.
* The private key is stored on the user's phone.

### W6: French Language Pack
* The entire application is translated to French.

# WOW!...factors.
* W1: Encryption
* W2: Search has an auto-correct/auto-fill feature. Possibly based off recent searches.
* W3: For a record, allow for the attachment of photos through the gallery.
* W4: For the notifications, there should be a custom reminder per problem, that is adjustable per problem.
* W5: Add stats to the app: How many problems have not been viewed by the care provider?
* W6: Translate application to French.

## New requirements
### Security Tokens -> instead of passwords
* We don't ever want to care about a password, and any security tokens needed to log in must be hidden from the user.
* As a patient or care provider, I should be able to switch to an existing profile.
* As a patient, share a very short code (or something Annabelle by a photo camera) to a care provider so they can add my profile
* Similarly, as a patient, get a very short code to enable a nice device to browse as me.

### Body Location Photos
* As a patient, when making a record I want to choose from available body locations to associate with a photo or a record.
* As a patient, I can add/remove body location photos.
* Label body location photos. ie. Give each body location photo a name such as ArmPhoto, LegPhoto etc.
* As a patient, I want body-location photos stored locally on my device (and remotely) so that access to them is fast.
* At minimum we have the front and back body location photos -> this is our paper doll cutout that we have currently.
* We should be able to add more body location photos that are of the whole body or a body part and we able to add markers on these other body location photos.