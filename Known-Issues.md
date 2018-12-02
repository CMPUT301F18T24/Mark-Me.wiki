Here is a list of faults that still need to be fixed:
* The elastic search automatically merges duplicate entries for us. This may not be the behavior we want in the future, I will note this now and investigate it later.
* Spinner (Drop down list) screws full screen view and nav bar in RecordInfoActivity
* After you create a problem, if you click on an existing problem, the application crashes.
* If you add a record to a problem and click "No" on the prompt for entering a map location, the body view does not update.
* The map does not update when you add a location to it from a record.

Solved:
* Clicking on the "gallery" button in the navbar crashes the application.
* List of problems does not show a new problem is added until you press the "add" button again. This is not reproducible on the emulators. !! -- Not tested on an actual device, working on emulators -- !!
* Editing record from the map view crashes
* Elastic Search only returns up to 10 results in postman. I need to do further testing to check whether this impacts JestDroid in the android applications.
* If you go into the recordinfoactivity through the map without selecting a problem, the app crashes when you take a photo.
