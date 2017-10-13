01.01.01:  
Use Case Name: CreateHabit  
Primary Actors: User  
Goal: Create a new habit for the user to follow  
Trigger: Choose the create habit option  
Precondition: The user knows what habit to create, and the details concerning the habit.  
Post-condition: On success, the user will have a new habit in their list of habits. The user's entered details will be applied to the habit.  
Extends: CreateHabitType  
Includes: MaximumTitleLength, MaximumReasonLength, SetHabitDays  

Flow:  
1. User selects create habit option  
2. User is shown a screen where they can enter the habit details  
2. User enters in the details of the habit  
3. User selects the finish option  
4. The system adds the new habit to the user’s list of habits  

Exceptions:  
4. If the user has not selected any days that the habit will occur on  
4.1 System displays an error  
4.2 System returns to step 2  

***
01.02.01:  
Use Case Name: SetHabitDays  
Primary Actors: User  
Goal: To set what days of the week the habit should occur on  
Trigger: The user wants to set the details of a new or existing habit  
Precondition: The user knows what days of the week the habit should occur on  
Post-condition: On success, the habit will occur on the days the user selected.  
Related: CreateHabit, EditHabitDetails  

Flow:  
1. The user prompts the editing of a new or existing habit.  
2. The user is able to pick what days of the week the habit should occur on.  
3. The user selects the finish option.  
4. System sets the days of the week the habit should occur on to what the user picked.  

Exceptions:  
3. If the user has not selected any days  
3.1 System displays an error  
3.2 System returns to step 2  
***
01.03.01:  
Use Case Name: ViewHabitDetails  
Primary Actors: User  
Goal: View details about a habit.  
Trigger: Select a habit from the list containing them.  
Precondition: The user knows what habit they want to view details about.  
Post-condition: The user will be shown details about the habit.  

Flow:  
1. The user selects a habit from the list.  
2. The system displays details about that habit.  
***
01.04.01:  
Use Case Name: EditHabitDetails  
Primary Actors: User  
Goal: Allow the user to change any of the details surrounding a habit.  
Trigger: The user chooses the edit details option for any of their created habits  
Precondition: The user knows what habit they want to modify, and they know the changes they want to make.  
Post-condition: On success, all changes made to the habit will be updated in the system.  
Extends: SetHabitDays, MaximumTitleLength, MaximumReasonLength  
Includes: ViewHabitDetails  

Flow:  
1. User views the details of any habit  
1. User selects the edit details option  
1. User modifies any desired details surrounding the habit  
1. User selects the finish option to put the changes into effect.  
1. The system updates the details about the habit to reflect the changes made.  

Exceptions:  
3.  If the user has made it so that there are no days of the week the habit occurs on  
3.1 The system displays an error  
3.2 The system returns to step 2  
***
01.05.01:  
Use Case Name: DeleteHabit  
Primary Actors: User  
Goal: To remove a habit from the user’s list of habits  
Trigger: The user selects the delete habit option  
Precondition: The user knows what habit they want to delete  
Post-condition: The habit will be removed from the user’s habit list  
Includes: ViewHabitDetails  

Flow:  
1. User views the details about a habit  
1. User selects the delete option  
1. The system removes the habit from the user’s list of habits  
***
01.06.01:  
Use Case Name: MaximumTitleLength  
Primary Actors: User  
Goal: To limit the length of the title of any habit  
Trigger: The user is setting the title of a habit  
Precondition: The user knows what title they want to select  
Post-condition: The length of the title is no more than 20 characters.
Related: MaximumReasonLength  

Flow:  
1. The user inputs their title
1. The controller prevents entry of anything longer than 20 characters
***
01.06.02:  
Use Case Name: MaximumReasonLength  
Primary Actors: User  
Goal: To limit the length of the reason of any habit  
Trigger: The user is setting the reason of a habit  
Precondition: The user knows what reason they want to select  
Post-condition: The length of the reason is no more than 30 characters.  
Related:  MaximumTitleLength

Flow:  
1. The user inputs their reason
1. The controller prevents entry of anything longer than 30 characters
***
01.07.01:  
Use Case Name: ViewTodaysHabits  
Primary Actors: User  
Goal: To show the user all the habits they need to do today  
Trigger: The user selects the View Daily Habits option  
Precondition: The user has habits that must be done today  
Post-condition: The user is given a list of habits they must complete today  

Flow:  
1. User selects View Daily Habits option  
1. System determines what habits the user must do today  
1. User is shown the list of habits they must do today  

Exceptions:  
2. If the user does not have any habits they must do today  
2.1 The user is shown a message stating that they do not have any habits to do today  
***
01.08.01:  
Use Case Name: ViewHabitStatus  
Primary Actors: User  
Goal: To show the user details about how closely they are following a habit  
Trigger: The user selects the view statistics option when viewing details about a habit  
Precondition: The user knows what habit they want to view details about  
Post-condition: The user is shown a visual and statistical status indicator that illustrates how closely they are following the habit.  
Includes: ViewHabitDetails  

Flow:  
1. User views the details about a habit  
1. User selects the view statistics option  
1. System calculates how closely the habit is being followed  
1. Statistical and visual indicator is displayed, showing how closely the habit is being followed  
***

