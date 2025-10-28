## UML Diagram:

<img width="893" height="773" alt="Project Part 2 CRC Visualization" src="https://github.com/user-attachments/assets/a780885b-f95e-4738-8638-3a8cfc97ea75" />

## Classes:
---

### Event

Responsibilities:
* Stores the data for an event such as event type, timeframe, location, etc.
* Allows entrants to sign up for the event
* Stores an image for the event poster
* Keeps track of the registration period, location requirement, and maximum number of spots

Collaborators:
* Organizer
* Entrant
* Waitlist
* Location
* EventList
* WonList
* LostList
* CancelList
---

### Waitlist

Responsibilities:
* Tracks users who have signed up for an event

Collaborators:
* Event
* Entrant

---
### EventList

Responsibilities:
* Stores the list of events

Collaborators:
* Event

---
### Profile

Responsibilities:
* Store user information such as name, email, and profile
* Store user password and user type (entrant, organizer, administrator)
* Allow the user to delete their profile

Collaborators:
* Entrant
* Organizer
* Administrator
* SignIn

---
### Entrant

Responsibilities:
* Join/leave the waitlist for an event
* View available events, as well as filter events by interests and availability
* See a history of events that they have registered for, along with whether they were selected or not

Collaborators:
* Profile
* Event
* EventList
* Waitlist

---
### Organizer

Responsibilities:
* Create events
* Set/edit event details
* View event waitlists
* View a map of all users registered for an event
* Upload/update images for event posters

Collaborators:
* Profile
* Event
* EventList
* EventMap
* WaitingList
* LostList
* WonList
* CancelList

---
### Administrator

Responsibilities:
* View events, profiles, and images
* Remove events, profiles, and images
* Remove organizers
* View all notifications sent to entrants from organizers

Collaborators:
* Profile
* Event
* EventList
* Organizers

---
### SignIn

Responsibilities:
* Allow a user to create an account, and select an account type (entrant, organizer, administrator)
* Allow a user to sign into the app, validating their information with the stored user information
* When a user logs in, give them the correct level of access depending on their account type

Collaborators:
* Profile
* Entrant
* Organizer
* Administrator

---
### Lottery

Responsibilities:
* Randomly select users from the waitlist to fill the event spaces

Collaborators:
* Event
* WonList

---
### QRScanner

Responsibilities:
* Allows an entrant to scan a QR code and be taken to the event details page for a specific event

Collaborators:
* Entrant
* Event

---
### NotifyUser

Responsibilities:
* Send out notifications to users

Collaborators:
* Entrant

---
### Location

Responsibilities:
* Stores a location

Collaborators:
* Event

---
### Database

Responsibilities:
* Connect the app to the Firestore database
* Sync local data with the database, for example: events, user accounts, etc.

Collaborators:
* EventList
* Profile

---
### EventMap

Responsibilities:
* Provide a map of the locations of all entrants who are signed up for an event

Collaborators:
* Event
* Organizer
* Location
---

### LostList

Responsibilities:
* Store entrants from WaitingList that have not been chosen and have not cancelled
* Entrants can be moved to WonList depending on the state of WonList
* Entrants in LostList are notified when they are placed in the list

Collaborators:
* WonList
* WaitingList
* NotifyUser
---

### CancelList

Responsibilities:
* Store entrants from WaitingList who have cancelled
* If they were in WonList or LostList, remove them
* Notify the user when they cancel

Collaborators:
* WaitingList
* WonList
* LostList
* NotifyUser
* Entrant
---

### WonList

Responsibilities:
* Track entrants that were chosen and have not cancelled
* Entrants can be removed and added until the deadline
* At the sign-up deadline, should only contain those who have fully signed up

Collaborators:
* WaitingList
* LostList
* Event
* NotifyUser
* Entrant
---

### NotifyLog

Responsibilities:
* Store a log of all notifications made on the app
* Track the organizer who sent the notification and the entrants who received it

Collaborators:
* NotifyUser
* Administrator
---

### FilterEvent

Responsibilities:
* A modified EventList with filter options applied by the user
* Only shows events that are within a radius of the user's location

Collaborators:
* EventList
* Event
* Location
---