**The new requirements are marked with bold text.**

## 1. System Requirements
1.1. The system shall be a web application 

1.2. The backend shall be a REST api

1.3. The frontend shall be a web application

1.4. Frontend shall consume the api

1.5. The system shall be in English

1.6. The system shall be accessible on web

1.7. The system shall be deployed on cloud

1.8. Geolocation shall be used for the location information.

## 2. Tags
2.1. There shall be tags that will be attached to a user's skills or interests, as well as to services and events. 

2.2. If a user cannot find a tag, they shall be able to create a new one. 

2.3. There shall be some illegal tags (about hate, racism, self-harm, etc). - keyword list.

## 3. Registration and Authentication
3.1. The users can sign up to the system 

3.2. To sign up the user must enter their name and password 

3.3 To sign up the user must enter their name, password, location and a small biography. 

3.4 Users shall be able to choose from a predefined list of tags while registering

3.5. Users shall view the location that they have chosen on the map while registering

3.6. Users shall display profile information if authorized.

3.7. Users shall display detailed service information if authorized.

3.8. Users shall display filtered and sorted service information if authorized

3.9. Users shall receive an error when making an unauthorized request.

## 4. Homepage and Feed
4.1. Homepage shall contain a link to user page.

4.2. The system shall display the home page after login.

4.3. If the user is signed-in the feed displays the events and services created by the users that they follow. *

4.4. There shall be a "featured" section that contains the selected service by the admin for that week. *

4.5. If a guest enters the system they see a list of services

4.6. If a guest enters the system they see a list of events *

4.7. New Tag page shall be accessible for members from the home page.

## 5. Security
5.1. A token should be used for user authentication

5.2. Registered and logged-in users shall be authenticated

5.3. The time credit belonging to the user shall be visible to them only

## 6. Users and Authorization
6.1. To sign up the user must enter their name, password, location and a small biography.

6.2. The system has different types of users: members and admins.

6.3. These users shall have different privileges.

6.4. Users shall display their own profiles

6.5. Users shall view other users’ profiles

6.6. Users shall create new services

6.7. Users shall request to join services

6.8. Users shall display the requests made to their services

6.9. Users shall receive notifications

6.10. Users shall follow other registered users

6.11. Users shall be followed by other registered users

6.12. Users can follow other registered users

6.13. Users can be followed by other registered users

6.14. Users can message other users

6.15. Users can flag other services *

6.16. Guests shall view services

### 7. Notifications
7.1. There shall be a notification window accessible from the navigation bar.

7.2. Users shall display all notifications they have received.

7.3. The users shall see the notification and the date sent in the notifications window.

7.4. The unread notifications shall be marked with bold text.

7.5. The read notifications shall be marked with gray, faint text.

7.6. Once the user opens the notifications window, the displayed notifications shall be marked read.

7.7. Notifications shall be sent to the followed user when a user follows them.

7.8. Notifications shall be sent to the applicant when aan application is approved or denied

7.9. The owner of a service shall receive a message when someone applies to their service.

7.10. The applicant of a service shall receive a notification is the owner of the service accepts their application.

7.11. The applicants and the participants of a service shall receive a notification if the service has been edited by the owner.

7.12. The participants of an event/service shall receive a notification if it is edited by the organizer. *

7.13. The system shall display notifications with links inside them.

### 8. Time credits
8.1. Users shall have time credits.

8.2. Every user shall have 5 time credits as they sign up by default.

8.3. Time credits shall be increased when a service of a user is successfully complete

8.4. Time credits shall have credits and credits on hold

8.5. Applying for a service shall put credits of requester on hold depending on the duration of the service that was offered.

8.6. Consuming a service decreases the users' time credits depending on the duration of the service that was consumed

8.7. Providing a service increases the users' time credits depending on the duration of the service that was offered

8.8. There is an upper limit of the user time credits

8.9. There is a lower limit of the user time credits.

8.10. The users cannot offer any services when they reach the upper limit of their time credits

8.11. The users cannot consume any services when they reach the lower limit of their time credits

8.12. Time credits shall be displayed on the user’s own profile page

8.13. Time credits shall be on hold when a user apply to a service.

8.14. Members who have more than 100 time credits shall not be able to open a new service or give a service.

### 9. Reputation *
9.1. Every member shall have reputation points.

9.2. New members shall have 10 reputation points by default after sign-up.

9.3. After every service, the member(s) who took the service are asked to rate the member who gave the service.

9.4. In the rating, the receiving member(s) shall rate the member who offered the service from 0 to 5.

9.5. This rating shall be added to the member's reputation points.

9.6. In the case of no show, the member shall lose 10 reputation points.

9.7. If the receiver or the offerer cancels the service after the cancellation deadline that the offerer has set, they lose 5 reputation points.

