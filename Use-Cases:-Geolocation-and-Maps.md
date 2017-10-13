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
1.1 The system displays an error message  
***
