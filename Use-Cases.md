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

|User Case Name:|View Records of a Problem|
|---|---|
|Participating Actors:|Patient, Care Provider|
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

|User Case Name:|Add Record to a Problem|
|---|---|
|Participating Actors:|Patient|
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

|User Case Name:|Add Care Comment to a Problem's Record|
|---|---|
|Participating Actors:|Care Provider|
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

|User Case Name:|Add Photo to a Record|
|---|---|
|Participating Actors:|Patient|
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

|User Case Name:|Select Geo-location for a Record|
|---|---|
|Participating Actors:|Patient|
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

|User Case Name:|Select Body-location for a Record|
|---|---|
|Participating Actors:|Patient|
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