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
Use Case Name: ViewHistoryMap  
Primary Actors: User  
Goal: The user can view the locations of all habits in their filtered habit history on a map  
Trigger: User selects the view map option when viewing their habit history  
Precondition: The user is connected to the internet  
Post-condition: The system shows the user a map where locations of the habits in their habit history are marked  

Flow:  
1. The system determines the locations of all habit events in the user's filtered habit history  
2. The system marks the valid locations on a map  
3. The system displays the map on the user's screen  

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

