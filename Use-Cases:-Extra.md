08.01.01:  
Use Case Name: ViewPowerRankings  
Primary Actors: User  
Goal: To display a ranking of all users of the application sorted based on their "power points" score.  
Trigger: The user selects the view power rankings option.  
Precondition: None  
Post-condition: The user is shown a list of all the profiles in the application sorted based on their "power points" score.  

Flow:  
1. User selects the view power rankings option  
2. The system calculates the ordering of the users  
3. The user is shown the list of profiles sorted accordingly  

***

08.02.01: 
Use Case Name: ViewOverallRankings
Primary Actors: User
Goal: To display a ranking of all users of the application sorted based on their "overall points" score.  
Trigger: The user selects the view overall rankings option.  
Precondition: None  
Post-condition: The user is shown a list of all the profiles in the application sorted based on their "overall points" score.  

Flow:  
1. User selects the view overall rankings option  
2. The system calculates the ordering of the users  
3. The user is shown the list of profiles sorted accordingly  

***

08.03.01:  
Use Case Name: CreateHabitType  
Primary Actors: User  
Goal: To create a new habit type that habits can fall under.  
Trigger: The user selects the create new habit type option.  
Precondition: The user knows the name of the habit type they want to create.  
Post-condition: The user will have a new habit type in their list.  
Includes: CreateHabit  

Flow:  
1. User selects the create new habit type option.  
2. User is prompted to enter their new habit type name.  
3. User selects the finish option
4. System adds the name to the list of habit type names

Exceptions:  
3. If the user chooses a name that already exists in their list of habit type names  
3.1 The system displays an error  
3.2 The system returns to step 2  

***
