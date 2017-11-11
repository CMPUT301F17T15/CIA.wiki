08.01.01:  
Use Case Name: ViewPowerRankings  
Use Case: US 08.01.01  
Primary Actors: User  
Goal: To display a ranking of all users of the application sorted based on their "power points" score.  
Trigger: The user selects the view power rankings option.  
Precondition: The user is connected to the internet  
Post-condition: The user is shown a list of all the profiles in the application sorted based on their "power points" score.  

Flow:  
1. The system calculates the ordering of the users  
1. The user is shown the list of profiles sorted accordingly  

***

08.02.01:  
Use Case Name: ViewOverallRankings  
Use Case: US 08.02.01  
Primary Actors: User  
Goal: To display a ranking of all users of the application sorted based on their "habit points" score.  
Trigger: The user selects the view overall rankings option.  
Precondition: The user is connected to the internet  
Post-condition: The user is shown a list of all the profiles in the application sorted based on their "habit points" score.  

Flow:   
1. The system calculates the ordering of the users  
1. The user is shown the list of profiles sorted accordingly  

***

08.03.01:  
Use Case Name: CreateHabitType  
Use Case: US 08.03.01  
Primary Actors: User  
Goal: To create a new habit type that habits can fall under.  
Trigger: The user selects the create new habit type option.  
Precondition: The user knows the name of the habit type they want to create.  
Post-condition: The user will have a new habit type in their list.  
Includes: CreateHabit  

Flow:   
1. User is prompted to enter their new habit type name.  
1. User selects the finish option
1. System adds the name to the user's list of habit type names

Exceptions:  
2.1 If the user chooses a name that already exists in their list of habit type names  
2.1.1 The system displays an error message  
2.1.2 The system returns to step 1  
2.2 If the user is not connected to the internet  
2.2.1 The system displays a connection error message  

***
