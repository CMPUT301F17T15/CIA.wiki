December 4, 2017 -- Shipin Guan  
Finishing up  
Demo Video added to wiki home page  

December 3, 2017 -- Adil Malik  
Finished UML diagram  
Bug fixing  

December 2, 2017 -- Adil Malik  
Added statistic activities to UML diagram  
Added way to determine missed habits without user signing in  

December 1, 2017 -- Shipin Guan  
Showcasing major functionality for the home page for first time user.  
Comments.  

December 1, 2017 -- Jessica Prieto
more UI changes

November 30, 2017 -- Jessica Prieto
Started UI changes

November 30, 2017 -- Shipin Guan  
Line Chart dataset fixed  

November 30, 2017 -- Adil Malik  
ElasticSearch now works for queries with multiple source parameters  
Corrected unit tests for following methods in the Profile class  
Filter login name text  
View nearby events on map  

November 30, 2017 -- Shipin Guan  
Bug fixing  
Single habit statistic page  
Intro video  
  
November 29, 2017 -- Adil Malik  
Refactoring to eliminate Data Clumping  

November 27, 2017 -- Jessica Prieto
Implemented new follow system: new follow model

November 27, 2017 -- Adil Malik  
Cleaner UI  
Image unit tests correcte

November 26, 2017 -- Jessica Prieto
Implemented follow requests and accepting requests
Also filled in the activity for follow requests

November 26, 2017 -- Adil Malik  
Most UI tests are now much faster  
Reset the ElasticSearch index to account for changes to Profile class  

November 25, 2017 -- Guanfang Dong  
FollowHistoryActivity.class works now  

November 25, 2017 -- Adil Malik  
Added a method to get all habits of a profile's followed users  
Return creator of a habit event's name in getFollowedHabitHistory()  
Added unit test for profile.getFollowedHabits()  

November 24, 2017 -- Adil Malik  
Changed following system to work with the IDs of the users a profile is following  
Updated unit tests to account for changed following system  
Added confirmation dialog when a habit or event is being deleted  
Sped up UI tests  

November 23, 2017 -- Adil Malik  
Changed "Return" button in most menus to be handled by the android back button  
Updated intent tests to reflect UI changes  
Added a superclass for activities that request the user's location  
Completed habits in the today's tasks list can not be unchecked  
Documentation for activity classes  

November 19, 2017 -- Adil Malik  
Offline Events save  

November 16, 2017 -- Adil Malik  
Correction to last completion date method  
Missed events now save on login  

November 13, 2017 -- Adil Malik  
View/Delete/Edit Habit Event  
Corrections to Add Habit  
Fixed incorrect intent tests  
Added intent tests for US1,2,3,4  
Profiles can now have images  
Search users activity  

November 12, 2017 -- Shipin Guan  
Create habit activity now display habit types correctly  
User is able to create a new type if needed  
Minor issue fixed  

November 12, 2017 -- Adil Malik  
Selecting an image is now working  
Cleaner OfflineEvent implementation  
Much cleaner UML diagram  
Date utility functions fixed  
Profiles now update missed events  

November 11, 2017 -- Adil Malik  
Profile activity  
Automatically checking off habits in "today's tasks" list  
Intent tests completed for login page + navigation  

November 10, 2017 -- Shipin Guan  
A new data structure used(hashmap) for organized expandable list view.  
Load/save habit now work fine.  
Habit class now implement serializable for intent object.  
Fix conflicts.  

November 8, 2017 --Shipin Guan  
link menu to activity,  
 link new button to create habit activity,  
 add skeleton habit view activity,  
 add skeleton statistic activity.  
  
November 7, 2017 --Shipin Guan  
Adding basic UI for Home Page  
Adding Expandable listview for Habit type  
Adding Checkable listview for Habits  
Menu ready for every activity  
Home_page header-less  
  
November 6, 2017 - Adil Malik  
ElasticSearch search by parameters completed  
  
November 5, 2017 - Adil Malik  
Addressed feedback by making notes on UML diagram  
Serialization + ElasticSearch saving/retrieval improvements  
Fixed home page loading the wrong layout  

November 4, 2017 - Jessica Prieto
* Created the CreateHabitActivity and CreateHabitController
* built the first draft of the UI (layout/activity_create_habit.xml) with the basic functionalities tied to the CreateHabitActivity Class
- adding a new habit by letting user input title and reason as well as choose the date via a dialog and choosing the frequency dates
* successfully tested adding a habit to ElasticSearch

November 4, 2017 - Adil Malik  
Addressed feedback by adding User Story IDs + descriptions in use case descriptions  

November 2, 2017 - Adil Malik  
Removed pointless unit tests  
More detailed unit tests  
Added elastic search utility functions  

October 23, 2017 - Dinesh Khatwani
1. adding unit test for Geolocation test unit  
2. adding new Geolocation class under model

October 22, 2017 - Tinghui Wang  
adding unit test for Profile and request  
adding a new class request to control user's request.  

October 22, 2017 - Jessica Prieto
- Changed the format for the image in HabitEvent (from the android object Image to a base64encoded string format)
- Finished the test for the HabitEvent model  
  

October 21, 2017 - Shipin Guan  
Finished adding unit testing for class Habit  
Adding One dummy test constructor for class Habit  
Adding Two dummy test constructors for class HabitEvent  
Fixing unknow error from ExampleInstrumentedTest(Auto-generated by Gradle)  
Fixing extra delete button in Mockup  

October 21, 2017 - Guanfang Dong  
Adding test class for habit history

October 19, 2017 - Adil Malik  
Improved UML diagram to increase detail and begin on View + Controller classes  