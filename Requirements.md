**The new requirements are marked with bold text.**

## System Requirements
1. The system shall be a web application
2. The backend shall be a REST api
3. The frontend shall be a web application
4. Frontend shall consume the api
5. The system shall be in English
6. The system shall be accessible on web
7. The system shall be deployed on cloud
8. Geolocation shall be used for the location information.

## Tags
9. There shall be tags that will be attached to a user's skills or interests, as well as to services and events.
10. If a user cannot find a tag, they shall be able to create a new one. *
11. There shall be some illegal tags (about hate, racism, self-harm, etc). - keyword list *

## Registration and Authentication
12. The users can sign up to the system
13. To sign up the user must enter their name and password
15. To sign up the user must enter their name, password, location and a small biography.
16. Users shall be able to choose from a predefined list of tags while registering
17. Users shall view the location that they have chosen on the map while registering
18. Users shall display profile information if authorized.
19. Users shall display detailed service information if authorized.
20. Users shall display filtered and sorted service information if authorized
21. Users shall receive an error when making an unauthorized request.

## Homepage and Feed
22. Homepage shall contain a link to user page.
23. The system shall display the home page after login. *
24. If the user is signed-in the feed displays the events and services created by the users that they follow. *
25. There shall be a "featured" section that contains the selected service by the admin for that week. *
26. If a guest enters the system they see a list of services
27. If a guest enters the system they see a list of events *
28. New Tag page shall be accessible for members from the home page.

## Security
28. A token should be used for user authentication
29. Registered and logged-in users shall be authenticated
30. The time credit belonging to the user shall be visible to them only

## Users and Authorization
31. To sign up the user must enter their name, password, location and a small biography.
32. The system has different types of users: members and admins. *
33. These users shall have different privileges *
34. Users shall display their own profiles
35. Users shall view other users’ profiles
36. Users shall create new services
37. Users shall request to join services
38. Users shall display the requests made to their services
39. Users shall receive notifications
40. Users shall follow other registered users
41. Users shall be followed by other registered users
42. Users can follow other registered users
43. Users can be followed by other registered users
46. Users can message other users
47. Users can flag other services *
48. Guests shall view services

### Notifications
49. There shall be a notification window accessible from the navigation bar.
50. Users shall display all notifications they have received.
51. The users shall see the notification and the date sent in the notifications window. *
52. The unread notifications shall be marked with bold text.
53. the read notifications shall be marked with gray, faint text.
54. Once the user opens the notifications window, the displayed notifications shall be marked read.
55. Notifications shall be sent to the followed user when a user follows them.
56. Notifications shall be sent to the applicant when aan application is approved or denied
57. The owner of a service shall receive a message when someone applies to their service.
58. The applicant of a service shall receive a notification is the owner of the service accepts their application.
59. The applicants and the participants of a service shall receive a notification if the service has been edited by the owner.
60. The participants of an event shall receive a notification if it is edited by the organizer. *
61. Add links to notification *

### Time credits
62. Users shall have time credits.
63. Every user shall have 5 time credits as they sign up by default.
64. Time credits shall be increased when a service of a user is successfully complete
65. Time credits shall have credits and credits on hold
66. Applying for a service shall put credits of requester on hold depending on the duration of the service that was offered.
68. Consuming a service decreases the users' time credits depending on the duration of the service that was consumed
69. Providing a service increases the users' time credits depending on the duration of the service that was offered
70. There is an upper limit of the user time credits
71. There is a lower limit of the user time credits.
72. The users cannot offer any services when they reach the upper limit of their time credits
73. The users cannot consume any services when they reach the lower limit of their time credits
74. Time credits shall be displayed on the user’s own profile page
75. Time credits shall be on hold when a user apply to a service.
76. Members who have more than 100 time credits shall not be able to open a new service or give a service.

### Reputation *
77. Every member shall have reputation points.
78. New members shall have 10 reputation points by default after sign-up.
79. After every service, the member(s) who took the service are asked to rate the member who gave the service.
80. In the rating, the receiving member(s) shall rate the member who offered the service from 0 to 5.
81. This rating shall be added to the member's reputation points.
82. In the case of no show, the member shall lose 10 reputation points.
83. If the receiver or the offerer cancels the service after the cancellation deadline that the offerer has set, they lose 5 reputation points.
84. If the offerer fails to choose a receiver until 5 days before the service, the offerer loses 5 reputation points.
85. A member's reputation points cannot go below 0.

