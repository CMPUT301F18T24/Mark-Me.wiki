Important information discussed during each meeting, refer to these to catch up if you missed any of the meetings.

October 16, 2018   Meeting #1
Driving design decisions:
- Intuitive design > usability without tutorial.
- Flexible design > object oriented, MVC
- Main functionality in minimum 1-2 clicks.

Summary of the base feature:
- Software runs on phone.
- Take photos of skin issues.
* Record a brief title and description for the first photo.
* Must have a time-stamp.
- Remember to take photos (notification), at a time set by a user.
- Keep notes on medical issues.
- View photos/notes personally, or show to a physician, they must be sorted chronologically.
- Photos/Notes must be mapped to a location
* Location must be indicated by clicking on a paper-doll-like.
- Record GPS location (optionally).
- Cloud integration?
- Terms of service.

Here is a list of design questions we came across.

In conclusion: We will be answering most of these while looking at use cases.

Extra stuff from meeting:
- Swipe left or right to navigate.
- Start with camera or body part. These are interchangeable based on our current design decisions.
- Each ailment could be a collection of images with its own properties.


********************************************************
October 17, 2018   Meeting #2

Admin Decisions:
TravisCI - Continuous integration.
Github - Push to one repository.
Weekly scrum meetings during the Wednesday labs.
**Code will follow the coding standard as outlined in the labs.**
**Code will be reviewed by at least one other person before being merged into the main branch.**

New driving design decisions:
Compress images before uploading into the server.
Minimal load time, (Cache everything).

Design questions:
Task basics > Is a "Task" a "Problem".

Problem is definitely an ailment.
Records map to problems.
Task basics > is related to a problem.

User Profile > What does it mean by a username is "visible.
When a username is shown, ex) you search for a patient or you have a dashboard of people where you see a username, then you should also be able to see the person's contact information.

How do you define consistency? Taking the same photos, same time intervals.
It's up to us on our granularity.

What is a sysadmin? What sysadmin do?
The photos only need to be 64kb, need to compress the photos, when storing on the cloud. Scale the image if possible.

Comments:
The problem hints at some sort of "server" component, but does not explain what the server does. Does it store all data?
Yes, it stores some data on the cloud.

TA meeting:
Riskier -> Core functionality is done first, any experimentation with the core functionality.
The 


********************************************************
October 19, 2018 Meeting #3

Tao dropped out of the course, need to contact instructor.

We need a license for our GitHub, add the LGPL-> Lesser general public license v3.
We need to add TravisCI to GitHub.
We need to define system requirements & use cases for all WOW factors that we agreed to.

We defined body-location granularity by body sections.
When we search "near" we simply search for a body section and it will display problems near a section.

If we come across any design decisions, come up with a solution and discuss with us if its reasonable. I will update the documentation.

Writing use-cases:
- Put user story number in the title, not the artifacts.


********************************************************
October 24, 2018 Meeting #4

- We worked on the UML diagrams.
- Problems we came across:
   - If we get a list of all records, should we keep a tag per record so we can reference which problem it came from.
   - Should the problem model and record model both implement observable?
- Assumption: Activity == View, for simplicity. We ignore that the activity has some elements of controllers.

Making meetings better:
- Too slow, we need to focus on goals.  Time limit for discussion?

********************************************************
October 26, 2018 Meeting #5
- Consensus on controllers: 
  - A controller can have many models (declares it).
  - Controller has the model. All requests for data or editing data goes through the controller.
  - The only difficulties we might run into is granularity of controller.

- We define roles at the start, ie. we determine whether they are care provider or patient at the signup page.
- The patient adds their care providers using their user name in the settings.

********************************************************
October 31, 2018 Meeting #6
- Either say we're doing continuous integration or set aside time for the end. Be clear about what when we're testing.
- Usually: Automate the functional testing w/unit cases.
- Usually: Integration testing is done manually.
- Not all tests need to be "unit" tests in code. You can also have verifiable tests.

- Also for release planning, be more specific about dates.
- Good idea for people signing up for a bunch of issues.

- M-V-P is OK for an implementation. We can always change it later, but we should make sure we document it.

********************************************************
November 21, 2018 Meeting #7
3 Meeting topics: Refactoring potential, Remaining todos for last milestone, Next milestone + changes to application.
Refactoring potential:
* Move the problemModel out of the problemController, rename problemModel to problems, recordModel to records and create a proper "ProblemModel" which contains a list of problems and where each problem has a record.
    * Problem & record controller are strongly coupled.
* We need to appropriately implement observers and observable into the models and the activities that need to display data. Eg) ProblemListFragment, RecordListFragment
* We need a better fragment API or change it back to the activities and see if we can implement it any other way. Move away from the android fragments. Create the navbar properly. Get a state diagram and come up with a solution our fragments, it would be nice to understand but not necessary.
* Fix about page and gallery page. -> We should move away from the XML magic.
* When passing intents or bundles, the tag should include the package name and there should be a static constant. Follow the android standard.
* Organize file structure.
* Fix our naming conventions.
* Stop sending photos through intents, use the URI.
* Move navbar to the top, we should be able to press the back button if we ever "drill" down.

Team problems:
* Observer classes need to be properly implemented.
* Take the model, out of the controller.
* Integration sooner and more tester.
* We need to consider integrating earlier than we've done currently.

Still need to finished:
* Edit button to the records and problems.

Changes to our design:
* Not always a record to a body location.
* Rename comment on record to care provider feedback, or make it more clear.

November 28, 2018
List of stuff we need to have done:
* Try to lazy load the records / problems.
* Have templates for the overlay.
* Refactor the data model a bit more
* Check to see if the gallery works.