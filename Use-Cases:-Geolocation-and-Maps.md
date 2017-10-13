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
2. For any event that has a valid location, the system marks the location on a map  
3. The system displays the map on the user's screen  

***
06.03.01:  
Use Case Name: FollowedLocationView  
Primary Actors: Follower  
Goal: The follower can view the locations of all recent events from users they are following  
Trigger: The follower selects the map option when viewing the recent events from followed users list  
Precondition: The follower is connected to the internet  
Post-condition: The follower is shown a map with the locations of all recent events from followed users being marked on it  

Flow:  
1. The system determines the locations of all recent habit events in the followed user events list  
2. For any event that has a valid location, the system marks the location on a map  
3. The system displays the map on the follower's screen  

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

