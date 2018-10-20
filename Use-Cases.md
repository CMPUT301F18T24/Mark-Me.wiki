|User Case Name:|<text goes between the pipes|
|---|---|
|Participating Actors:||
|Goal:||
|Trigger:||
|Precondition:||
|Postcondition:||
|Basic Flow:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||


|User Case Name:|PatientRecordsNewProblem (US 01.01.01)|
|---|---|        
|Participating Actors:|Patient|
|Goal:| Record a problem|
|Trigger:| Patient presses a button to record a problem|
|Precondition:| None|
|Postcondition:| Problem is recorded according to user settings|
|Basic Flow:| 1. Patient is prompted to add a title, description, and date to the problem <br> 2. Patient submits their title, description, and date <br> 3. System prompts the Patient to choose the body location  <br> 4. Patient chooses the location of the problem on their body <br> 5. System saves the users problem.|
|Exceptions:| 2. If user enters title > 30 characters or description > 300 characters. <br> 2.1 System displays a corresponding error. <br> 2.2 System returns to step 2. |
|Constraints:| Title must be <= 30 characters, description must be <= 300 characters|

|User Case Name:|PatientDeletesAProblems (US 01.04.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Delete a problem.|
|Trigger:|Patient presses a button to delete a problem.|
|Precondition:|Problem to delete must already exist.|
|Postcondition:|Problem is deleted.|
|Basic Flow:|1. Patient is prompted to confirm deletion. <br> 2. Patient presses confirm. <br> 3. System removes the problem and all dependant records, body locations and notifications from storage.|

|User Case Name:|PatientEditsAProblems (US 01.03.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Edit a problem.|
|Trigger:|Patient presses a button to edit a problem.|
|Precondition:|Problem to edit must already exist.|
|Postcondition:|Problem information is updated with the new information provided by the patient.|
|Basic Flow:|1. The system makes the time, date and information editable. <br> 2. The patient edits the information and presses save. <br> 3. The system updates the information in storage.|
|Exceptions:| 2. If user enters title > 30 characters or description > 300 characters. <br> 2.1 System displays a corresponding error. <br> 2.2 System returns to step 2. |
|Constraints:| Title must be <= 30 characters, description must be <= 300 characters|

|User Case Name:|PatientViewsListOfProblems (US 01.02.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|View a list of patient’s problems.|
|Trigger:|The patient opens a list view of all problems.|
|Precondition:|None|
|Postcondition:|A list of all problems is displayed.|
|Basic Flow:|1. The system display a list of all problems for a patient.|
|Qualities:|The first 10 records are loaded in <1 second.|

|User Case Name:|PatientAttachPhotoToRecord (US 09.01.01,09.01.02)|
|---|---|
|Participating Actors:| Patient |
|Goal:| Attach some amount of photos to a record|
|Trigger:| Patient selects option to add photos to a problem record|
|Precondition:| Patient has opened the records of an existing problem|
|Postcondition:| Patient attaches some amount of photos to a problem record|
|Basic Flow:| 1. Patient selects option to add photos to a problem record <br> 2. Patient is prompted to choose which photos they would like to add to a record <br> 3. Patient selects photos to attach and confirms the selection <br> 4. System saves photos to the selected record.  |
|Exceptions:| 2. Patient picture size > 64KB <br> 2.1 System displays relevant error <br> 2.2 Patient is prompted to retry the picture upload <br> 3. Patient chooses to upload more than 10 photos <br> 3.1 System displays relevant error <br> 3.2 Patient is prompted to retry the picture upload |
|Qualities:| System saves all photos in under 3 seconds|
|Constraints:| 1. Photo size must be < 64KB <br> 2. Photo count <= 10|
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|PatientCareProviderViewRecordPhoto (US 09.02.01,09.03.01)|
|---|---|
|Participating Actors:| Patient, Care Provider|
|Goal:| View a photo attached to a problem record|
|Trigger:| Actor selects one of the photos attached to a record|
|Precondition:| Actor has opened an existing record with at least one photo|
|Postcondition:| Photo is opened and presented to the Actor|
|Basic Flow:| 1. Actor selected a photo to open<br> 2. The selected photo is presented to the user|
|Exceptions:| 2. Photo fails to open <br> 2.1 Actor is presented with a relevant error <br> 2.2 Actor is returned to the problem record they were viewing |
|Qualities:| Photo will open and be presented to the user in under 1 second|
|Constraints:| |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|PatientAddRecordGeoLocation (US 10.01.01)|
|---|---|
|Participating Actors:| Patient|
|Goal:| Patient adds a geo locations to some record|
|Trigger:| Patient selects option to add a geo location to an existing record |
|Precondition:| Patient is viewing some existing record|
|Postcondition:| Patient adds a geo location to the record|
|Basic Flow:| 1. Patient selects the option to attach a location to an existing record <br> 2. Patient is presented with a map and prompted to drop a location <br> 3. Patient selected a location on the map <br> 3.1 Patient selects current location option <br> 4. System saves selected location |
|Exceptions:| 2. Patient has location settings off on their device <br> 2.1. System prompts patient to turn on location permission for the application <br> 2.2. System returns to the record Patient was viewing |
|Qualities:| 1. Map interactions should respond immediately (no lag when scrolling) <br> 2. System will save selected location in under one second|
|Constraints:| User must have location settings enabled|
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|PatientProviderViewRecordLocation (US 10.02.01)|
|---|---|
|Participating Actors:| Patient, Care Provider|
|Goal:| View the location of a record attached to a problem|
|Trigger:| Actor selects a problem record which is of type location|
|Precondition:| Patient has an existing record of type location|
|Postcondition:| A map is presented to the Actor showing the location of the record|
|Basic Flow:| 1. Patient selects a record |
|Exceptions:| |
|Qualities:| |
|Constraints:| |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|PatientUploadBodyPhotos (US 11.01.01 and 11.03.01)|
|---|---|
|Participating Actors:| Patient |
|Goal:| Patient can upload photos of his body |
|Trigger:| Patient presses an "upload" button. |
|Precondition:| Patient is in the "body-location" section of the app. |
|Postcondition:| Uploaded photos of body are visible in the "body-location" section of the app. |
|Basic Flow:|
1. Patient presses the upload button <br>
2. System prompts user to add a general body photo <br>
3. Patient submits general body photo <br>
4. System stores general body-photo <br>
5. System returns to the "body-location" section of the app with new photos visable |
|Exceptions:|
2. System does not detect front-body photo <br>
2.1. System prompts user to add front-body photo <br>
2.2. Go to 3 <br>
<br>
2. System does not detect back-body photo <br>
2.1. System prompts user to add back-body photo <br>
2.2. Go to 3 <br>
<br>
3. Patient cancels submitting photo <br>
3.1. Got to 5|
|Qualities:| |
|Constraints:| |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|PatientSelectsBodyLocation (US 11.02.01) |
|---|---|
|Participating Actors:| Patient |
|Goal:| Patient can reference a location on his body using his body-location photos |
|Trigger:| Patient clicks on the body-location photo or selects a point on the body-location photo |
|Precondition:| Patient knows which body-location to choose, and the body-location photo already exists and is currently visible within the app |
|Postcondition:| The selected body-location is referenced clearly |
|Basic Flow:|
1. Patient selects an existing body-location photos <br>
2. System displays the selected body-location photo <br>
3. Patient clicks on a point in the body-location photo <br>
4. System displays selected point <br>
5. Patient confirms selected point <br>
6. System references selected point as a body-location and returns to previous program flow |
|Exceptions:|
1. Patient cancels body-location photo selection <br>
1.1 System returns to previous program flow <br>
<br>
3. Patient confirms the entire photo as a body-location <br>
3.1. Go to 6 <br>
<br>
3. Patient cancels the current photo as a body-location <br>
3.1. Go to 1|
|Qualities:| |
|Constraints:| |
|Includes:| |
|Extends:| PatientViewsBodyLocation |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|PatientViewsBodyLocation (US 11.04.01) |
|---|---|
|Participating Actors:| Patient |
|Goal:| Patient can see how a body-location point correlates to the body-location photo |
|Trigger:| Patient selects a body-location to view |
|Precondition:| Patient knows which body-location to choose, and the body-location photo is currently visible within the app |
|Postcondition:| The body-location is indicated clearly on the photo |
|Basic Flow:|
1. Patient selects a body-location point <br>
2. System displays the body-location photo <br>
3. System highlights specific body-location in the photo |
|Exceptions:|  |
|Qualities:|  |
|Constraints:|  |
|Includes:|  |
|Extends:|  |
|Related Artifacts:| |
|Notes:|  |
|Open Issues:|  |