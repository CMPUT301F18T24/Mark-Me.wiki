Here is a list of faults that still need to be fixed:
* When editing a record, the record list view does not update until we exit to the problem list and navigate back to the record list. This is kinda dealt with because you always get taken back to the body view before returning to the record list. This may still break if we implement allowing the user to go back to the record list.
* The application gets stuck in the LiveCameraActivity. This is because the image we're returning is too large for the intent to handle.
* The elastic search automatically merges duplicate entries for us. This may not be the behavior we want in the future, I will note this now and investigate it later.
* Editing record from the map view crashes
* Spinner (Drop down list) screws full screen view and nav bar in RecordInfoActivity
* Elastic Search only returns up to 10 results in postman. I need to do further testing to check whether this impacts JestDroid in the android applications.
* After you create a problem, if you click on an existing problem, the application crashes.
* If you go into the recordinfoactivity through the map without selecting a problem, the app crashes when you take a photo.
* If you add a record to a problem and click "No" on the prompt for entering a map location, the body view does not update.
* The map does not update when you add a location to it from a record.

Solved:
* Clicking on the "gallery" button in the navbar crashes the application.
* List of problems does not show a new problem is added until you press the "add" button again. This is not reproducible on the emulators. !! -- Not tested on an actual device, working on emulators -- !!