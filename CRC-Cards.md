## UML Diagram:

<img width="893" height="773" alt="Project Part 2 CRC Visualization" src="https://github.com/user-attachments/assets/a780885b-f95e-4738-8638-3a8cfc97ea75" />

---

### **Class: Event**

**Responsibilities:**

* Store and manage data for an event (title, timeframe, location, description, and poster image).
* Maintain all participant lists: WaitList, WonList, LostList, CancelList, and AcceptList.
* Handle user registration (add/remove entrants).
* Sync event changes with Firestore (create, update, delete).
* Manage event notification triggers (send to winners, losers, or cancellations).
* Provide Parcelable support for passing data between fragments.

**Collaborators:**

* Organizer
* Entrant
* WaitList
* WonList
* LostList
* CancelList
* NotifyUser
* Firebase Firestore

---

### **Class: WaitList**

**Responsibilities:**

* Track entrants who have signed up but not yet been selected.
* Allow adding/removing entrants from the waitlist.
* Clear all entrants when needed.
* Notify entrants when they are moved to another list or when an event update occurs.

**Collaborators:**

* Event
* Entrant
* NotifyUser

---

### **Class: WonList**

**Responsibilities:**

* Track entrants selected (“winners”) for event participation.
* Support adding/removing entrants.
* Interact with WaitList and LostList when entrants cancel.
* Send notification when entrants are selected.

**Collaborators:**

* Event
* WaitList
* LostList
* NotifyUser
* Entrant

---

### **Class: LostList**

**Responsibilities:**

* Store entrants who were not selected in the draw.
* Notify entrants they were not chosen.
* Manage transitions when replacement draws occur.

**Collaborators:**

* WaitList
* WonList
* NotifyUser

---

### **Class: CancelList**

**Responsibilities:**

* Track entrants who cancel after being chosen.
* Remove entrants from WonList and LostList when they cancel.
* Notify the user and organizer about cancellation.

**Collaborators:**

* WaitList
* WonList
* LostList
* NotifyUser

---

### **Class: NotifyUser**

**Responsibilities:**

* Manage all in-app and system-level notifications using Android’s `NotificationManager`.
* Create notification channels for the app.
* Send notifications to single users (`sendNotification`).
* Broadcast notifications to multiple recipients (`sendBroadcast`).
* Log or skip notifications if user has opted out.

**Collaborators:**

* Event
* Profile
* Android NotificationManager
* NotifyLog

---

### **Class: NotifyLog**

**Responsibilities:**

* Store a record of notifications sent.
* Track who sent and who received notifications.
* Provide history for administrators or debugging.

**Collaborators:**

* NotifyUser
* Administrator

---

### **Class: Profile**

**Responsibilities:**

* Store user details (username, email, phone number, account type).
* Manage profile updates (edit email, username, phone).
* Track notification preference (`notificationsEnabled`).
* Handle profile persistence through Firestore.

**Collaborators:**

* Event
* NotifyUser
* Firebase Firestore

---

### **Class: ProfileFragment**

**Responsibilities:**

* Display and update profile information.
* Allow enabling/disabling notifications (Switch).
* Update Firestore with modified user data.
* Handle sign-out navigation.

**Collaborators:**

* Profile
* Firebase Firestore
* MainActivity

---

### **Class: MainActivity**

**Responsibilities:**

* Serve as the app’s entry point and host the navigation controller.
* Initialize notification channel for app-wide notifications.
* Handle runtime permissions for notifications (Android 13+).
* Manage BottomNavigationView visibility based on current fragment.
* Maintain global state (`currentUser`, `admin`, `loggedIn`).

**Collaborators:**

* NavController
* Firebase Firestore
* Profile
* NotifyUser

---

### **Class: EventsFragment**

**Responsibilities:**

* Display the list of events from Firestore in real-time.
* Listen for event updates (`addSnapshotListener`).
* Navigate to detailed event pages (`EventFragment`).
* Manage the RecyclerView adapter and event click listeners.

**Collaborators:**

* Event
* MyRecyclerViewAdapter
* Firebase Firestore
* NavController

---

### **Class: EventFragment**

**Responsibilities:**

* Display event details (title, description, location, image).
* Allow entrants to sign up, withdraw, or cancel participation.
* Allow organizers to delete events or send notifications.
* Use `NotifyUser` to send in-app notifications.
* Update Firestore whenever event participant lists change.

**Collaborators:**

* Event
* NotifyUser
* Firebase Firestore
* MainActivity
* NavController

---

### **Class: Organizer**

**Responsibilities:**

* Create and edit events.
* View participant lists for their events.
* Send notifications to entrants.
* View a map of registered users.

**Collaborators:**

* Event
* NotifyUser
* EventMap
* WaitList
* WonList
* LostList
* CancelList

---

### **Class: Administrator**

**Responsibilities:**

* Monitor and manage all events and user profiles.
* Delete events or profiles when required.
* Review notification logs.
* Maintain global oversight of app data.

**Collaborators:**

* Event
* Profile
* NotifyLog
* NotifyUser

---

### **Class: EventList**

**Responsibilities:**

* Maintain a master list of all events.
* Provide filtering and sorting capabilities.
* Support syncing with Firestore and UI updates.

**Collaborators:**

* Event
* Firebase Firestore

---

### **Class: FilterEvent**

**Responsibilities:**

* Apply filters on EventList (location radius, category, etc.).
* Return events matching user preferences or proximity.

**Collaborators:**

* EventList
* Location
* Profile

---

### **Class: Database**

**Responsibilities:**

* Interface with Firebase Firestore.
* Handle CRUD operations for Events and Profiles.
* Maintain offline sync where applicable.

**Collaborators:**

* EventList
* Profile

---

### **Class: Location**

**Responsibilities:**

* Represent an event’s physical or geolocation data.
* Support geolocation toggling and validation.

**Collaborators:**

* Event
* EventMap

---

### **Class: EventMap**

**Responsibilities:**

* Display all event-related locations on a map.
* Allow organizers to view entrant distribution.

**Collaborators:**

* Event
* Organizer
* Location

---

### **Class: QRScanner**

**Responsibilities:**

* Scan QR codes and redirect users to the corresponding event.
* Validate and fetch event details from Firestore.

**Collaborators:**

* Event
* Entrant

---

### **Class: Lottery**

**Responsibilities:**

* Randomly select entrants from the WaitList into the WonList.
* Trigger notifications upon selection or rejection.

**Collaborators:**

* Event
* WaitList
* WonList
* LostList
* NotifyUser

---

### **Class: SignIn**

**Responsibilities:**

* Allow users to sign up or log in.
* Validate credentials against stored profiles.
* Route users based on role (Entrant, Organizer, Admin).

**Collaborators:**

* Profile
* Firebase Firestore
* MainActivity

---