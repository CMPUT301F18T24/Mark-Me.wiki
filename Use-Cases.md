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


|User Case Name:|1. PatientCreatesNewProblem (US 01.01.01, US 01.01.02, US 01.01.03)|
|---|---|        
|Participating Actors:|Patient|
|Goal:| Record a new problem|
|Trigger:| Patient presses the button to create a new problem|
|Precondition:| None|
|Postcondition:| Problem is recorded according to user settings|
|Basic Flow:| 1. Patient is prompted by the system to add a title, description, and date to the problem <br> 2. Patient confirms their title, description, and date <br> 3. System prompts the Patient to choose the body-location where the new Problem is located <br> 4. Patient chooses the body-location of the problem on their body and confirms selection <br> 5. System saves the users problem.|
|Exceptions:| 2. Patient enters title > 30 characters or description > 300 characters. <br> 2.1 System displays a corresponding error. <br> 2.2 System returns to step 2. |
|Constraints:| Title must be <= 30 characters, description must be <= 300 characters|

|User Case Name:|2. PatientDeleteProblem (US 01.04.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Delete an existing Problem|
|Trigger:|Patient presses the button to delete a problem|
|Precondition:| Patient must have at least an existing Problem|
|Postcondition:|Problem is deleted.|
|Basic Flow:|1. Patient is prompted by the System to confirm deletion. <br> 2. Patient presses confirm. <br> 3. System removes the problem and all dependent records, body locations and notifications from storage.|

|User Case Name:|3. PatientEditsAProblems (US 01.03.01, US 01.01.02, US 01.01.03)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Edit a problem.|
|Trigger:|Patient presses the button to edit a Problem.|
|Precondition:|Patient must have at least one editable Problem|
|Postcondition:|Problem information is updated with the new information provided by the Patient.|
|Basic Flow:|1. The System makes the time, date and information editable. <br> 2. The Patient edits the information and presses save. <br> 3. The System updates the information in storage.|
|Exceptions:| 2. If user enters title > 30 characters or description > 300 characters. <br> 2.1 System displays a corresponding error. <br> 2.2 System returns to step 2. |
|Constraints:| Title must be <= 30 characters, description must be <= 300 characters|

|User Case Name:|4. PatientViewsListOfProblems (US 01.02.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|View a list of the Patient’s problems.|
|Trigger:|The Patient opens a list view of all their Problems.|
|Precondition:|None|
|Postcondition:|A list of all Problems is displayed.|
|Basic Flow:|1. The system displays a list of all problems for a patient.|
|Qualities:|The first 10 records are loaded in <1 second.|

|User Case Name:|5. PatientCreatesRecordForAProblem (US 01.05.01, 02.02.01, 02.08.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Create and add a new Record to an existing Problem|
|Trigger:|Patient presses a button which signifies to "create a new record"|
|Precondition:|The Problem that will be linked to the record must already exist and is visible to the Patient|
|Postcondition:|New Record is added to the existing Problem|
|Basic Flow:|1. Patient selects the problem that will contain the new record. <br> 2. Patient presses the button to create a new record <br> 3. System appends a new record to the selected Problem and associates a timestamp to the Record <br> 4. System displays empty, modifiable, record to Patient <br> 5. Patient modify's empty record and confirms input <br> 6. System saves record data|
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|6. PatientCareProviderViewRecordOfProblem (US 02.01.01)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:|A list of Records for a given problem is presented to the Actor|
|Trigger:|Selecting and opening problem of the Patient|
|Precondition:|The Actor is currently viewing a list of problems.|
|Postcondition:|A list of Records for the given Problem is displayed|
|Basic Flow:|1. User selects a problem from the list of problems <br> 2. System queries all records associated to the Problem <br> 3. System displays each record using its title, description, photo, "etc"|
|Exception:|2. System does not find any records associated to the problem <br> 2.1. System displays an empty list and notifies the user that no records exists|
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|7. PatientSpecifiesBodyLocationForRecord (02.04.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Patient specifies a body-location for a Record|
|Trigger:|Patient clicks the body-location field on a Record|
|Precondition:|Patient is viewing the record that they wish to associate a body-location to|
|Postcondition:|Record displays the body-location that was selected by the user|
|Basic Flow:|1. Patient clicks on the body-location field <br> 2. System displays all the body-locations and prompts Patient to select a body-location <br> 3. Patient selects body-location <br> 4. System stores the new body-location to the record and displays it|
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|8. PatientSpecifiesTitleAndCommentForRecord (02.05.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Patient specifies a title and comment for a record|
|Trigger:|Patient clicks the title/comment field on a record|
|Precondition:|Patient is viewing the record that he wishes to associate a title and comment to|
|Postcondition:|Record displays the title and comment given by the user|
|Basic Flow:|1. Patient clicks on the title text field <br> 2. System displays keyboard input and prompts user to enter title <br> 3. User enters title into the text field <br> 4. System stores the new title for the record and displays it <br> 5. Patient clicks on comment text field. <br> 6. System displays keyboard input and prompts user to enter comment <br> 7. User enters comment into the text field <br> 8. System stores new comment for the record and displays it.|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:|For consistency, we should perhaps limit the title length to 30 characters and comment length to 300 characters as per US 01.01.02 and US 01.01.03?|

|User Case Name:|9. CareProviderAddsNewCommentRecord (02.07.01)|
|---|---|
|Participating Actors:|Care Provider|
|Goal:|Care Providers can add records to a patient's problem; however, these records only contain a comment field.|
|Trigger:|Care Provider presses the button to add a comment record|
|Precondition:|Care Provider is viewing the problem for which he would like to add a new comment record to.|
|Postcondition:|A new record is displayed in the list of records for that problem|
|Basic Flow:|1. Care Provider presses the button to add a comment record <br> 2. System displays an empty record and prompts Care Provider to type a comment for the record <br> 3. Care Provider types and submits a comment <br> 4. System creates a new record with the given comment and adds it to the list of records for the specified problem. |
|Exceptions:|3. Care Provider cancels adding a new comment record<br> 3.1. System returns to the precondition state <br> <br> 3. Care Provider submits an empty comment <br> 3.1. System prompts user to submit a valid (non-empty) comment <br> 3.2. Go to 3|
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:|For consistency, perhaps we should limit the comment length to 300 characters as per US 01.01.02 and US 01.01.03?|

|User Case Name:|10. PatientGetsExampleOfHowToTakePhoto (02.09.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|An example is given to the Patient on how he should take his photo of the selected body-location. The goal is to achieve some level of consistency in all photos being taken.|
|Trigger:|Patient presses the button for adding a new photo to the record|
|Precondition:|Patient is viewing an existing record and has selected the body-location he will be taking a photo of|
|Postcondition:|An example of how the photo should be taken is displayed|
|Basic Flow:|1. Patient presses the button for adding a new photo to the record <br> 2. System prompts a live-camera with an overlay example of how he should line-up his body-location part <br>|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|11. PatientViewRecordsAsSlideShow (02.10.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Patient can view the records in a animated slide show mode to help realize any evidence of an ailment|
|Trigger:|Patient presses the play button|
|Precondition:|Patient is viewing an existing problem with the list of records|
|Postcondition:|Patient returns to the existing problem with the list of records|
|Basic Flow:|1. Patient presses the play button <br> 2. System "pops" the record photo in a queue of photos and displays it <br> 3. Patient clicks on photo being displayed <br> 4. System discovers queue of photos is empty and returns to the original program flow with the existing problem and the list of records|
|Exceptions:|1. No record photos exists <br> 1.1. Go to 4 <br><br> 4. System discovers that queue of photo is not empty <br> 4.1. Go to 2 |
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|12. PatientCreatesUserProfile (US 03.01.01, US 03.01.02, US 03.01.03)|
|---|---|
|Participating Actors:|Patient|
|Goal:|The user profile is used to help the system uniquely identify each Patient. Additionally, it is a method for the patient to share his contact information|
|Trigger:|Patient presses the button to create a  user profile|
|Precondition:|Patient is not currently logged into any user profile|
|Postcondition:|Patient is logged into their new user profile and can see the information corresponding to their user profile|
|Basic Flow:| 1. Patient presses the button to create a user profile <br> 2. System prompts user to enter a userid as well as a password, email address, and phone number which will be associated to that userid <br> 3. Patient enters a userid, password, email address, and phone number <br> 4. System verifies correctness of the Patient's input <br> 5. System stores the new user profile information <br> 6. System automatically logs-in the patient and prompts him to home menu of the app.|
|Exceptions:| 3. User cancels creating new user profile <br> 3.1. System return to precondition state <br> <br>4. userid is less than 8 characters in length <br> 4.1. System notifies to user that character length is too short <br> 4.2. Patient accepts notification <br> 4.3. Go to 2 <br> <br> 4. userid is not unique <br> 4.1. System notifies to user that the userid is already taken <br> 4.2. Patient accepts notification <br> 4.3. Go to 2 |
|Qualities:| Make the system enforce users to enter a correct email and phone number |
|Constraints:|* userid has a minimum character length of 8 <br>* userid is unique|
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:|It is not a requirement for user profiles to have a password. However, it makes sense to associate a password to a user profile (in a security point of view).|
|Open Issues:||

|User Case Name:|13. PatientEditsContactInformation (US 03.02.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Patients can modify the email address and phone number associated to their user profiles|
|Trigger:|Patient clicks on the specific contact detail he wants to edit (ie. email text field or phone number text field)|
|Precondition:|Patient has logged into his user profile and the System is displaying his contact information|
|Postcondition:|System displays the new contact information|
|Basic Flow:|1. Patient clicks on the desired contact detail he wants to edit <br> 2. System prompts user to edit the contact details with a virtual keyboard <br> 3. Patient enters and submits new contact detail <br> 4. System stores the new contact details and displays it|
|Exceptions:|4. Contact details are invalid. <br> 4.1. System notifies the Patient that the contact details are invalid 4.2. Patient accepts the notification <br> 4.3. Go to 2|
|Qualities:|Constrain keyboard inputs to only take valid character entries. For example, if the user wishes to edit the phone number, the virtual keyboard will only display numbers|
|Constraints:|Any contact information such as the email and phone number, cannot be left blank.|
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|14. PatientCareProviderViewContactInformation (US 03.03.01)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:|Patients and Care Providers can view the contact details of another Patient, given that their userid is visible|
|Trigger:|User clicks on the userid of the patient they wish to view the contact details for|
|Precondition:|Patient's userid must be visible|
|Postcondition:|System displays the contact details of the desired patient|
|Basic Flow:|1. Patient clicks on desired userid <br> 2. System queries for the contact information of the userid <br> 2. System displays the queried contact details|
|Qualities:|Query results should feel immediate. For a rule of thumb, the System should display the results within 1 seconds after the user clicked on the userid|
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:|A "User" refers to either the patient or the care provider who is using the app.|
|Open Issues:||

|User Case Name:|15. PatientAttachPhotoToRecordFromLiveCamera (US 02.06.01, 09.01.01, 09.01.02)|
|---|---|
|Participating Actors:| Patient |
|Goal:| Attach a photo to a record|
|Trigger:| Patient selects option to add photo record to an existing problem|
|Precondition:| Patient has opened the records of an existing problem|
|Postcondition:| Patient adds a photo record to a problem|
|Basic Flow:| 1. Patient selects option to add photo record to a problem <br> 2 Patient is prompted by the System with the camera to take a photo <br> 3. Patient takes a photo they would like to add as a record <br> 4. Patient confirms adding the attached photo <br> 4.1 Patient chooses to retake photo and is returned to the camera  <br> 5. System saves photos to the selected problem.  |
|Exceptions:| 2. Patient picture size > 64KB <br> 2.1 System displays relevant error <br> 2.2 Patient is prompted to retry the picture upload <br> 3. Patient cancels taking a photo <br> 3.1 System returns to record the Patient was viewing |
|Qualities:| System saves all photos in under 3 seconds|
|Constraints:| 1. Photo size must be < 64KB <br> 2. Photo count <= 10|
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|16. PatientCareProviderViewRecordPhoto (US 09.02.01, 09.03.01)|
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

|User Case Name:|17. PatientAddRecordGeoLocation (US 02.03.01, US 10.01.01)|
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

|User Case Name:|18. PatientProviderViewRecordLocation (US 10.02.01)|
|---|---|
|Participating Actors:| Patient, Care Provider|
|Goal:| View the location of a record attached to a problem|
|Trigger:| Actor selects the geolocation of a problem|
|Precondition:| Patient has an existing record of with a geolocation|
|Postcondition:| A map is presented to the Actor showing the location of the record|
|Basic Flow:| 1. Actor selects a the location attached to an existing record. <br> 2. A map is presented to the Actor, with the record's location marked.|
|Exceptions:| |
|Qualities:| Map will be presented to the user in less than one second|
|Constraints:| |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|19. PatientProviderViewAllRecordLocations (US 10.03.01)|
|---|---|
|Participating Actors:| Patient, Care Provider|
|Goal:| View all locations of records of which the patient has locations|
|Trigger:| Actor selects a the map button to display all record locations|
|Precondition:| Patient has an existing record of type location|
|Postcondition:| A map is presented to the Actor showing the locations of all records|
|Basic Flow:| 1. Actor selects the map button <br> 2. Actor is presented with a map of all a patients records|
|Exceptions:| |
|Qualities:| Map is presented to the user in under 2 seconds|
|Constraints:| |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|20. PatientEditProblemRecordOffline(US 08.01.01)|
|---|---|
|Participating Actors:| Patient|
|Goal:| Edit existing problem while offline|
|Trigger:| Actor selects the button to edit problem records while offline|
|Precondition:| 1. Patient has no network connectivity <br> 2. Patient has existing editable problem|
|Postcondition:| System syncs all edits to the problems with the server|
|Basic Flow:| 1. Actor selects edit button for a problem record <br> 2. Actor edits a problem record  <br> 3. Actor confirms changes made <br> 4. System internally saves changes made to records <br> 5. System syncs changes in the background once connection is restored  |
|Exceptions:| |
|Qualities:| Saving data once reconnected will be done without impeding the Actor|
|Constraints:| |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|21. PatientAddProblemRecordOffline(US 08.01.01)|
|---|---|
|Participating Actors:| Patient|
|Goal:| Add new problem or problem record while offline|
|Trigger:| Actor selects the button to add problem or problem records while offline|
|Precondition:| Patient has no network connectivity|
|Postcondition:| System syncs all edits to the problems and records with the server|
|Basic Flow:| 1. Actor selects edit button for a problem record <br> 2. Actor edits a problem record  <br> 3. Actor confirms changes made <br> 4. System internally saves changes made to records <br> 5. Connection is restored on the device <br> 6. System syncs all changes made while offline in the background |
|Exceptions:| |
|Qualities:| Saving data once reconnected will be done without impeding the Actor|
|Constraints:| |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|22. CareProviderAddPatient(US 07.01.01)|
|---|---|
|Participating Actors:| Care Provider, Patient|
|Goal:| Add assigned Patient to Care Provider|
|Trigger:| Care Provider selects button to add a new Patient|
|Precondition:| Care Provider is has been assigned a Patient|
|Postcondition:| Care Provider adds a Patient to their list of Patients|
|Basic Flow:| 1. Care Provider selects button to add new Patient <br> 2. Care Provider is prompted by the system to enter a name <br> 3. Care Provider enters the Patients name that they are assigned to and confirms <br> 4. System saves changes made <br> 5. System syncs changes in the background once connection is restored|
|Exceptions:| 2. Care Provider is not assigned to Patient <br> 2.1 System promts Care Provider that they do not have permission and to make another selection |
|Qualities:| System will attempt to autofill matches when searching for names|
|Constraints:| 1. Patient must exist 2. Patient must be assigned to Care Provider|
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|23. CareProviderBrowsePatientProblems(US 07.01.02)|
|---|---|
|Participating Actors:| Care Provider, Patient|
|Goal:| Add assigned patient to Care Provider|
|Trigger:| Care Provider selects button to view Patient problems|
|Precondition:| Care Provider is assigned a Patient and that Patient has been added under the Care Provider|
|Postcondition:| Care Provider views a Patients problems|
|Basic Flow:| 1. Care Provider selects button to view Patient from list of their Patients <br> 2. System retrieves Patient data <br> 3. System presents Patient problems to the Care Provider |
|Exceptions:| 2. Care Provider is offline <br> 2.1 System the Care Provider to turn restore connection
and try again |
|Qualities:| |
|Constraints:| System will display Patient data in under 2 seconds |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|24. CareProviderAddCommentPatientProblem(US 07.01.03)|
|---|---|
|Participating Actors:| Care Provider, Patient|
|Goal:| As a Care Provider add a comment record to a Patient problem|
|Trigger:| Care Provider selects button to add a comment record to a problem|
|Precondition:| Care Provider has opened and is viewing a Patient problem|
|Postcondition:| Care Provider adds a comment record to a Patient problem|
|Basic Flow:| 1. Care Provider selects button add comment record to Patient problem <br> 2. System prompts Care Provider to enter comment text <br> 3. Care Provider confirms entry <br> 4. System saves comment record to Patient problem |
|Exceptions:| 2. Comment longer than 300 characters <br> 2.1 System prompts Care Provider to retry character entry.|
|Qualities:| |
|Constraints:| Comment must be <= 300 characters|
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|25. CareProviderViewPatientsList (US 06.01.01)|
|---|---|
|Participating Actors:|Care Provider, Patient|
|Goal:| As a Care Provider view a list of all Patients assigned to the Care Provider|
|Trigger:| Care Provider presses button view Patient list|
|Precondition:||
|Postcondition:| Care Provider is presented with a list of all Patients assigned to them|
|Basic Flow:| 1. Care Provider presses button to view Patient list <br> 2. System presents Care Provider with a list of all Patients assigned to them. |
|Qualities:| System should be able to present a complete list of assigned patients in under one second|
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|26. SearchProblemRecordByKeywords (US 04.01.01)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:| Actor specifies a set of keywords used to search for problems or records containing all keywords specified|
|Trigger:| Actor selects search button in Problem List|
|Precondition:| Actor has selected search button in Problem list view and has specified keywords |
|Postcondition:| Actor is presented with Problems and Records matching all keywords|
|Basic Flow:| 1. Actor selects search button on Problem list <br> 2. System presents Actor with search box menu <br> 3. Actor enters keywords into the keyword section and confirms entry <br> 4. System presents Actor with Problems and Record matching all keywords|
|Qualities:| 1. System will return relevant information in under 2 seconds <br> 2. System will attempt to autofill keywords for the Actor|
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|27. SearchProblemRecordByKeywordNearGeoLocation (US 04.02.01)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:| Actor specifies a set of keywords used to search for problems or records containing all keywords specified near a specified geolocation|
|Trigger:| Actor selects search button in Problem List and chooses to specify a geolocation|
|Precondition:|Actor has selected search button in Problem list view and has specified keywords and geolocation |
|Postcondition:| Actor is presented with Problems and Records matching all keywords near specified geolocation|
|Basic Flow:| 1. Actor selects search button on Problem list <br> 2. System presents Actor with search box menu <br> 3. Actor enters keywords into the keyword section and confirms entry <br> 4. Actor clicks geolocation button and is prompted by the system to choose a geolocation <br> 5. Actor specifies geolocation and confirms <br> 6. Actor confirms search <br> 7. System presents Actor with all Problems and Records matching the specified keywords that are near the specified geolocation|
|Qualities:| 1. System will return relevant information in under 2 seconds <br> 2. System will attempt to autofill keywords for the Actor|
|Constraints:||
|Includes:| PatientCareProviderSearchProblemRecordByKeywords|
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|28. SearchProblemRecordByKeywordNearBodyLocation (US 04.03.01)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:| Actor specifies a set of keywords used to search for problems or records containing all keywords specified near a specified body-location|
|Trigger:| Actor selects search button in Problem List and chooses to specify a body-location|
|Precondition:|Actor has selected search button in Problem list view and has specified keywords and body-location |
|Postcondition:| Actor is presented with Problems and Records matching all keywords near specified body-location|
|Basic Flow:| 1. Actor selects search button on Problem list <br> 2. System presents Actor with search box menu <br> 3. Actor enters keywords into the keyword section and confirms entry <br> 4. Actor clicks body-location button and is prompted by the system to choose a body-location <br> 5. Actor specifies body-location and confirms <br> 6. Actor confirms search <br> 7. System presents Actor with all Problems and Records matching the specified keywords that are near the specified body-location|
|Qualities:| 1. System will return relevant information in under 2 seconds <br> 2. System will attempt to autofill keywords for the Actor|
|Constraints:||
|Includes:| PatientCareProviderSearchProblemRecordByKeywords|
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|29. PatientUploadsBodyLocationPhotos (US 11.01.01 and 11.03.01)|
|---|---|
|Participating Actors:| Patient |
|Goal:| Patient can upload photos of his body |
|Trigger:| Patient presses the upload button. |
|Precondition:| Patient is in the "body-location" section of the app. |
|Postcondition:| Uploaded photos of body are visible in the "body-location" section of the app. |
|Basic Flow:| 1. Patient presses the upload button <br> 2. System prompts user to add a front body photo and back body photo <br> 3. Patient submits a front and back body photo <br> 4. System stores both body-photos <br> 5. System returns to the "body-location" section of the app with new photos visible |
|Exceptions:| 2. System does not detect front-body photo <br> 2.1. System prompts user to add front-body photo <br> 2.2. Go to 3 <br> <br> 2. System does not detect back-body photo <br> 2.1. System prompts user to add back-body photo <br> 2.2. Go to 3 <br> <br> 3. Patient cancels submitting photo <br> 3.1. Got to 5|
|Qualities:| |
|Constraints:| |
|Includes:| |
|Extends:| PatientViewsBodyLocation |
|Related Artifacts:| |
|Notes:|  |
|Open Issues:|  |

|User Case Name:|30. PatientSelectsBodyLocation (US 11.02.01) |
|---|---|
|Participating Actors:| Patient |
|Goal:| Patient can reference a location on his body using his body-location photos |
|Trigger:| Patient clicks on the body-location photo or selects a point on the body-location photo |
|Precondition:| Patient knows which body-location to choose, and the body-location photo already exists and is currently visible within the app |
|Postcondition:| The selected body-location is referenced clearly |
|Basic Flow:| 1. Patient selects an existing body-location photos <br> 2. System displays the selected body-location photo <br> 3. Patient clicks on a point in the body-location photo <br> 4. System displays selected point <br> 5. Patient confirms selected point <br> 6. System references selected point as a body-location and returns to previous program flow |
|Exceptions:| 1. Patient cancels body-location photo selection <br> 1.1 System returns to previous program flow <br> <br> 3. Patient confirms the entire photo as a body-location <br> 3.1. Go to 6 <br> <br> 3. Patient cancels the current photo as a body-location <br> 3.1. Go to 1|
|Qualities:| |
|Constraints:| |
|Includes:| |
|Extends:| PatientViewsBodyLocation |
|Related Artifacts:| |
|Notes:|  |
|Open Issues:|  |

|User Case Name:|31. PatientViewsBodyLocation (US 11.04.01) |
|---|---|
|Participating Actors:| Patient |
|Goal:| Patient can see how a body-location point correlates to the body-location photo |
|Trigger:| Patient selects a body-location to view |
|Precondition:| Patient knows which body-location to choose, and the body-location photo is currently visible within the app |
|Postcondition:| The body-location is indicated clearly on the photo |
|Basic Flow:| 1. Patient selects a body-location point <br> 2. System displays the body-location photo <br> 3. System highlights specific body-location in the photo |
|Exceptions:|  |
|Qualities:|  |
|Constraints:|  |
|Includes:|  |
|Extends:|  |
|Related Artifacts:| |
|Notes:|  |
|Open Issues:|  |

|User Case Name:|32. AppSyncsWithCloud (WF 1)|
|---|---|
|Participating Actors:|System, Cloud|
|Goal:|Whenever the app syncs the Patient's problems and its related records, the system first encrypts the content before delivering it to the cloud.|
|Trigger:|System detects that a sync is possible.|
|Precondition:|New content is available to sync into the cloud|
|Postcondition:|New content exists in the cloud in a encrypted format|
|Basic Flow:|1. System detects that new content is available to sync <br> 2. System encrypts new content <br> 3. System delivers encrypted content to the cloud <br> 4. Cloud receives encrypted content.|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||

|User Case Name:|33. PatientCareProviderSearchesForProblem (WF 2)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:|The system consists of a smart search to improve query results for the user when they search for a problem or record.|
|Trigger:|User clicks on the search text field.|
|Precondition:|A search text field is visible on the screen|
|Postcondition:|Query results are displayed on the screen.|
|Basic Flow:|1. User clicks on the search text field <br> 2. System prompts user to type problem/record title he wishes to query by displaying a virtual keyboard <br> 3. User types problem/record title he wishes to query <br> 4. As user is typing, System continuously makes quick queries <br> 5. System displays these quick query results as recommendations to the user <br> 6. User clicks on recommendation <br> 7. System displays the problem/record which corresponds to the recommendation that the user clicked on |
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:|"User" to refers to either the patient or the care provider who is trying to search.|
|Open Issues:||


|User Case Name:|34. PatientAddsRecordPhotoThroughGallery (WF 3)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Rather than taking a live photo (which is the default), the patient can choose to upload an already existing photo in his phone's gallery|
|Trigger:|Patient presses the "upload from gallery" button|
|Precondition:|Patient has a photo in his gallery which he would like to upload. Patient is currently viewing some sort of "add photo" menu within the app.|
|Postcondition:|It is clearly evident to the patient that his photo has been uploaded to the app.|
|Basic Flow:|1. Patient presses the "upload from gallery" button <br> 2. System displays a browsing menu within the Gallery directory of the Android <br> 3. System prompts user to select the desired photo from the gallery <br> 4. User selects the desired photo from the gallery <br> 5. System uploads selected photo to the app <br> 6. System displays the uploaded photo within the app|
|Exceptions:|4. User cancels uploading photo <br> 4.1. System returns to the precondition state (original program flow)|
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|35. SystemNotifiesPatientOnProblem (WF 4)|
|---|---|
|Participating Actors:|Patient|
|Goal:|It is expected that the patient will be forgetful. As such, the app will regularly notify the patient to take record photos for the problems he subscribed to.|
|Trigger:|System detects that the next notification period has has started.|
|Precondition:|The patient has "subscribed" to the problem he wishes to be notified for.|
|Postcondition:|The patient is adding a new record for the notified problem.|
|Basic Flow:|1. System notifies user that the patient should add a new record to the problem <br> 2. Patient accepts the notification <br> 3. System opens the app and prompts user to add a new record to the subscribed problem <br> 4. Patient adds new record to the problem <br> 5. System stores new record to problem and rescedules the next notification|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|36. PatientCareProviderViewsStats (WF 5)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:|Patients and Care Providers can view some the basic statistic regarding a problem.|
|Trigger:|User presses the "View Statistic" button.|
|Precondition:|"View Statistic" button is visible.|
|Postcondition:|System displays the statistics of a problem.|
|Basic Flow:|1. User presses the "View Statistic" button <br> 2. System calculates the statistic of a given problem <br> 3. System displays the statistics of the problem|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|37. PatientCareProviderSelectFrenchMode (WF 6)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:|Since this app is used in Canada, bilingual (English and French) support is recommended.|
|Trigger:|User changes the language from English to French and confirms this setting.|
|Precondition:|The user is not currently using French as the default language and in the settings section of the app.|
|Postcondition:|The system displays internal UI text in French.|
|Basic Flow:|1. User changes language from English to French in settings <br> 2. User confirms changes in settings <br> 3. System changes mode from Enlgish to French <br> 4. From now on (and until these settings are reverted, the System displays all its internal text in French|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||
