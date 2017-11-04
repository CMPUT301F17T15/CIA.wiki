03.01.01:  
User Story: As a participant, I want to be uniquely identifiable. (US 03.01.01)  
Use Case Name: CreateProfile  
Primary Actors: User  
Goal: To allow the user to have a uniquely identifiable profile  
Trigger: User selects the create profile option  
Precondition: The user knows what name they want to choose  
Post-condition: On success, the user will be given a new profile that is uniquely identifiable by the name they chose.  

Flow:  
1. User is prompted for a unique name that identifies their profile  
1. User selects the finish option  
1. The system creates a new profile for the user  
1. The user is signed into the application on their new profile  

Exceptions:  
2.  If the user chose a name that is already being used by another profile  
2.1 The system will display an error  
2.2 The system returns to step 1