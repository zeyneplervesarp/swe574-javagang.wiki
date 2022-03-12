# Requirements

## Registration and Authentication
	1. The users can sign-up to the system
	2. To sign-up the user must enter their name and password
	3. Users can upload a profile picture
	4. To sign-up the user must enter their name, password, location and a small biography
	5. Users shall be able to choose from a predefined list of tags while registering
	6. Users shall view the location that they have chosen on the map while registering
	7. Users shall display profile information if authorized
	8. Users shall display detailed service information if authorized
	9. Users shall display filtered and sorted service information if authorized
	10. Users shall receive an error when making an unauthorized request
## Users and Authorization
	1. To sign-up the user must enter their name, password, location and a small biography
	2. The system has different types of users
	3. These users have different privileges
	4. The system has admin roles
	5. Users can display their own profiles
	6. Users can view other users’ profiles
	7. Users can create new services
	8. Users can request to join services
	9. Users shall display the requests made to their services
	10. Users shall receive notifications
	11. Users can follow other registered users
	12. Users can be followed by other registered users
	13. Notifications shall be sent to the followed user when a user follows them
	14. Users can spend their credits
	15. Users shall receive notifications
	16. Users can follow other registered users
	17. Users can be followed by other registered users
	18. Notifications shall be sent to the followed user when a user follows them
	19. Users can gain new credits
	20. Users shall display all notifications they have received
	21. Users can upload a profile picture
	22. The users can block other users from following them
	23. Users can message other users
	24. Admins can review complaints
	25. Admins can remove offerings and users
	26. Users can flag services
	27. Guests shall view services
## Services
	1. Services shall belong to a single user
	2. Services can be offered by users only
	3. Users shall request services
	4. Services shall have a quota for attendees
	5. Services shall have the date and time information
	6. Services must have a description
	7. Services shall be sorted by the distance to a logged in user
	8. Services shall be sorted by their created date and service’s date
	9. Services should be approved by both the created user and the attendees
	10. Services can be complete when the created user and an attendee confirms it
	11. Services must display a location information
	12. Services shall have a map to display the location
	13. Services can be flagged by users to be reviewed
       _** 14. Users shall enter physical location or Zoom link when creating services.**_
## Request
	1. Users can request a service if they have available credits
	2. Requests shall be displayed by the service creator
	3. Requests shall be approved or denied by the service creator
	4. Notifications shall be sent to the service creator when a request is made
## Approval and Denial
	1. Users shall approve or deny requests made to their services
	2. Notifications shall be sent to the requester when a request is approved or denied
## Balance
	1. Users shall have a balance
	2. Balance shall have the credit information of a user
	3. Balance shall be increased when a service of a user is successfully complete
	4. Balance shall have credits and credits on hold
	5. Requesting a service shall put credits of requester on hold depending on the credit of the service that was offered
	6. Users initially have 5 time credits in their balance
	7. Consuming a service decreases the users' balance depending on the credit of the service that was consumed
	8. Providing a service increases the users' balance depending on the credit of the service that was offered
	9. There is an upper limit of the user balance
	10. There is a lower limit of the user balance
	11. The users cannot offer any services when they reach the upper limit of their balance
	12. The users cannot consume any services when they reach the lower limit of their balance
	13. Balance shall be displayed on the user’s own profile page
	14. Credits shall be on hold when a request is made for a service
## Events
	1. The events are created by users
	2. The users can participate in events
	3. The system shall display the event information
	4. The system shall display the guests of an event
	5. The events shall have a comment section
	6. The users can comment on the comment section of an event
	7. The system should make recommendations to the users based on the past events that they have participated
	8. Events must display the location of an event
	9. Events do not have any approval system
## Homepage and Feed
	1. Homepage should contain a link to user page and a feed
	2. If the user is signed-in the feed displays the events and services created by the users that they follow
	3. If a guest enters the system they see a list of services
	4. If a guest enters the system they see a list of events
## Security
	1. A token should be used for user authentication
	2. Registered and logged in users shall be authenticated
	3. A balance belonging to the user shall be visible to them only
## System Requirements
	1. The system shall be a web application
	2. The backend shall be a REST api
	3. The frontend shall be a web application
	4. Frontend shall consume the api
	5. The system shall be in English
	6. The system should be accessible on web
	7. The system should be deployed on cloud
