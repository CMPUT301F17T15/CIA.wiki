***
05.01.01: 

Use Case Name: HabitFollowAsk

Primary Actors: User

Goal: User can ask other participant to allow following their statues

Trigger: User presses send button

Precondition: User goes into the main profile page from other users

Post-condition: User can send the request of following. That user could see it and choose to allow or not.


Flow: 

1. User could enter other user’s main page through community.

2. There is a following button, user should press the button after user decides to follow that person.

3. There is a small dialog box that can input ‘why you want to follow this person’.

4. After entering the reason, user can press the following button. If succeed, screen will show notice ‘succeed’.

5. Other person should receive a dialog with user’s message two buttons ‘yes’ and ‘no’.

6. If that person presses ‘yes’, user can receive their statues now. 

Exceptions:

1. Internet check, if there is no internet, user should receive a warning ‘please check your internet.’ after pressing the send button.


***
05.02.01:

Use Case Name: HabitsAllowToSee

Primary Actors: User

Goal: User can grant another participant permission to follow the statuses of all habits

Trigger: User presses the Save button

Precondition: User enters the friends control interface.

Post-condition: User can now just show what types of habits that user wants to show to friends, which are sorted by date.


Flow: 

1. User enters the friends control interface, there has a ListView that shows all current type of habits and a check button.

2. Initially, all current types should be checked, then user can uncheck the types, which means user does not want to show this type to followers.

3. User can input the date period for ‘start’ to ‘end’. Now, followers can only see the habits of user from that period.

4. User should presses the save button.

UI can back to follower interface.

Exceptions:

1. We should check the Internet. If there is no internet, there should be a notice ‘Please check the internet’
The starting date cannot exceed to the current date. 

***
05.03.01:

Use Case Name: ViewOthersStatuses

Primary Actors: User

Goal: User can view habit statuses from the participants that user follows as a list 

Trigger: User goes into profile page

Precondition: User has at least one person to follow

Post-condition: The list of habits will show on user’s profile page, with the order of participant identifier then habit title.


Flow: 

1. User goes into profile page.

2. System will go through the the person that user followed to collect the data about recent habits.

3. Then, we have a list of all habits ID. We need to sort it by the order of participant identifier.

4. We have some sublists for each participant identifier. Then, we sort each sublist by habit title.

5. We input the list data into ListView and call adapter. The habits will show on screen.

Exception:

1. We need to check if nobody is followed by user. If so, we can skip this step.

2. Internet checking. We need to make sure user connects Internet. If not, ListView will show ‘you are offline’.

