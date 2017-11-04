04.01.01:

Use Case Name: ViewHabitHistory  
User Story: As a participant, I want to view as a list my habit history, sorted in reverse chronological order (most recent coming first). (US 04.01.01)  
Primary Actors: User  
Goal: Display the user's habit history, sorted in reverse chronological order (the most recent one will be first)  
Trigger: User selects the view habit history option  
Precondition: The user has habits they have successfully completed or missed in the past, and they are connected to the internet  
Post-condition: The user is shown a list of all completed habit events, and missed habits sorted in reverse chronological order  

Flow:  
1. The system goes through and adds all of the user's successfully completed habit events to a collecton
1. The system goes through and adds all of the user's missed habit events to the same collection
1. The system sorts the collection in descending order using the event's date
1. The system displays the sorted habit history list on the screen

***
04.02.01: 

Use Case Name: HabitFilterByType  
User Story: As a participant, I want to filter my habit history list to show only a particular type of habit. (US 04.02.01)  
Primary Actors: User  
Goal: Only habit events falling under a user-specified habit will be displayed in the user's own habit history  
Trigger: User selects the filter by habit option in their habit history  
Precondition: The user has created at least one habit  
Post-condition: The only habits visible in the user's habit history will be the ones falling under the filter habit the user chose  
Includes: ViewHabitHistory  

Flow:  
1. The system displays all of the habits the user has created
1. The user selects one of the habits to filter by
1. The user selects the finish option
1. The system filters out all habit events that are not related to the specified habit
1. The system displays the filtered history on the screen

***

04.03.01:

Use Case Name: HabitFilterByComment  
User Story: As a participant, I want to filter my habit history list to show only habit events whose comment text contains a given word. (US 04.03.01)  
Primary Actors: User  
Goal: Only habit events that have a comment that contains some user-specified text will be shown  
Trigger: User selects the filter by phrase input box in their habit history  
Precondition: The user has created at least one habit  
Post-condition: The only habits visible in the user's habit history will be the ones with a comment containing the user-specified text  
Includes: ViewHabitHistory  

Flow:
1. User is prompted to enter a phrase to filter their history by
1. The user selects the filter by phrase option
1. The system goes through all of the events in the habit history, and removes the ones that do not have a comment containing the entered phrase
1. The system displays the filtered history on the screen

Exceptions:  
2. If the user has not entered a phrase  
2.1 The system displays an error message  
2.2 The system returns to step 1  
