07.01.01:  
Use Case Name: HabitEventActivity  
Primary Actors: User  
Goal: To allow the user to perform an event-related activity that does not become visible by others until the user is online.  
Trigger: The user adds, edits, or deletes a habit event.  
Precondition: The user knows what kind of habit to perform an activity for.  
Post-condition: On success, details about the event are visible immediately. Otherwise, they will not become visible until the user regains connectivity.  
Related: CreateHabitEvent, EditHabitEvent, DeleteHabitEvent  

Flow:
1. The user adds, edits, or deletes a habit event  
1. The system verifies that the user is connected to the internet  
1. Details about the event are updated in the system and available for everyone to see  

Exceptions:  
2. If the user is not connected to the internet  
2.1 The system adds the event to a queue of pending events that will all be added when the user goes back online  