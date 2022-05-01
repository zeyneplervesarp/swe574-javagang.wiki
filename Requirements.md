**The new requirements are marked with bold text.**

# 1. System Features (Functional Requirements)

In this section, the functional requirements are categorized by features.

# 1.1. Services

## 1.1.1. Creating Services

1.1.1.1. The user shall be able to create services.

1.1.1.2. The user shall be able to apply to services.

1.1.1.3. Only one user shall be able to be the creator of one service.

1.1.1.4. Only registered users shall be able to create services.

1.1.1.5. The user shall be able to apply for other users' services.

1.1.1.6. The user shall be able to determine a quote of attendees of the service they create.

1.1.1.7. The user shall be able to input date information of the service they create.

1.1.1.8. The user shall be able to input time information of the service they create.

1.1.1.9. The user shall be able to input description of the service they create.

1.1.1.10. The user shall be able to input application deadline of the service they create. *

1.1.1.11. The user shall be able to input location information of the service they create.

1.1.1.12. The user shall be able to choose between a physical service or a virtual service while creating a service. *

1.1.1.13. The user shall be able to input a zoom link while creating a virtual service.

## 1.1.2. Applying for Services

1.1.2.1. Only users with time credits more than a service's time credit cost, shall be able to apply for a service.

## 1.1.3. Listing Services

1.1.3.1. The system shall display services sorted by the distance to a logged-in user's location.

1.1.3.2. The system shall display services sorted by their created date and service's date.

1.1.3.3. The users shall be able to search for services by entering location.

## 1.1.4 Editing Services

1.1.4.1. The system shall notify the applicant users when the service creator changes something in the service.

1.1.4.2. The admin shall be able to delete services.

1.1.4.3. The admin shall be able to delete events.

## 1.1.5. Deadlines of Services

1.1.5.1. The applicant user shall be able to apply for a virtual service until 30 minutes before the start time. *

1.1.5.2. The service creator user shall be able to edit the service until 24 hours is left to service start time. *

1.1.5.3. The users shall be able to apply for a service before the service deadline time. *

## 1.1.6. The Handshake of Services

1.1.6.1. The attending user shall be able to approve the service after they have attended it.

1.1.6.2. The creator user shall be able to approve that the service is completed.

1.1.6.3. The creator user shall be able to complete a service after all attendees have confirmed that the service took place.

# 1.2. Events

## 1.2.1. Creating Events
1.2.1.1. The users shall be able to create events.

1.2.1.2. The users shall be able to set the time credits to attend an event to zero when creating the event.

1.2.1.3. The system shall set the quota of an event to limitless when an event is being created.

1.2.1.4. The user shall be able to input name of the event they are creating.

1.2.1.5. The user shall be able to input short description of the event they are creating.

1.2.1.6. The user shall be able to select tags of the event they are creating.

1.2.1.7. The user shall be able to input location of the event they are creating.

1.2.1.8. The user shall be able to date of the event they are creating.

1.2.1.9. The user shall be able to time of the event they are creating.


## 1.2.2. Attending Events

1.2.1.1. The users shall be able to participate in events. 

# 1.3. Tags

## 1.3.1. Creating Tags

1.3.1.1. The user shall be able to add tags to their profile. 

1.3.1.2. The user shall be able to create a new tag when the tag does not exist in the system. 

1.3.1.3. The user shall be able to add tags to services they are creating.

1.3.1.4. The user shall not be able to enter illegal tags. 

## 1.3.2. Adding tags
1.3.2.1. The user shall be able to add tags to their profile page that can be linked to their skills. 

1.3.2.2. The user shall be able to add tags to their profile page that can be linked to their interests.

1.3.2.3. The user shall be able to add tags to the services they create.

1.3.2.4. The user shall be able to add tags to the events they create.

# 1.4. Notifications

## 1.4.1. Sending Notifications

1.4.1.1. The user shall receive a notification when another user follows them.

1.4.1.2. The service applicant user shall receive a notification when service creator user approves their application to a service.

1.4.1.3. The service applicant user shall receive notification when service creator user denies their application to a service.

1.4.1.4. The service creator user shall receive notification when another user applies to their service.

1.4.1.5. The service applicant user shall receive notification when the service creator user edits their service.

1.4.1.5. The event applicant user shall receive notification when the event creator user edits their event.

## 1.4.2. Handling Notifications

1.4.2.1. The user shall be able to click link to the event belonging to the notification.

1.4.2.2. When the user reads their notification, the notification will be marked as read by the system.


# 1.5. Time Credit Dynamics

## 1.5.1 Obtaining Time Credits

1.5.1.1. The service creator user's time credit shall increase by specified credit amount of a service, when the service is completed.

## 1.5.2. Holding Time Credits

