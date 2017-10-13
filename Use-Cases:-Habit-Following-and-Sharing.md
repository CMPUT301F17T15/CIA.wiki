***
05.01.01: 

Use Case Name: RequestFollow  
Primary Actors: User (Follower), Followee (user being followed)  
Goal: The user requests to follow another user  
Trigger: User selects the follow option in another user's profile  
Precondition: The user knows who they want to follow, and the two users are not the same  
Post-condition: User can send the request of following. That user could see it and choose to allow or not.  

Flow: 
1. User is shown the profile of a different user
1. User selects the follow option
2. The system checks to make sure the user is not already following the followee
3. The system sends a follow request to the followee

Exceptions:  
3. If the user is not connected to the internet  
3.1 The system displays an error message  
3.2 The system returns to step 1  

***
05.02.01:

Use Case Name: RespondToFollowRequest  
Primary Actors: User (Followee), Follower  
Goal: User grants another user permission to follow the statuses of all of their habits  
Trigger: The user selects a follow request to respond to
Precondition: The follower sends the followee a follow request  
Post-condition: The follower can now see the statuses of all of the followee's habits, and for each of the folowee's habits, they are able to see the most recent event. 
Related: RequestFollow

Flow:  
1. The followee selects a follow request to respond to
2. The followee selects an option to accept or decline the request
3. The system removes the request from the followee's list of requests
4. If the request is accepted, the system adds the followee to the follower's list of followed users

Exceptions:  
2. If the user is not connected to the internet  
2.1 The system displays an error message  
2.2 The system returns to step 1  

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

