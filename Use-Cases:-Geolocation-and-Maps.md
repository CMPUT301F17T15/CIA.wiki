06.01.01:  
Use Case Name: AttachLocation  
Primary Actors: User  
Goal: User can attach their location to a habit event  
Trigger: User selects the attach location option when editing or creating a habit event  
Precondition: User has GPS activated and is in a location where they receive a GPS signal  
Post-condition: User has map of their location in their habit page  
Related: CreateHabitEvent, EditHabitEvent  

Flow:  
1. The system requests the user to let it use their device's GPS tracker
2. The system uses their GPS to find out their current location
3. The system sets their current location to the habit event's location

Exception  
1. If the user does not accept the request  
2. The system displays an error message  
***

06.02.01:  
Use Case Name: HistoryLocationView  
Primary Actors: User  
Goal: User can view their location of previous habit in habit history  
Trigger: User click on their Habit History and one of their habits, if location is attached they can see a map of the habit’s location  
Precondition: User created their habit, and attached their location to the habit  
Post-condition: User can view map of their habit’s location   

Flow:  
1. User selects habit history  
2. User clicks on one of their previous habit with attached location that they want to view  
3. User can view a map of their habit’s location in the center of the habit’s page  

***
06.03.01:  
Use Case Name: FollowerLocationView  
Primary Actors: User  
Goal: User can view their location of their follower’s recent habit  
Trigger: User click on their follower page and view, if location is attached they can see a map of their follower’s recent habit location
Precondition: Follower created a recent habit with their location attached  
Post-condition: User can view map of their follower's habit  

Flow:  
1. User selects their follower’s page  
2. User views one of the most recent habit post of their follower  
3. User can view a map of their follower’s recent habit location by clicking on their habit location button right below the follower’s habit  

Exception  
1. Internet Checking: the app needs to check if it’s online to even connect to the follower’s page.  

***
06.04.01:  
Use Case Name: HighlightLocation  
Primary Actors: User  
Goal: User can highlight their location or followers location within 5 km  
Trigger: User click on their habit or followers habit , that are 5 km away and they can highlight the habit  
Precondition: User or followers have created a habit and are 5 km apart  
Post-condition: User highlights a habit  

Flow:  
1. User selects their own habit or view a follower’s habit that are 5 km apart  
2. User clicks the highlight button at the bottom of their habit  
3. The habit is highlighted and readily viewed  

