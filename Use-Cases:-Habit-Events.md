02.01.01:  
Use Case Name: CreateHabitEvent  
Primary Actors: User  
Goal: Allowed user add a habit event to habit history  
Trigger: Add the create habit event option  
Precondition: User has done the habit as the planned  
Post-condition: User has a new habit event in user’s habit history  

Flow:  
1. User click add button of habit event  
2. User enters the details of the habit event  
3. System show the habit event in habit history  
  
***
02.02.01:  
Use Case Name: AddHabitEventComment  
Primary Actors: User  
Goal: Allowed user add some optional comment to habit event  
Trigger: User click comment box in habit event  
Precondition: User knows what kind of comment he/she want to add  
Post-condition: User has a habit event with his/her comment  
  
Flow:  
1. User opens habit event  
2. Use clicks comment  
3. Use enters the information or detail into comment box  
4.System show the comment User add.  
  
Exceptions:  
1. If User enter the comment which over 20 characters  
2. System show error with comment  
3. System ask user enter the comment in 20 characters  

***
02.03.01:  
Use Case Name: AddHabitEventPhoto  
Primary Actors: User  
Goal: Allowed use add an optional photo to habit event  
Trigger: User clicks upload photo button  
Precondition: User has a photo which he/she want to upload  
Post-condition: User has a habit event with an photo  
  
Flow:  
1. User opens habit event  
2. User clicks upload photo button  
3. User chooses the photo he/she want to upload  
4. System shows the photo in habit event  
  
Exception:  
1. checking the uploading file is not a image file or not.  
2. If it is not a image file, system show the error  
3. System hit user to upload a image file.  

***
02.04.01:  
Use Case Name: ViewHabitEvent  
Primary Actors: User  
Goal: User can view the habit event  
Trigger: User chooses the habit event he/she wants to view  
Precondition: there exist habit event in the habit history  
Post-condition: User can view the detail of habit event  
  
Flow:  
1. User opens habit history  
2. User chooses the habit event he/she want to view  
3. System show the details of the habit event User selects  
  
***
02.05.01:  
Use Case Name: EditHabitEvent  
Primary Actors: User  
Goal: User can edit the any habit event in habit history  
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
  
Flow:  
1. Administrator receive that photo  
2. Administrator check the size of the photo  
3. Administrator change and restore that photo under 65536 bytes  
