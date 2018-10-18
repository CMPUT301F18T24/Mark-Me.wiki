User functional requirements consists of functionality that the user will (almost) directly interact with. System performance requirements consists of any back-end functionality that the system must perform.

![Help!](https://github.com/CMPUT301F18T24/Mark-Me/blob/master/doc/301SystemHierarchy.png)

To make it easier to understand the system, I created a concrete representation of some objects and how they will interact with each other. The requirements are organized per what that object will perform.

# User Functional Requirements
## Care Provider
### Care Provider
* Keep track of a list of patients.
* Edit their list of patients.
* Browse problems of each patient that exists in their list of patients.
* Add comment records to each patient's problems that exist in their list of patients.

### Patient Assigned
* Keep track of a list of patients they are assigned to.
**Quest**: What does assigned to  mean in this context?

## Patient
### User Profile
* Each patient has one user profile.
* Each profile has a **unique user ID** (of at least 8 characters) and contact information consisting of an **email address** and a **phone number**.
* Each patient can edit their own profile.
* The contact information corresponding to a username should be retrievable by patients or care providers. Note: This is only applicable whenever we list usernames. ie. We do not have to design an address book.

## Human body
### Body locations
* Patient can upload front and back photos for the body representation.
* Body locations reference a body-location photo and a point location on the photo.
* When patient views body location, there should be a clear indicator of a point on a body-location picture.
* Patient will save at least 2 body location pictures. **Quest**: What happens if you have more than two body pictures?

## Problems
### Task basics (ie. problems)
...

### Searching
* Users can specify a set of keywords to search for all **problems** or **records** that:
   1. Contain all keywords or,
   2. Are "near" a particular geo-location or,
   3. Are "near" a particular body location.
**Quest**: We need to define, what is "near".

## Records
### Record Details
* Patient can add records.
* Patient and care provider can view all information for a record.
* Care provider can add a new comment to the problem.
* Records will include the following information: Title, description, time-stamp and optional photo, geo-location, body location, title? and comment

### Geo-location and Maps
...

## Photos
### Photographs
...

## Comments
...

# System Performance Requirements
### Photos
* Each photo must have a max size of 48KB when stored in the cloud.
**Quest**: It is undecided whether this will be accomplished through, compression, scaling, cropping or a combination of above.

### Server (cloud) integration
* Store information in online database.
 
### Offline behavior
* Patient can add/edit their problems and records offline.
* Changes should synchronize to online database when the patient is online.

### Minimum requirements?

# WOW!...factor.
* Encryption
* Search has an auto-correct/auto-fill feature. Possibly based off recent searches.

Ignore this, also do not delete. ->
2. Notify the user to take consistent photos.
3. Slideshow mode:
* "Animate" changes of problem to a doctor.
* Browse by clicking.
3. Record a brief title and description for the first photo.
4. Must have a time-stamp.
5. Remember to take photos (notification), at a time set by a user.
6. Keep notes on medical issues.
7. View photos/notes personally, or show to a physician, they must be sorted chronologically.
8. Photos/Notes must be mapped to a location
9. Location must be indicated by clicking on a paper-doll-like.
10. Record GPS location (optionally).