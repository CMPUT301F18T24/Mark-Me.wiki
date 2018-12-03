|User Case Name:|1. PatientCreatesNewProblem (US 01.01.01, US 01.01.02, US 01.01.03)|
|---|---|        
|Participating Actors:|Patient|
|Goal:| Record a new problem|
|Trigger:| Patient presses the button to create a new problem.|
|Precondition:| None|
|Postcondition:| Problem is recorded according to information provided by user.|
|Basic Flow:| 1. The system prompts the user to add a title, description, and date to the problem. <br> 2. Patient confirms their title, description, and date. <br> 3. System saves the users problem.|
|Exceptions:| 2. Patient enters title > 30 characters or description > 300 characters. <br> 2.1 System displays a corresponding error. <br> 2.2 System returns to step 2. |
|Constraints:| Title must be <= 30 characters, description must be <= 300 characters|

|User Case Name:|2. PatientDeleteProblem (US 01.04.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Delete an existing problem.|
|Trigger:|Patient presses the button to delete a problem.|
|Precondition:|The problem must exist.|
|Postcondition:|Problem is deleted.|
|Basic Flow:|1. System prompts patient to confirm deletion. <br> 2. Patient presses confirm. <br> 3. System removes the problem and all dependent records, body locations and notifications from storage.|
|Exceptions:|2. Patient presses cancel <br> 2.1. Return to original program flow where the existing problem is still view-able|

|User Case Name:|3. PatientEditsAProblems (US 01.03.01, US 01.01.02, US 01.01.03)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Edit a problem.|
|Trigger:|Patient presses the button to edit a problem.|
|Precondition:|Patient must have at least one problem|
|Postcondition:|Problem information is updated with the new information provided by the patient.|
|Basic Flow:|1. The System makes the time, date and information editable. <br> 2. The Patient edits the information and presses save. <br> 3. The System updates the information in storage.|
|Exceptions:| 2. If user enters title > 30 characters or description > 300 characters. <br> 2.1 System displays a corresponding error. <br> 2.2 System returns to step 2. |
|Constraints:| Title must be <= 30 characters, description must be <= 300 characters|

|User Case Name:|4. PatientViewsListOfProblems (US 01.02.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|View a list of a patient’s problems.|
|Trigger:|The Patient opens a list view of all their problems.|
|Precondition:|None|
|Postcondition:|A list of all Problems is displayed.|
|Basic Flow:|1. The system displays a list of all problems for a patient.|
|Exception:|1. System does not find any Problems associated to the Patient. <br> 1.1. System displays an empty list and notifies the user that no Problem exists.|
|Qualities:|The first 10 records are loaded in <1 second.|

|User Case Name:|5. PatientCreatesRecordForAProblem (US 01.05.01, 02.02.01, 02.08.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Create and add a new record to an existing problem.|
|Trigger:|Patient presses a button create a new record.|
|Precondition:|The problem that the record will be added to must already exist and is visible to the patient.|
|Postcondition:|New Record is added to the existing problem.|
|Basic Flow:|1. Patient selects the problem that will contain the new record. <br> 2. Patient presses the button to create a new record <br> 3. System appends a new record to the selected problem and associates a timestamp to the Record <br> 4. System displays empty, modifiable, record to Patient <br> 5. Patient modify's empty record and confirms input <br> 6. System saves record data|
|Qualities:||
|Constraints:||
|Includes:|PatientSpecifiesBodyLocationForRecord (02.04.01), PatientSpecifiesTitleOrCommentForRecord (02.05.01), PatientSpecifiesGeoLocationForRecord (US 02.03.01, US 10.01.01)|
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|6. PatientCareProviderViewRecordOfProblem (US 02.01.01)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:|A list of Records for a given problem is presented to the user.|
|Trigger:|Selecting and opening problem of the patient|
|Precondition:|The user is currently viewing a list of problems.|
|Postcondition:|A list of records for the given problem is displayed|
|Basic Flow:|1. User selects a problem from the list of problems. <br> 2. System queries all records associated to the problem <br> 3. System displays each record using its title, description, photo, etc.|
|Exception:|2. System does not find any records associated to the problem. <br> 2.1. System displays an empty list and notifies the user that no records exists.|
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
|Goal:|Patient specifies a body-location for a record.|
|Trigger:|Patient clicks the body-location field on a record.|
|Precondition:|Patient is viewing the record that they wish to associate a body-location.|
|Postcondition:|Record displays the body-location that was selected by the user.|
|Basic Flow:|1. Patient clicks on the body-location field. <br> 2. System displays all the body-locations and prompts patient to select a body-location. <br> 3. Patient selects body-location. <br> 4. System adds the new body-location to the record and displays it.|
|Exceptions:|2. No body-locations exist. <br> 2.1. System prompts user to first add the required body-locations. <br> 2.2. Return to the precondition.|
|Qualities:||
|Constraints:||
|Includes:|PatientSelectsBodyLocation (US 11.02.01)|
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|8. PatientSpecifiesTitleOrCommentForRecord (02.05.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Patient specifies a title or comment for a record.|
|Trigger:|Patient clicks the title/comment field on a record.|
|Precondition:|Patient is viewing the record that he wishes to associate a title or comment.|
|Postcondition:|Record displays the new title and comment given by the user.|
|Basic Flow:|1. Patient clicks on the title or comment text field. <br> 2. System displays keyboard input and prompts user to enter title. <br> 3. User enters title or comment into the text field. <br> 4. User clicks away from the keyboard or hits enter. <br> 5. System updates the information for the record and displays it. <br>|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:|For consistency, we should perhaps limit the title length to 30 characters and comment length to 300 characters as per US 01.01.02 and US 01.01.03?|

|User Case Name:|9. CareProviderAddCommentRecordPatientProblem (02.07.01, 07.01.03)|
|---|---|
|Participating Actors:|Care Provider|
|Goal:|Care Provider adds a comment record to a patient problem.|
|Trigger:|Care Provider presses the button to add a comment record to a patient's problem.|
|Precondition:|Care Provider is viewing a patient's problem.|
|Postcondition:|Care Provider adds a comment record to a patient problem.|
|Basic Flow:|1. Care Provider presses the button to add a comment record. <br> 2. System displays an empty record and prompts Care Provider to type a comment for the record. <br> 3. Care Provider submits a comment. <br> 4. System creates a new record with the given comment and adds it to the list of records for the specified problem.|
|Exceptions:|3. Care Provider cancels adding a new comment record. <br> 3.1. System returns to the precondition state. <br> <br> 3. Care Provider submits an empty comment. <br> 3.1. System prompts user to submit a valid (non-empty) comment. <br> 3.2. Go to 3|
|Qualities:||
|Constraints:| Comment must be <= 300 characters |
|Includes:|PatientSpecifiesTitleOrCommentForRecord (02.05.01)|
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:|For consistency, perhaps we should limit the comment length to 300 characters as per US 01.01.02 and US 01.01.03?|

|User Case Name:|10. PatientGetsExampleOfHowToTakePhoto (02.09.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|System overlays an example outline on the live camera while taking a photo for a record.|
|Trigger:|Patient presses the button for adding a new photo to the record.|
|Precondition:|Patient is viewing an existing record and has selected the body-location for which they will be taking a photo.|
|Postcondition:|An example of how the photo should be taken is displayed.|
|Basic Flow:|1. Patient presses the button for adding a new photo to the record <br> 2. System prompts a live-camera with an overlay example of how they should line-up his body-location part. <br> 3. Patient lines up his body-part as illustrated by the overlay. <br> |
|Exceptions:|3. Patient hits a cancel button. <br> 3.1. System returns to the precondition state.|
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|11. PatientViewPhotoRecordsInSlideShow (02.10.01)|
|---|---|
|Participating Actors:|Care Provider, Patient|
|Goal:|Patient views photo records for a problem in slide show mode.|
|Trigger:|Patient presses the play button.|
|Precondition:|Patient is viewing an existing problem with existing photo records.|
|Postcondition:|Patient returns to the existing problem with the list of records.|
|Basic Flow:|1. Patient taps the screen. <br> 2. System displays the next photo record in the queue. <br> 3. Repeat 1 and 2 until the queue is empty. <br> 4. Return to the original problem.|
|Exceptions:|2. Patient cancels slideshow by pressing a return button. <br> 2.1. Go back to pre-condition.|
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
|Goal:|Patient creates a new user profile using information provided by the user|
|Trigger:|Patient presses the button to create a user profile.|
|Precondition:|Patient is not currently logged into any user profile.|
|Postcondition:|Patient is logged into their new user profile and can see the information corresponding to their user profile.|
|Basic Flow:| 1. Patient presses the button to create a user profile. <br> 2. System prompts user to enter a userid as well as a password, email address, and phone number which will be associated to that userid. <br> 3. Patient enters a userid, password, email address, and phone number. <br> 4. System verifies correctness of the patient's input. <br> 5. System stores the new user profile information. <br> 6. System automatically logs the patient in and displays the home menu of the app.|
|Exceptions:| 3. User cancels creating new user profile. <br> 3.1. System return to precondition state. <br> 4. userid is less than 8 characters in length. <br> 4.1. System notifies to user that character length is too short. <br> 4.2. Patient accepts notification. <br> 4.3. Go to 2. <br> 4. userid is not unique. <br> 4.1. System notifies to user that the userid is already taken. <br> 4.2. Patient accepts notification. <br> 4.3. Go to 2.|
|Qualities:| Enforce users to enter a correct email and phone number. |
|Constraints:|* userid has a minimum character length of 8 <br> * userid is unique|
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:|It is not a requirement for user profiles to have a password. However, it makes sense to associate a password to a user profile (in a security point of view).|
|Open Issues:||

|User Case Name:|13. PatientEditsContactInformation (US 03.02.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Patients modifies the email address or phone number associated to their user profiles.|
|Trigger:|Patient clicks on the specific contact detail they want to edit (ie. email text field or phone number text field).|
|Precondition:|Patient has logged into his user profile and the system is displaying their contact information.|
|Postcondition:|System displays the new contact information|
|Basic Flow:|1. Patient clicks on the desired contact detail they wants to edit <br> 2. System opens the keyboard input. <br> 3. Patient enters and submits new contact details. <br> 4. System adds the new contact details and displays it.|
|Exceptions:|4. Entered contact details are invalid. <br> 4.1. System notifies the patient that the contact details are invalid. 4.2. Patient accepts the notification. <br> 4.3. Go to 2.|
|Qualities:|Constrain keyboard inputs to only take valid character entries. For example, if the user wishes to edit the phone number, the virtual keyboard will only display numbers.|
|Constraints:|Any contact information such as the email and phone number, cannot be left blank.|
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|14. PatientCareProviderViewContactInformation (US 03.03.01)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:|User views their own contact details or a Care Providers views the contact details of a patient that has given them permission.|
|Trigger:|User clicks on the userid of the patient of which they want to view the contact details.|
|Precondition:|Patient's userid must be visible.|
|Postcondition:|System displays the contact details of the desired patient.|
|Basic Flow:|1. User clicks on desired userid. <br> 2. System queries for the contact information of the userid. <br> 2. System displays the resulting contact details.|
|Exceptions:|2. System was unable to query contact information for userid. <br> 2.1. System displays an error message informing the user why the query had failed (eg. connection was lost).|
|Qualities:|The System should display the results within 1 seconds after the user clicked on the userid|
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:|A "User" refers to either the patient or the care provider who is using the app.|
|Open Issues:||

|User Case Name:|15. PatientAttachPhotoToRecordFromLiveCamera (US 02.06.01, 09.01.01, 09.01.02, 11.06.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:| Attach a photo to a problem record|
|Trigger:| Patient selects option to add photo record to an existing problem.|
|Precondition:| Patient has opened the records of an existing problem.|
|Postcondition:| Patient adds a photo record to a problem.|
|Basic Flow:| 1. Patient selects option to add photo record to a problem. <br> 2 Patient is prompted by the System with the camera to take a photo. <br> 3. Patient takes a photo they would like to add as a record. <br> 4. Patient confirms adding the attached photo. <br> 5. System saves photos to the selected problem. |
|Exceptions:| 3. Patient cancels taking a photo <br> 3.1 System returns to record the Patient was viewing. <br> 4.1 Patient chooses to retake photo and is returned to the camera |
|Qualities:| System saves all photos in under 3 seconds|
|Constraints:| 1. Photo size must be < 64KB <br> 2. Photo count <= 10|
|Includes:|PatientGetsExampleOfHowToTakePhoto (02.09.01)|
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|16. PatientCareProviderViewRecordPhoto (US 09.02.01, 09.03.01)|
|---|---|
|Participating Actors:| Patient, Care Provider|
|Goal:| View a photo attached to a problem record.|
|Trigger:| User selects one of the photos attached to a record.|
|Precondition:| User has opened an existing record with at least one photo.|
|Postcondition:| Photo is opened and presented to the user.|
|Basic Flow:| 1. User selected a photo to open. <br> 2. System presents the selected photo to the user. <br> 3. User closes photo viewer. <br> 4. System returns the user to the record view.|
|Exceptions:| 2. Photo fails to open. <br> 2.1 User is presented with a relevant error. <br> 2.2 User is returned to the problem record they were viewing.|
|Qualities:| Photo will open and be presented to the user in under 1 second.|
|Constraints:| |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|17. PatientSpecifiesGeoLocationForRecord (US 02.03.01, US 10.01.01)|
|---|---|
|Participating Actors:| Patient|
|Goal:| Patient adds a geo-locations to some record.|
|Trigger:| Patient selects option to add a geo-location to an existing record.|
|Precondition:| Patient is viewing a record.|
|Postcondition:| Patient adds a geo-location to the record.|
|Basic Flow:| 1. Patient selects the option to attach a location to an existing record. <br> 2. The system presents the patient with a map and prompts them to select a location. <br> 3. Patient selects a location on the map. <br> 4. System saves selected location.|
|Exceptions:| 2. Patient has location settings off on their device <br> 2.1. System prompts patient to turn on location permission for the application <br> 2.2. System returns to the record Patient was viewing.|
|Qualities:| 1. System will save selected location in under one second|
|Constraints:| User must have location settings enabled.|
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|18. PatientCareProviderViewRecordLocation (US 10.02.01)|
|---|---|
|Participating Actors:| Patient, Care Provider|
|Goal:| View the location of a record attached to a problem.|
|Trigger:| User selects the geo-location of a problem.|
|Precondition:| Patient has an existing record of with a geo-location.|
|Postcondition:| A map is presented to the user showing the location of the record.|
|Basic Flow:| 1. User selects a location attached to an existing record. <br> 2. The system presents a map to the user with the record's location marked.|
|Exceptions:| 2. The system was unable to load the map. <br> 2.1. The system displays an error message notifying the user why the system was unable to load the map (eg. connection was lost). |
|Qualities:| Map will be presented to the user in less than one second. |
|Constraints:| |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|19. PatientCareProviderViewAllRecordLocations (US 10.03.01)|
|---|---|
|Participating Actors:| Patient, Care Provider|
|Goal:| View all locations of records of which the patient has locations.|
|Trigger:| User selects a the map button to display all record locations.|
|Precondition:| Patient has an existing records with geo-locations.|
|Postcondition:| A map is presented to the user showing the locations of all records|
|Basic Flow:| 1. User presses the map button. <br> 2. The system presents a map to the user of the patient's records.|
|Exceptions:| 2. The system was unable to load the map. <br> 2.1. The system displays an error message notifying the user why the system was unable to load the map (eg. connection was lost). |
|Qualities:| Map is presented to the user in under 2 seconds.|
|Constraints:| |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|20. PatientEditsProblemOrRecordOffline(US 08.01.01, 11.09.01)|
|---|---|
|Participating Actors:| Patient|
|Goal:| Edit existing problem while offline.|
|Trigger:| User selects the button to edit problems or records while offline.|
|Precondition:| 1. Patient has no network connectivity. <br> 2. Patient has existing editable problem or record.|
|Postcondition:| System syncs all edits to the problems with the server|
|Basic Flow:| 1. User selects edit button for a problem or record <br> 2. User edits a problem or record  <br> 3. User confirms changes. <br> 4. System internally saves changes made to problems or records. <br> 5. Connection is restored on the device. <br> 6. System syncs all changes made while offline in the background.|
|Exceptions:| |
|Qualities:|Saving data once reconnected will be done without impeding the user.|
|Constraints:| |
|Includes:|PatientSpecifiesBodyLocationForRecord (02.04.01), PatientSpecifiesTitleOrCommentForRecord (02.05.01), PatientSpecifiesGeoLocationForRecord (US 02.03.01, US 10.01.01)|
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|21. PatientAddProblemOrRecordOffline(US 08.01.01)|
|---|---|
|Participating Actors:| Patient|
|Goal:| Add new problem or problem record while offline.|
|Trigger:| User selects the button to add problem or records while offline.|
|Precondition:| Patient has no network connectivity.|
|Postcondition:| System syncs all edits to the problems and records with the server.|
|Basic Flow:| 1. User selects add button for a problem or record. <br> 2. User adds a problem or record  <br> 3. User confirms changes. <br> 4. System internally saves changes made to problems or records <br> 5. Connection is restored on the device. <br> 6. System syncs all changes made while offline in the background. |
|Exceptions:| |
|Qualities:| Saving data once reconnected will be done without impeding the user.|
|Constraints:| |
|Includes:|PatientSpecifiesBodyLocationForRecord (02.04.01), PatientSpecifiesTitleOrCommentForRecord (02.05.01), PatientSpecifiesGeoLocationForRecord (US 02.03.01, US 10.01.01)|
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|22. CareProviderAddPatient(US 07.01.01)|
|---|---|
|Participating Actors:| Care Provider, Patient|
|Goal:| A Patient assigns themselves a Care Provider.|
|Trigger:| Patient selects button to add a new care provider|
|Precondition:|Care provider exists.|
|Postcondition:| Care Provider gets a new patient added to their list of patients.|
|Basic Flow:| 1. Patient selects button to add new care provider. <br> 2. System prompts Patient to enter a name. <br> 3. Patients enters care provider's name and confirms. <br> 4. System saves changes.|
|Exceptions:|3. Patient presses cancel button. <br> 3.1. System returns to original program flow. <br> <br> 4. System discovers that the entered care provider name does not exist. <br> 4.1. System notifies user that the entered name is incorrect. <br> 4.2. Go to 2.|
|Qualities:| System will attempt to auto-fill matches when searching for names|
|Constraints:| 1. Patient must be assigned to care provider.|
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|23. CareProviderBrowsePatientProblems(US 07.01.02)|
|---|---|
|Participating Actors:| Care Provider, Patient|
|Goal:| Care providers views a list of patient's problems.|
|Trigger:| Care Provider selects button to view a patient's problems.|
|Precondition:| Care Provider is assigned a Patient.|
|Postcondition:| Care Provider sees a view of a patients problems.|
|Basic Flow:| 1. Care Provider selects button to view patient from list of their patients. <br> 2. System retrieves patient data <br> 3. System presents patient problems to the Care Provider.|
|Exceptions:| 2. Care Provider is offline. <br> 2.1 System prompts the Care Provider to restore connection and try again |
|Qualities:| |
|Constraints:| System will display Patient data in under 2 seconds |
|Includes:| |
|Extends:| |
|Related Artifacts:| |
|Notes:| |
|Open Issues:| |

|User Case Name:|24. CareProviderViewsPatientsList (US 06.01.01)|
|---|---|
|Participating Actors:|Care Provider, Patient|
|Goal:| Care Provider views a list of their Patients|
|Trigger:| Care Provider presses a button to view Patient list.|
|Precondition:||
|Postcondition:| Care Provider is presented with a list of all Patients assigned to them.|
|Basic Flow:| 1. Care Provider presses button to view Patient list. <br> 2. System queries for the care provider's assigned patients. <br> 3.presents Care Provider with a list of all Patients assigned to them.|
|Exceptions:| 2. System receives an empty query result. <br> 2.1. System displays an empty list of patients and notifies the Care Provider that no patients are assigned to him.|
|Qualities:| System should be able to present first 10 entries of assigned patients in under one second.|
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|25. SearchProblemOrRecordsByKeywords (US 04.01.01)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:| User specifies a set of keywords to search for problems or records and is presented with all records or problems matching all specified keywords.|
|Trigger:| User selects search button.|
|Precondition:| |
|Postcondition:| User is presented with Problems and Records matching all keywords|
|Basic Flow:| 1. System presents user with search box menu <br> 2. User enters keywords into the keyword section and confirms entry. <br> 3. System presents user with Problems and Records matching all keywords.|
|Exceptions:| 2. User enters empty keyword. <br> 2.1. System queries for all potential results. <br> 2.2. Go to 3. <br> <br> 3. System was unable to query any results. <br> 3.1. System notifies user with an error message as to why query was unsuccessful (eg. connection was lost or no matching keywords).|
|Qualities:| 1. System will return relevant information in under 2 seconds. <br> 2. System will attempt to auto-fill keywords for the user.|
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|26. SearchProblemOrRecordByKeywordNearGeoLocation (US 04.02.01)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:| User specifies a set of keywords and chooses a geo-location to search for problems or records and is presented with all records or problems containing all keywords specified and near the specified geo-location.|
|Trigger:| User selects search button and chooses to search by geo-location|
|Precondition:||
|Postcondition:| User is presented with Problems and Records matching all keywords and near a specified geo-location|
|Basic Flow:| 1. User selects search button. <br> 2. System presents User with search box menu. <br> 3. User enters keywords into the keyword section and confirms entry. <br> 4. User clicks geo-location button and is prompted by the system to choose by geo-location. <br> 5. User selects geo-location on a map. <br> 6. User confirms search. <br> 7. System presents User with all Problems and Records that are near the specified geo-location.|
|Exceptions:|4. The system was unable to prompt the user with a map (eg. unable to load map). <br> 4.1. The system notifies user of map error and cause (eg. connection was lost). <br> 4.2. The user accepts the notification. <br> 4.3. The system returns to the original program flow. <br> <br>7. System was unable to query any results. <br> 7.1. System notifies user with an error message as to why the query was unsuccessful (eg. connection was lost or no matching keywords).|
|Qualities:| 1. System will return relevant information in under 2 seconds <br> 2. System will attempt to auto-fill keywords for the User.|
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|27. SearchProblemOrRecordByKeywordNearBodyLocation (US 04.03.01)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:| User specifies a set of keywords and a body-location used to search for problems or records and is presented with all records or problems containing all keywords specified and near the specified body-location.|
|Trigger:| User selects search button and chooses to specify a body-location.|
|Precondition:| |
|Postcondition:| User is presented with Problems and Records that match all keywords and in a specified body-location.|
|Basic Flow:| 1. User selects search button. <br> 2. System presents User with search box menu. <br> 3. User enters keywords into the keyword section and confirms entry. <br> 4. User clicks body-location button and is prompted by the system to choose a body-location. <br> 5. User specifies body-location. <br> 6. User confirms search. <br> 7. System presents User with all Problems and Records matching the specified keywords and are near the specified body-location|
|Exceptions:| 3. User presses the cancel button. <br> 3.1. System returns user to previous program flow. <br> <br> 7. System was unable to query any body-locations that match the keyword. <br> 7.1. System notifies user with error message <br> 7.2. User confirms error message <br> 7.3. Go to 3.|
|Qualities:| 1. System will return relevant information in under 2 seconds <br> 2. System will attempt to auto-fill keywords for the User.|
|Constraints:||
|Includes:| |
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|28. PatientUploadsBodyLocationPhotos (US 11.01.01 and 11.03.01)|
|---|---|
|Participating Actors:| Patient|
|Goal:| Patient uploads photos of their body |
|Trigger:| Patient presses the upload button. |
|Precondition:| Patient is in the "body-location" section of the app.|
|Postcondition:| Uploaded photos of body are visible in the "body-location" section of the app.|
|Basic Flow:| 1. Patient presses the upload button. <br> 2. System prompts user to add a front body photo and back body photo. <br> 3. Patient takes a front and back body photo. <br> 4. System stores both body-photos. <br> 5. System returns to the "body-location" section of the app with new photos visible. |
|Exceptions:| 2. System does not detect front-body photo. <br> 2.1. System prompts user to add front-body photo. <br> 2.2. Go to 3. <br> 2. System does not detect back-body photo <br> 2.1. System prompts user to add back-body photo <br> 2.2. Go to 3. <br> 3. Patient cancels submitting photo. <br> 3.1. Got to 5.|
|Qualities:| |
|Constraints:| |
|Includes:| |
|Extends:| PatientViewsBodyLocation |
|Related Artifacts:| |
|Notes:|  |
|Open Issues:|  |

|User Case Name:|29. PatientSelectsBodyLocation (US 11.02.01, US 11.04.01, US 11.05.01) |
|---|---|
|Participating Actors:| Patient|
|Goal:| Patient references a location on their body using their body-location photos. |
|Trigger:| Patient clicks on a point on the body. |
|Precondition:| |
|Postcondition:| The selected body-location is referenced clearly. |
|Basic Flow:| 1. Patient clicks on a point on the body. <br> 2. System highlights specific body-location in the photo.|
|Exceptions:| 1. Patient cancels body-location photo selection <br> 1.1 Return to precondition.|
|Qualities:| |
|Constraints:| |
|Includes:| |
|Extends:| PatientViewsBodyLocation |
|Related Artifacts:| |
|Notes:|  |
|Open Issues:|  |

|User Case Name:|30. PatientLabelBodyLocationPhoto (US 11.08.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:| Patient adds a label to a body photo|
|Trigger:|Patient is signed in and has an existing problem with a record photo|
|Precondition:|Patient has navigated to a list of records for a specific Body Location|
|Postcondition:| 1. System displays a record at the top of the record list <br> 2. Patient long taps the header <br> 3. Patient is prompted by the system to add a label to the image <br> 4. The user enters the label and presses Ok. <br> 5. Label is applied to the image. |
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|31. PatientCareProviderSignup (US 03.04.01, 03.05.01)|
|---|---|
|Participating Actors:|User|
|Goal:| User signs up for the app|
|Trigger:|User launches the app and clicks Sign Up|
|Precondition:|App has just been launched, not currently signed in|
|Postcondition:|The user creates an account and is signed in, navigates to main screen|
|Basic Flow:|1. User clicks Sign Up button. <br> 2. User enters email, username, phone number. <br> 3. System verifies input. <br> 4. System saves settings. <br> User is logged into application and brought to main screen|
|Exceptions:| 2. User name less than 8 characters <br> 2.1 User is prompted to fix their input <br> 3. Phone number is incorrect format <br> 3.1 User is prompted to correct their phone number input <br> 4. User email is incorrect <br> 4.1 User is prompted to correct their email input |
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|32. PatientGenerateShortCode (US 03.06.01, US 03.07.01)|
|---|---|
|Participating Actors:|Patient|
|Goal:| Patient generates short code, which can be scanned to sign in as them|
|Trigger:|Patient is signed in|
|Precondition:|Patient has navigated to the Generate Code activity|
|Postcondition:|The patient creates a short code, which can be shared to sign in as them or view their records|
|Basic Flow:|1. User clicks Generate Code button. <br> 2. System calculates and generate a new unique short code for the user <br> 3. Short code is displayed to the Patient <br> 4. System and Patient save the short code.|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|33. AppSyncsWithCloud (WF 1)|
|---|---|
|Participating Actors:|System, Cloud|
|Goal:| System encrypts data being delivered to the cloud.|
|Trigger:|System detects that a sync is possible.|
|Precondition:|New content is available to sync into the cloud|
|Postcondition:|New content exists in the cloud in a encrypted format.|
|Basic Flow:|1. System detects that new content is available to sync. <br> 2. System encrypts new content. <br> 3. System delivers encrypted content to the cloud. <br> 4. Cloud receives encrypted content.|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||

|User Case Name:|34. PatientCareProviderSearchesForProblem (WF 2)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:| The System displays the most 3 recent searches when performing a search operation|
|Trigger:|User clicks on the search text field.|
|Precondition:|A search text field is visible on the screen.|
|Postcondition:|Query results are displayed on the screen.|
|Basic Flow:|1. User clicks on the search button. <br> 2. System displays the 3 most recent searches. <br> 3. User clicks on recommendation. <br> 7. System displays problem/records with those search results.|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||


|User Case Name:|35. PatientAddsRecordPhotoThroughGallery (WF 3)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Patient uploads a problem record photo from their phone gallery rather than the live camera|
|Trigger:|Patient presses the "upload from gallery" button|
|Precondition:|Patient has a photo in their gallery. Patient is currently viewing "add photo" menu.|
|Postcondition:||
|Basic Flow:|1. Patient presses the "upload from gallery" button. <br> 2. System prompts user to select the desired photo from the gallery. <br> 3. System displays a browser for selecting a photo from gallery. <br> 4. User selects the desired photo from the gallery. <br> 4. System updates the record with the new photo.|
|Exceptions:|4. User cancels uploading photo <br> 4.1. System returns to the precondition state. |
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|36. SystemNotifiesPatientOnProblem (WF 4)|
|---|---|
|Participating Actors:|Patient|
|Goal:| System notifies the patient when it is time to make an update to a problem|
|Trigger:|System determines it needs to trigger a notification.|
|Precondition:|The patient has set a notification timer on the problem.|
|Postcondition:|The patient is adding a new record for the notified problem.|
|Basic Flow:|1. System notifies the user with a push notification. <br> 2. Patient accepts the notification <br> 3. System opens the app and prompts user to add a new record to the subscribed problem. <br> 4. Patient adds new record to the problem <br> 5. System stores new record to problem and reschedules the next notification.|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|37. PatientCareProviderViewsStats (WF 5)|
|---|---|
|Participating Actors:|Patient|
|Goal:|Patients views some basic statistics regarding a problem.|
|Trigger:|Patient presses the "View Statistics" button.|
|Precondition:||
|Postcondition:|System displays the statistics of a problem.|
|Basic Flow:|1. Patient presses the "View Statistic" button <br> 2. System calculates and displays the number of records that were not reviewed by the care provider.|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||

|User Case Name:|38. PatientCareProviderSelectLanguageMode (WF 6)|
|---|---|
|Participating Actors:|Patient, Care Provider|
|Goal:| The System text is translated entirely to French|
|Trigger:|User changes the language mode.|
|Precondition:||
|Postcondition:|The system changes UI text language.|
|Basic Flow:|1. User changes language settings. <br> 2. User confirms changes in settings. <br> 3. System changes language according to the one selected by the user. <br> 4. System saves settings.|
|Exceptions:||
|Qualities:||
|Constraints:||
|Includes:||
|Extends:||
|Related Artifacts:||
|Notes:||
|Open Issues:||
