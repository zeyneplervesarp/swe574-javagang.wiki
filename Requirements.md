**The new requirements are marked with bold text.**

## System Requirements
1. The system shall be a web application
2. The backend shall be a REST api
3. The frontend shall be a web application
4. Frontend shall consume the api
5. The system shall be in English and 
6. The system shall be accessible on web
7. The system shall be deployed on cloud
8. Geolocation shall be used for the location information.

## Tags
9. There shall be tags that will be attached to a user's skills and interests, as well as to services and events.
10. If a user cannot find a tag, they shall be able to create a new one.
11. There shall be some illegal tags (about hate, racism, self-harm, etc).

## Registration and Authentication
12. The users can sign up to the system
13. To sign up the user must enter their name and password
14. Users can upload a profile picture
15. To sign up the user must enter their name, password, location and a small biography
16. Users shall be able to choose from a predefined list of tags while registering
17. Users shall view the location that they have chosen on the map while registering
18. Users shall display profile information if authorized.
19. Users shall display detailed service information if authorized.
20. Users shall display filtered and sorted service information if authorized
21. Users shall receive an error when making an unauthorized request

## Homepage and Feed
22. Homepage shall contain a link to user page and a feed
23. If the user is signed-in the feed displays the events and services created by the users that they follow.
24. There shall be a "featured" section that contains the selected service by the admin for that week.
25. If a guest enters the system they see a list of services
26. If a guest enters the system they see a list of events
27. New Tag page shall be accessible for logged-in members from the home page.

## Security
28. A token should be used for user authentication
29. Registered and logged-in users shall be authenticated
30. The time credit belonging to the user shall be visible to them only

## Users and Authorization
31. To sign up the user must enter their name, password, location and a small biography.
32. The system has different types of users: members and admins.
33. These users shall have different privileges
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
44. Users can upload a profile picture
45. The users can block other users from following them
46. Users can message other users
47. Users can flag other services
48. Guests shall view services

### Notifications
49. There shall be a notification window accessible from the navigation bar.
50. Users shall display all notifications they have received
51. The users shall see the notification and the date sent in the notifications window.
52. The read notifications shall be marked with bold text.
53. the unread notifications shall be marked with gray, faint text.
54. Once the user opens the notifications window, the displayed notifications shall be marked read.
55. Notifications shall be sent to the followed user when a user follows them.
56. Notifications shall be sent to the requester when a request is approved or denied
57. The owner of a service shall receive a message when someone applies to their service.
58. The applicant of a service shall receive a message is the owner of the service accepts their application.
59. The applicants and the participants of a service shall receive a notification if the service has been edited by the owner.
60. The participants of an event shall receive a notification if it is edited by the organizer.
61. The member who requested a service shall be notified if another members offers their service.

### Time credits
62. Users shall have time credits
63. Every user shall have 5 time credits as they sign up by default.
64. Time credits shall be increased when a service of a user is successfully complete
65. Time credits shall have credits and credits on hold
66. Requesting a service shall put credits of requester on hold depending on the duration of the service that was offered
67. Users initially have 5 time credits in their time credits
68. Consuming a service decreases the users' time credits depending on the duration of the service that was consumed
69. Providing a service increases the users' time credits depending on the duration of the service that was offered
70. There is an upper limit of the user time credits
71. There is a lower limit of the user time credits
72. The users cannot offer any services when they reach the upper limit of their time credits
73. The users cannot consume any services when they reach the lower limit of their time credits
74. Time credits shall be displayed on the user’s own profile page
75. Time credits shall be on hold when a user apply to a service 
76. Members who have more than 100 time credits shall not be able to open a new service or give a service.

### Reputation
77. Every member shall have reputation points.
78. New members shall have 10 reputation points by default after sign-up.
79. After every service, the member(s) who took the service are asked to rate the member who gave the service.
80. In the rating, the receiving member(s) shall rate the member who offered the service from 0 to 5.
81. This rating shall be added to the member's reputation points.
82. In the case of no show, the member shall lose 10 reputation points.
83. If the receiver or the offerer cancels the service after the cancellation deadline that the offerer has set, they lose 5 reputation points.
84. If the offerer fails to choose a receiver until 5 days before the service, the offerer loses 5 reputation points.
85. A member's reputation points cannot go below 0.

### Badges
86. The badges of a member shall be visible to every other member and guest.
87. The members whose profiles are younger than 3 months or have given/taken less than or equal to 10 services shall have the "newcomer" badge.
88. The members who have given/taken more than 10 services from a newcomer shall have a "mentor" badge.
89. The members who have given/taken more than 20 services from a newcomer shall have the "super mentor" badge.
90. The members who have given/taken more than 20 services shall have the regular badge.
91. The members who have organized more than 10 services shall have the "community builder" badge.

## Editing Services
92. The system shall notify the applicant users when the creator changes something in the service.
93. Admins shall be able to edit services.
94. Admins shall be able to edit events.
95. Admins shall be able to delete services.
96. Admins shall be able to delete events.