9.8. If the offerer fails to choose a receiver until 5 days before the service, the offerer loses 5 reputation points.

9.9. A member's reputation points cannot go below 0.

### 10. Badges *
10.1. The badges of a member shall be visible to every other member and guest.

10.2. The members whose profiles are younger than 3 months or have given/taken less than or equal to 10 services shall have the "newcomer" badge.

10.3. The members who have given/taken more than 10 services from a newcomer shall have a "mentor" badge.

10.4. The members who have given/taken more than 20 services from a newcomer shall have the "super mentor" badge.

10.5. The members who have given/taken more than 20 services shall have the regular badge.

10.6. The members who have organized more than 10 events shall have the "community builder" badge.

10.7. The members who have more than 50 reputation points shall have "guru".

## 11. Services
11.1. Services shall belong to a single user.

11.2. Services can be offered by users only.

11.3. Users shall apply for services.

11.4. Services shall have a quota for attendees

11.5. Services shall have the date and time information

11.6. Services shall have a description.

11.7. Users shall enter an "application deadline" while creating services. Such as "Apply by this date and time" *

11.8. Any user with enough time credits shall apply for a service.

11.9. Services shall be sorted by the distance to a logged-in user. \

11.10. Services shall be sorted by their created date and service’s date \

11.11. At the end of the service, it should be approved by both the created user and the attendees

11.12. Services can be complete when the created user and an attendee confirms it

11.13. Services must display a location information

11.14. Services shall have a map to display the location

11.15. Users shall enter physical location or Zoom link when creating services. *

11.16. Users can search for services by entering any location.

11.19. Service filtering shall be from a single page. *


### 12. Editing Services *
12.1. The system shall notify the applicant users when the creator changes something in the service.

12.2. Admins shall be able to edit services.

12.3. Admins shall be able to edit events.

12.4. Admins shall be able to delete services.

12.5. Admins shall be able to delete events.

## 13. Deadlines *
13.1. If a service is on zoom, application can be done until 30 minutes before the service start time.

13.2. The service creator shall edit the service until before 24 hours is left to service start time.

13.3. Users shall be able to apply for a service if the deadline of a service is not passed.

## 14. Events *
14.1. The system shall let users to create events.

14.2. The system shall let users to participate in events. 

14.3. The system shall charge 0 time credits from users who attend events.

14.4. The system shall set the quota of an event to limitless.

14.5. When creating an event, the member shall be asked to enter the name of the event, a short description, select tags, enter a location,
     and the day and time.

14.6. The system shall display the event information.

14.7. The system shall display the guests of an event on the event information page.

14.8. The system should make recommendations to the users based on the past events that they have participated.

14.9. The events shall include the location of the event. 

## 15. Administration *

### 15.1. Admins
15.1.1. The system shall contain admin roles.

15.1.2. The admins can review and flag users, services, events. *

15.1.3. The admins shall remove services, events or users from the system.*

15.1.4. The admin shall pick 3 featured services. *

15.1.5. The system shall display featured services to the user. *

## 15.2. Admin Dashboard *
15.2.1. Admins shall see when users are attending to a service.

15.2.2. Admins shall see if the users are attending to an event.

15.2.3. Admins shall see if the users are creating  a service.

15.2.4. Admins shall see if the users are creating an event.

15.2.5. Admins shall see every successful user login.

15.2.6. Admins shall see every unsuccessful user login.

### 15.3. Flagging
15.3.1. Users can flag other services. *

15.3.2. If a service is flagged by more than 5 users, the service shall be reviewed by an admin. *

15.3.3. Users can flag events as "not appropriate". **

15.3.4. Users shall be able to flag other members.

## 16. User Schedule *

16.1. The user shall view their history on their profile page.

16.2. Users shall view their activity.

16.3. Users shall view activities of the users they follow.

16.4. Users shall view if the users they follow are attending to a service.

16.5. Users shall view if the users they follow are attending to an event.

16.6. Users shall view if the users they follow are creating  a service.

16.7. Users shall view if the users they follow are creating an event.

16.8. Users shall view if the users they follow have started following another user.

## 17. Search *

17.1  The system shall display all services so that they can be filtered in one page. *

17.2. The system shall display personalized search results for each user.

17.3. The system shall personalize search results according to the follow list, tags, events they have attended to.

## 18. Activity Logging *
18.1. The System shall log activity when a user follow another user.

18.2. The System shall log activity when a user applies for a service.

18.3. The System shall log activity when a user attends an event.

18.4. The System shall log activity when a user is accepted to take a service.

18.5. The System shall log activity when a user logs in successfully.

18.6. The System shall log activity when a user attempts to log in unsuccessfully.

## 19. Recommendation *
19.1. The System shall display brand new users recommendations based on their tags.

19.2. The System shall display recommendations based on the users behaviour.