1.5.2.1. When the user applies for a service, the services credit amount shall be on hold by the system, until the service is successfully completed.

## 1.5.3. Losing Time Credits

1.5.3.1. When a user applies for a service, the services credit amount shall be on hold by the system, until the service is successfully completed.

## 1.5.4. Handling Time Credits

1.5.4.1. The user shall not be able to have more time credits than the upper limit.

1.5.4.2. The user shall not be able to have less time credits than the lower limit.

1.5.4.3. The newly registered user shall receive 5 time credits.

1.5.4.4. Only the user shall be able to view their own time credit balance.

## 1.5.5. Time Credits Interacting With Other Features

1.5.5.1. The users shall not be able to offer any services when they reach the upper limit of their time credits

1.5.5.2. The users shall not be able to consume any services when they reach the lower limit of their time credits

# 1.6. Reputation Dynamics

## 1.6.1. Handling Reputation Points
1.6.1.1. Every member shall have reputation points.

1.6.1.2. New members shall receive 10 reputation points by default after sign-up.

## 1.6.2. Obtaining Reputation Points

1.6.2.1. The users who attended the service shall be able to rate the creator of the service, after service completion.

1.6.2.2. The users shall be able to select the rating from 0 to 5.


## 1.6.3. Losing Reputation Points

1.6.3.1. The user shall lose 10 reputation points when they do not show up to the service they created.

1.6.3.2. The user shall lose 5 reputation points if they cancel the service after the cancellation deadline passes.

1.6.3.3. The applicant user shall lose 5 reputation points if they cancel the application of the service after the cancellation deadline.

1.6.3.4. The user shall not be able to have reputation point less than 0.

# 1.7. Administration

## 1.7.1. Admin Functionality

1.7.1.1. The admin shall be able to see on the dashboard the user profiles as a list.

1.7.1.2. The admin shall be able to flag users profiles.

1.7.1.3. The admin shall be able to see services as a list on the dashboard.

1.7.1.4. The admin shall be able to flag services on the dashboard.

1.7.1.5. The admin shall be able to see events as a list on the dashboard.

1.7.1.6. The admin shall be able to flag events.

1.7.1.7. The admin shall be able to remove services from the system.*

1.7.1.8. The admin shall be able to remove events from the system.*

1.7.1.9. The admin shall be able to remove users from the system.*

1.7.1.10. The admin shall be able to pick 3 services to be featured. *

1.7.1.11. The admin shall be able to view featured services on the dashboard. *

## 1.7.2. Admin Dashboard Functionality *

1.7.2.1. The admin shall be able to see on the dashboard when users are attending to a service.

1.7.2.2. The admin shall be able to see on the dashboard when the users are attending to an event.

1.7.2.3. The admin shall be able to see on the dashboard when the users are creating  a service.

1.7.2.4. The admin shall be able to see on the dashboard when the users are creating an event.

1.7.2.5. The admin shall be able to see on the dashboard every successful user login.

1.7.2.6. The admin shall be able to see on the dashboard every unsuccessful user login.

1.7.2.7. The admin shall be able to see on the dashboard the count of registered users within last 24 hours, last week, last month, and all time.

1.7.2.8. The admin shall be able to see on the dashboard the count of approved service joins within last 24 hours, last week, last month, and all time.

1.7.2.9. The admin shall be able to see on the dashboard the count of created services within last 24 hours, last week, last month, and all time.

1.7.2.10. The admin shall be able to see on the dashboard the count of service applications within last 24 hours, last week, last month, and all time.

# 1.8. Flagging

1.8.1. The user can flag other services. *

1.8.2. If a service is flagged by more than 5 users, the service shall be reviewed by an admin. *

1.8.3. The user shall be able to flag events as "not appropriate". **

1.8.4. The user shall be able to flag other users.

# 1.9. User Activity *

1.9.1. The user shall be able to display the service attendance activity of the user they follow.

1.9.2. The user shall be able to display the event attendance activity of the user they follow.

1.9.3. The user shall be able to display the service creation activity of the user they follow.

1.9.4. The user shall be able to display the event creation activity of the user they follow.

1.9.5. The user shall be able to display the follow activity of the user they follow.

# 1.10. Search *

1.10.1  The user shall be able to list of relevant services when they search for a keyword.

1.10.2  The user shall be able to filter all services listed.

1.10.3. The user shall see personalized search results when they do a search.


# 1.11. Badge Dynamics

1.11.1. The users shall be able to see their own badges as well as other users' badges.

1.11.2. The user shall receive a "newcomer" badge when they are in the system for less than 3 months.

1.11.3. The user shall receive a "newcomer" badge when they have participated in less than or equal to 10 services.

1.11.4. The user shall receive a "mentor" badge that have participated in 5 services from a newcomer.

