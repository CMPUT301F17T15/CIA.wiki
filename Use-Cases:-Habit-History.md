04.01.01:

Use Case Name: ViewHabitHistory  
Primary Actors: User  
Goal: Display the user's habit history, sorted in reverse chronological order (the most recent one will be first)  
Trigger: User selects the view habit history option  
Precondition: The user has habits they have successfully completed or missed in the past  
Post-condition: The user is shown a list of all completed habit events, and missed habits sorted in reverse chronological order  

Flow:    
1. The user selects the view habit history option
2. The system goes through and adds all of the user's successfully completed habit events to a collecton
3. The system goes through and adds all of the user's missed habit events to the same collection
4. The system sorts the collection in descending order using the event's date
4. The system displays the sorted habit history list on the screen

Exception:
4. If the user has no missed or completed habits
4.1 The system displays a notification informing the user that they have nothing to show in their history

***
04.02.01: 

Use Case Name: HabitFilterByType

Primary Actors: User

Goal: One the UI of habit history, screen will show only a particular type of habits history after user chooses one type

Trigger: User chooses one particular type.

Precondition: We have all previous habits history in our database and show on screen by order of time.

Post-condition: Screen will only shows the particular type of habits history and sort it by time.

Flow:

1. User should presses the choose button, which the button contains a list of types of habits that user currently has.

2. Then, user can choose one of them.

3. After that, our list of ListView should do search that certain type, which means ListView array will delete the types that do not match.

4. Due to array is already sorted, we do not need do a sort anymore. Since that, we can call adapter to show the new habits history on screen.


***

04.03.01:

Use Case Name: HabitFilterByComment

Primary Actors: User

Goal: Habit history UI will show the habits that only contain a given word.

Trigger: User input the word that they want to find.

Precondition: We have the previous habits history on our database.

Post-condition: The screen will only show the habits that has comment text with a given word


Flow:

1. User should input one word on the search area.

2. After user enters one word, ListView array will go into every habit that array has to see their detail of comment. If doesn’t match what we want to find, ListView should delete it.

3. Call adapter and show on screen.

Exceptions:

1.  We need to check the number of words that user inputs. If there is more than one word, we should block every single input from user.

2. If we cannot find the match results, the screen will show notice ‘cannot find matching habits’. Then, under the search area, all input from the user should be deleted. The screen should show all habits history sorted by date.

