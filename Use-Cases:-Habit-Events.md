02.01.01:  
Use Case Name: CreateHabitEvent  
Primary Actors: User  
Goal: Allow the user to add a habit event to their habit history  
Trigger: The user selects the create habit event option  
Precondition: User has completed the habit that the event is based off of on time
Post-condition: The user has a new habit event in their habit history  
Extends: AddHabitEventPhoto  

Flow:  
1. The user selects the creation event option  
2. The user enters the details of the habit event  
3. The system adds the habit event to the user's habit history

***
02.02.01:  
Use Case Name: SetHabitEventComment  
Primary Actors: User  
Goal: Allow the user to add some optional comment of at most 20 characters to a habit event  
Trigger: User selects the input box acting as a view for the comment  
Precondition: The user knows what they want the event's comment to be  
Post-condition: On success, the habit event will have it's comment set to what the user entered  
  
Flow:  
1. User opens habit event  
2. User is prompted for input to use as the comment, and the controller prevents them from entering more than 20 characters
4. The user selects the finish option
4. The system sets the user's input as the habit event's comment

***
02.03.01:  
Use Case Name: AddHabitEventPhoto  
Primary Actors: User  
Goal: Allow the user to add an optional photo to a habit event  
Trigger: The user selects the pick photo option  
Precondition: The user has a photo which that they want to use  
Post-condition: The user's chosen photo will be assigned to the habit event
Includes: StorePhoto  

Flow:  
1. User edits or is adding a habit event
2. User selects the pick photo option
3. User chooses the photo that they want to upload  
4. The system assigns the selected photo to the habit event  

***
02.04.01:  
Use Case Name: ViewHabitEvent  
Primary Actors: User  
Goal: User can view the details of a selected habit event  
Trigger: User selects the habit event they want to view  
Precondition: None
Post-condition: The user is shown the details of the selected habit event
Related: TODO habit history

Flow:  
1. The system displays the details of the habit event the user selects

***
02.05.01:  
Use Case Name: EditHabitEvent  
Primary Actors: User  
Goal: User can edit the selected habit event in their habit history
Trigger: User clicks edit button of habit event  
Precondition: there exist habit event and User knows what things he/she want to change  
Post-condition: User can view changing details of that habit event  
  
Flow:  
1. User opens a habit event from habit history  
2. User clicks edit button  
3. User adds or changes new informations or details to habit event  
4. User clicks save button  
5. System show the new details in habit event  
  
***
02.06.01:  
Use Case Name: DeleteHabitEvent  
Primary Actors: User  
Goal: User can deletes any habit event in habit history  
Trigger: User clicks delete button  
Precondition: User opens habit event from habit history  
Post-condition: That habit event does not exist  

Flow:  
1. User opens a habit event from habit history  
2. User clicks delete button  
3. System removes that habit event from habit history  

***
02.07.01  
Use Case Name: StorePhoto  
Primary Actors: Administrator  
Goal: Administrator store photographic image under 65536 bytes  
Trigger: User uploads photo  
Precondition: administrator receive that photo  
Post-condition: Administrator restore that photo under 65536 bytes  
Related: AddHabitEventPhoto  

Flow:  
1. Administrator receive that photo  
2. Administrator check the size of the photo  
3. Administrator change and restore that photo under 65536 bytes  