1.11.5. The user shall receive a "super mentor" badge that have participated in 10 services from a newcomer.

1.11.6. The user shall receive a "regular" badge that have participated in 20 services.

1.11.7. The user shall receive a "community builder" badge that organized more than 10 events.

1.11.8. The user shall receive a "reputable" badge that have more than 10 reputation points.

1.11.9. TThe user shall receive a "well-known badge that have more than 25 reputation points.

1.11.10. The user shall receive a "guru" badge that have more than 50 reputation points.


# 2. Non-Functional Requirements
# 2.1. Usability

# 2.2. Security

## 2.2.1. Registration
2.2.1.1. The system shall allow guests to sign up to the system.

2.2.1.2. The system shall request from the guest username for sign up.

2.2.1.3. The system shall request from the guest password for sign up.

2.2.1.4. The system shall request from the guest location for sign up.

2.2.1.5. The system shall request from the guest small biography for sign up.

2.2.1.6. The system shall request from the guest to pick tags from a predefined list of tags for sign up.

2.2.1.7. The system shall display the location that the user have chosen on the map while registering.

2.2.1.8. The system shall display profile information to the user after authenticating to the system.

2.2.1.9.  The system shall display detailed service information to the user after authenticating to the system.

2.2.1.10. The system shall display filtered and sorted service information after user authenticates to the system.


## 2.2.2. Authorization
2.2.2.1. The system shall generate a token for user authentication.

2.2.2.2. The system shall authenticate registered and logged-in users.

2.2.2.3. The system shall display an error when making an unauthorized request.


## 2.2.3. Users and Authorization

2.2.3.1 The system shall assign regular users "member type" users.

2.2.3.2. The system shall assign administrative users "admin type" users.

2.2.3.3. The system shall allow users to display their own profiles.

2.2.3.4. The system shall allow users to view other users’ profiles.

2.2.3.5. The system shall allow users to create new services.

2.2.3.6. The system shall allow users to join services.

2.2.3.7. The system shall display to the user the requests that are made to their services.

2.2.3.8. The system shall display notifications to the user.

2.2.3.9. The system shall allow users to follow other registered users.

2.2.3.10. The system shall enable users to be followed other registered users.

2.2.3.11. The system shall enable users to flag other services *

2.2.3.12. The system shall allow guests to only view services.

# 2.3.4 Activity Logging *

2.3.4.1. The System shall log activity when a user follow another user.

2.3.4.2. The System shall log activity when a user applies for a service.

2.3.4.3. The System shall log activity when a user attends an event.

2.3.4.4. The System shall log activity when a user is accepted to take a service.

2.3.4.5. The System shall log activity when a user logs in successfully.

2.3.4.6. The System shall log activity when a user attempts to log in unsuccessfully.


# 2.2.5 Recommendation *

2.2.5.1. The System shall display new users recommendations based on their tags.

2.2.5.2. The System shall display recommendations based on the users behaviour.

2.2.5.3. The system shall recommend to the users based on the past events that they have participated.


# 3. External Interface Requirements

## 3.1. User Interfaces

3.1.1. The services page shall display a map with a point on the location of the service.

3.1.2. The system shall display a notification window accessible from the navigation bar.

3.1.3. The system shall enable users to view all notifications they have received.

3.1.4. The system shall display the unread notifications marked with bold text.

3.1.5. The system shall display read notifications marked with gray, faint text.

3.1.6. The system shall display to the user their activity history on their profile page.


## 3.1.1. Homepage and Feed

3.1.1.1. The system shall display Homepage with a link to user page.

3.1.1.2. The system shall display the home page after user logs in.

3.1.1.3. The system shall display to the user services created by the users that they follow. *

3.1.1.4. The system shall display to the user events created by the users that they follow. *

3.1.1.5. The system shall display a "featured services" section to the users homepage.

3.1.1.6. The system shall display a list of services in users homepage.

3.1.1.7. The system shall display a list of events in users homepage.

3.1.1.8. The system shall display a new tag page for members from the homepage.

3.1.1.9. The system shall display time credits on the user’s own profile page.

## 3.2. System Requirements
3.2.1. The system shall work as a web application.

3.2.2. The systems backend shall function as a REST API.

3.2.3. The systems frontend shall function as a web application.

3.2.4. The systems frontend shall consume the backend API.

3.2.5. The system shall be accessible on web.

3.2.6. The system shall be deployed on cloud.

3.2.7. Geolocation shall be used for the location information.

3.2.8. The system shall maintain a list of illegal tags.

3.2.9. The system shall maintain the date of the notification.

3.2.10. The system shall calculate the reputation points from the ratings that are given to that user.

3.2.11. The system shall personalize search results according to the follow list, tags, events they have attended to.