## Services
97. Services shall belong to a single user.
98. Services can be offered by users only.
99. Users shall apply for services.
100. Services shall have a quota for attendees
101. Services shall have the date and time information
102. Services shall have a description.
1.Users shall enter an "application deadline" while creating services. Such as "Apply by this date and time"
103. Any user with enough time credits shall apply for a service.
104. the owner of the service shall 
105. Services shall be sorted by the distance to a logged-in user
106. Services shall be sorted by their created date and service’s date
107. At the end of the service, it should be approved by both the created user and the attendees
108. Services can be complete when the created user and an attendee confirms it
109. Services must display a location information
110. Services shall have a map to display the location
111. Users shall enter physical location or Zoom link when creating services. **
112. Users can search for services by entering any location.

-- Repeating services

113. Members shall choose if the service is repeating or not.
    1. if the service is repeating, the members shall choose the first slot of the service, and the frequency.
    2. if the service is not repeating, the members shall choose a date and time for a slot and add it.
114. Members shall be able to offer at most 10 services at a time.
115. For very service that a member is offering, the system shall unofficially add to the amount of the time credits that the offerer is going to gain from that service. (if a member has 90 credits and is offering 10 services that worth 1 hour each, they cannot create a new service)
116. If any of the services of a member are repeating, and the member has the maximum amount of credits, the system shall block other members to sign up for that service.

-- Service Applicants

117. The system shall count the number of times a receiver was rejected from taking a service.
118. The order that the members who signed up for the same service and time slot is listed shall be from the one who was rejected the most to least.
119. If the offerer fails to choose a receiver by 5 days before the service, that service is cancelled, and the offerer loses 5 reputation points.

## Deadlines
120. If a service is on zoom, application can be done until 30 minutes before the service start time.
121. The service creator shall not be able to edit the service if 24 hours is left to until the service  starts.
122. Users shall not be able to apply for a service past the deadline set by the owner of the service.

### Requesting a service
123. Users can request a service if they have available credits
124. Requests shall be displayed by the service creator
125. Notifications shall be sent to the service creator when a request is made

--
126. Members who don't have enough credits shall not be able to request a service.
127. If a member searches for a service and can't find it, they shall be able to request it.
128. Requesting a service, members shall be asked to enter the name, a short description, the estimated duration, the location,
     select related tags, and the days that they request it.
129. The member who requests the service shall specify if this service will be a repeating one or not and specify its frequency.
130. Once a member posts a service request, it shall appear in the searches of the "requests" page with a link "offer the service"
     attached to it.
131. The "offer the service" link shall direct the members who want to offer that service to the "new service creation" page.
132. The "Offer the Service" page shall be identical to the "create new service" page.
133. In the "offer the service" page, the system shall fill the fields automatically with the information that the member who requested the service entered.
134. Once that service is created, the member who requested it gets a message with a link to the "manage service" page.

## Events
135. Users shall be able to create events.
136. The users shall be able to participate in events.
137. Members shall not lose/gain time credits by creating/joining an event.
138. There shall be no limit to the number of people joining an event. 
139. When creating an event, the member shall be asked to enter the name of the event, a short description, select tags, enter a location,
         and the day and time.
140. When a member signs-up for an event, they shall deposit 2 time credits and take them back once the event is over.
141. If a member does not join an event that they signed-up for, they don't get their deposited time credits back.
142. The system shall display the event information.
143. The system shall display the guests of an event on the event information page.
144. The events shall have a comment section
145. The users can comment on the comment section of an event
146. The system should make recommendations to the users based on the past events that they have participated
147. Events must display the location of an event

## Administration

### Admins
148. The system has admin roles.
149. Admins can review complaints
150. Admins can remove offerings and users.
151. Admins shall go through newly created services and pick one of them every week.
152. This service shall be displayed as "featured" at the home page.

### Admin Dashboard
153. Admins shall  see activities of all the users in the system.
154. Admins shall see when users are attending to a service.
155. Admins shall see if the users are attending to an event.
156. Admins shall see if the users are creating  a service.
157. Admins shall see if the users are creating an event.
158. Admins shall see every successful user login.
159. Admins shall see every unsuccessful user login.

### Flagging
160. Users can flag other services. **
161. If a service is flagged by more than 5 users, the service shall be reviewed by an admin. **
162. Users can flag events as not appropriate. **
163. Users shall be able to flag other members as not appropriate.

## User Schedule
164. User history page shall be accessible from the profile page.
165. Users shall see their activity 
166. Users shall see activities of the users they follow.
167. Users shall see if the users they follow are attending to a service.
168. Users shall see if the users they follow are attending to an event.
169. Users shall see if the users they follow are creating  a service.
170. Users shall see if the users they follow are creating an event.
171. Users shall see if the users they follow have started following another user.
