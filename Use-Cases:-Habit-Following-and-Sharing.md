***
05.01.01: 

Use Case Name: RequestFollow  
Primary Actors: User (Follower), Followee (user being followed)  
Goal: The user requests to follow another user  
Trigger: User selects the follow option in another user's profile  
Precondition: The user knows who they want to follow, and the two users are not the same  
Post-condition: The followee is sent a message notifying them that the follower has requested to follow them  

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

Use Case Name: ViewFollowedStatus  
Primary Actors: User  
Goal: User can view habit statuses from the participants that user follows as a list  
Trigger: User selects the view habits from followed users option  
Precondition: The user follows at least one other user 
Post-condition: The user will be shown a list of habits that the people they are following have created, ordered by participant identifier then habit title.  

Flow: 
1. User selects view habits from followed users option
2. The system will go through all of the users that the user followed and keep track of their created habits
3. The system will sort the habits by the name of the user who created them, and then by the habit title
4. The system displays the sorted collection

Exceptions:  
4. If there are no habits from any of the followed users  
4.1 A notification is displayed informing the user no habits were found  