### Badges *
86. The badges of a member shall be visible to every other member and guest.
87. The members whose profiles are younger than 3 months or have given/taken less than or equal to 10 services shall have the "newcomer" badge.
88. The members who have given/taken more than 10 services from a newcomer shall have a "mentor" badge.
89. The members who have given/taken more than 20 services from a newcomer shall have the "super mentor" badge.
90. The members who have given/taken more than 20 services shall have the regular badge.
91. The members who have organized more than 10 events shall have the "community builder" badge.
92. The members who have more than 50 reputation points shall have "guru".

## Services
97. Services shall belong to a single user.
98. Services can be offered by users only.
99. Users shall apply for services.
100. Services shall have a quota for attendees
101. Services shall have the date and time information
102. Services shall have a description.
103. Users shall enter an "application deadline" while creating services. Such as "Apply by this date and time" *
104. Any user with enough time credits shall apply for a service.
105. Services shall be sorted by the distance to a logged-in user. \
106. Services shall be sorted by their created date and service’s date \
107. At the end of the service, it should be approved by both the created user and the attendees
108. Services can be complete when the created user and an attendee confirms it
109. Services must display a location information
110. Services shall have a map to display the location
111. Users shall enter physical location or Zoom link when creating services. *
112. Users can search for services by entering any location. *
113. Rating
114. Service filtering shall be from a single page. *

### Editing Services *
115. The system shall notify the applicant users when the creator changes something in the service.
116. Admins shall be able to edit services.
117. Admins shall be able to edit events.
118. Admins shall be able to delete services.
119. Admins shall be able to delete events.

## Deadlines *
120. If a service is on zoom, application can be done until 30 minutes before the service start time.
121. The service creator shall not be able to edit the service if 24 hours is left to until the service  starts.
122. Users shall not be able to apply for a service past the deadline set by the owner of the service.

## Events *
135. Users shall be able to create events.
136. The users shall be able to participate in events.
137. Members shall not lose/gain time credits by creating/joining an event.
138. There shall be no limit to the number of people joining an event.
139. When creating an event, the member shall be asked to enter the name of the event, a short description, select tags, enter a location,
     and the day and time.
142. The system shall display the event information.
143. The system shall display the guests of an event on the event information page.
146. The system should make recommendations to the users based on the past events that they have participated
147. Events must display the location of an event

## Administration *

### Admins *
148. The system has admin roles.
149. Admins can review flags users, services, events.
150. Admins can remove services, events or users.
151. Admins shall go through newly created services and pick one of them every week.
152. There shall be 3 featured services for every week
153. This service shall be displayed as "featured" at the home page.
154. These services will be displayed until the admin removes them.

## Admin Dashboard *
154. Admins shall see when users are attending to a service.
155. Admins shall see if the users are attending to an event.
156. Admins shall see if the users are creating  a service.
157. Admins shall see if the users are creating an event.
158. Admins shall see every successful user login.
159. Admins shall see every unsuccessful user login.

### Flagging
160. Users can flag other services. *
161. If a service is flagged by more than 5 users, the service shall be reviewed by an admin. *
162. Users can flag events as not appropriate. **
163. Users shall be able to flag other members.

## User Schedule *
164. User history page shall be accessible from the profile page.
165. Users shall see their activity
166. Users shall see activities of the users they follow.
167. Users shall see if the users they follow are attending to a service.
168. Users shall see if the users they follow are attending to an event.
169. Users shall see if the users they follow are creating  a service.
170. Users shall see if the users they follow are creating an event.
171. Users shall see if the users they follow have started following another user.

## Search *
172. Service filtering shall be from a single page. *
173. The system shall output personalized search results for each user. 
174. The system shall personalize search results according to the follow list, tags, events they have attended to. 

## Activity Logging *
175. The System shall log activity when a user follow another user.
176. The System shall log activity when a user applies for a service.
177. The System shall log activity when a user attends an event.
178. The System shall log activity when a user is accepted to take a service. 
179. The System shall log activity when a user logs in successfully.
180. The System shall log activity when a user attempts to log in unsuccessfully.

## Recommendation *
181. The System shall show brand new users recommendations based on other users' activities that they follow. 
182. The System shall show recommendations based on the users behaviour.

