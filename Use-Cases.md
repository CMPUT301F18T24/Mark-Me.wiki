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


|User Case Name:|PatientRecordProblem (US 01.01.01-03)|
|---|---|        
|Participating Actors:|Patient|
|Goal:| Record a problem|
|Trigger:| Patient presses button to record a problem|
|Precondition:| None|
|Postcondition:| Problem is recorded according to user settings|
|Basic Flow:| 1.Patient is prompted to add a title, description, and date to the problem <br> 2.Patient submits their title, description, and date <br> 3. System prompts the Patient to choose the body location <br> 4. Patient chooses the location of the problem on their body. <br> 5. System saves the users problem  |
|Qualities:| User is able to add a title, description, and date to a problem|
|Constraints:| Title must be <= 30 characters, description must be <= 300 characters|

|User Case Name:|PatientViewsListOfProblems|
|---|---|
|Participating Actors:|Patient|
|Goal:|View a list of patient’s problems.|
|Trigger:|Patient presses button to delete a problem.|
|Precondition:|Problem to delete must already exist.|
|Postcondition:|Problem is deleted.|
|Basic Flow:|1. Patient is prompted to confirm deletion. <br> 2. Patient presses confirm. <br> 3. System removes the problem and all dependant records, body locations and notifications from storage.|
