***
05.01.01: 

Use Case Name: RequestFollow  
User Story: As a participant, I want to ask another participant to follow the statuses of all their habits, and follow for each of their habits, its most recent event. (US 05.01.01)  
Primary Actors: User (Follower), Followee (user being followed)  
Goal: The user requests to follow another user  
Trigger: User selects the follow option in another user's profile  
Precondition: The follower must be connected to the internet, and the follower and followee are not the same user.   
Post-condition: The followee is sent a message notifying them that the follower has requested to follow them  

Flow: 
1. The system checks to make sure the user is not already following the followee
1. The system sends a follow request to the follower

***
05.02.01:

Use Case Name: RespondToFollowRequest  
User Story: As a participant, I want to grant another participant permission to follow the statuses of all my habits, and follow for each of my habits, its most recent event. (US 05.02.01)  
Primary Actors: User (Followee), Follower  
Goal: User grants another user permission to follow the statuses of all of their habits  
Trigger: The user selects a follow request to respond to  
Precondition: The followee is connected to the internet  
Post-condition: The follower can now see the statuses of all of the followee's habits, and for each of the followee's habits, they are able to see the most recent event.  
Related: RequestFollow

Flow:  
1. The followee selects an option to accept or decline the request
1. The system removes the request from the followee's list of requests
1. If the request is accepted, the system adds the followee to the follower's list of followed users

***
05.03.01:

Use Case Name: ViewFollowedStatus  
User Story: As a participant, I want to view as a list the habit statuses of the participants I am granted to follow, ordered by participant identifier then habit title. (US 05.03.01)  
Primary Actors: User  
Goal: User can view habit statuses from the participants that user follows as a list  
Trigger: User selects the view habits from followed users option  
Precondition: The user follows at least one other user  
Post-condition: On success, the user will be shown a list of habits that the people they are following have created, ordered by participant identifier then habit title.  

Flow: 
1. The system will go through all of the users that the user followed and keep track of their created habits
1. The system will sort the habits by the name of the user who created them, and then by the habit title
1. The system displays the sorted collection

Exceptions:  
1. If the user is not connected to the internet  
1.1 They will be shown an empty list  
3. If there are no habits from any of the followed users  
3.1 A notification is displayed informing the user no habits were found  
