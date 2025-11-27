---
### Class: `Profile`

**Responsibilities**

* Store user details (id, username, email, phone number, account type).
* Track notification preference via `notificationsEnabled`.
* Store and update user geolocation (latitude, longitude) for geofenced events.
* Maintain a history of `Action` objects representing user actions (join, withdraw, accept, decline).
* Persist profile data to Firestore (read/update).

**Collaborators**

* `Event` (as organizer and entrant).
* `Action`
* `ProfileFragment`
* `MainActivity`
* Firebase Firestore
* `NotifyUser`
* `NotificationJ`

---

### Class: `Action`

**Responsibilities**

* Represent a single user action related to events (e.g., “Join waitlist”, “Accept place in event”).
* Store metadata for the action (description, value, eventId).
* Provide getters used for displaying history or logging.

**Collaborators**

* `Profile`
* `Event`

---

### Class: `Event`

**Responsibilities**

* Store and manage event data (id, title, description, location, timeframe, dateTime, poster, QR link, radius, useGeolocation).
* Maintain participant lists:

  * `waitList`, `wonList`, `lostList`, `cancelList`, `acceptList` (all `List<Profile>`).
* Handle user registration operations:

  * `addToWaitList`, `removeFromWaitList`, `addToCancelList`, `addToAcceptList`.
* Store lottery configuration (`winnerNumber`, `waitListCap`).
* Perform lottery draws using `drawLottery()` to populate `wonList` and `lostList`.
* Provide Parcelable/serializable support for passing between fragments.
* Persist changes to Firestore via fragments.

**Collaborators**

* `Profile` (organizer + entrants)
* `EventFragment`
* `MyEventDetailsFragment`
* `EntrantInfoFragment`
* `NotificationJ`
* Firebase Firestore

---

### Class: `NotificationJ`

**Responsibilities**

* Represent a single notification stored in Firestore.
* Store metadata: title, body, sender (organizer/admin profile id), recipient (profile id), related eventId, timestamp, read flag.
* Provide getters used in UI (notification lists, adapters).
* Support mapping to/from Firestore documents.

**Collaborators**

* `Profile` (sender, recipient)
* `Event`
* `NotificationFragment`
* `AdminListFragment`
* `EventsFragment` (listener)
* Firebase Firestore

---

### Class: `NotifyUser`

**Responsibilities**

* Wrap Android `NotificationManager` to send local (system) notifications.
* Build and display individual OS notifications (`sendNotification(Profile, String)`).
* Broadcast notifications to multiple recipients (`sendBroadcast(List<Profile>, String)`).
* Respect `Profile.notificationsEnabled` and skip users who opted out.
* Attach `PendingIntent` so tapping the notification opens the app.

**Collaborators**

* `Profile`
* `EventFragment`
* `EventsFragment`
* `EntrantInfoFragment`
* `MainActivity`
* Android `NotificationManager` / `NotificationChannel`

---

### Class: `MainActivity`

**Responsibilities**

* Serve as the app’s entry point and host the navigation graph.
* Maintain globally logged-in `currentUser` (a `Profile`).
* Create and register the notification channel for the app.
* Handle runtime permission requests for notifications (Android 13+).
* Manage bottom navigation visibility depending on current fragment.

**Collaborators**

* `Profile`
* `NotifyUser`
* `EventsFragment`
* `ProfileFragment`
* Firebase Firestore
* `NavController`

---

### Class: `EventsFragment`

**Responsibilities**

* Display the list of events in a `RecyclerView`.
* Listen to the `Events` Firestore collection and update the list in real time.
* Navigate to `EventFragment` when an event is selected.
* Start a Firestore listener on the currently logged-in user’s notifications subcollection:

  * Trigger local OS notifications when new unread `NotificationJ` objects appear.
  * Mark notifications as read after they are surfaced.
* Provide the main entry point for entrants to discover and open events.

**Collaborators**

* `Event`
* `MainActivity` (for `currentUser`)
* `NotifyUser`
* `NotificationJ`
* `EventViewModel`
* Firebase Firestore
* `NavController`
* RecyclerView adapter (event list)

---

### Class: `EventFragment`

**Responsibilities**

* Display detailed information for a single `Event` (title, description, location, poster, QR code, date/time).
* Show appropriate actions based on the current user’s state:

  * `Sign Up` / `Withdraw` (waitlist).
  * `Accept` / `Decline` (if in `wonList`).
  * Static status text if `lost`, `cancelled`, or `accepted`.
* Handle waitlist enrollment:

  * Optionally collect geolocation (`getLocationAndJoinWaitlist`) if `useGeolocation` is true.
  * Call `joinWaitlist()` and update Firestore.
* Handle waitlist withdrawal and acceptance/decline:

  * Update event participant lists and Firestore.
  * Append `Action` entries to user history.
  * Use `NotifyUser` to inform user of actions like “Joined waitlist” or “Withdrawn”.
* On **Decline**, add user to `cancelList` and create a `NotificationJ` (“You cancelled your spot”) in their notifications subcollection.
* Listen for real-time event updates (participant lists, etc.) and adjust buttons accordingly.
* Allow admins/organizers to delete events.

**Collaborators**

* `Event`
* `Profile` (currentUser)
* `Action`
* `NotifyUser`
* `NotificationJ`
* Firebase Firestore
* `EventViewModel` (QR code)
* `MainActivity`
* `NavController`
* Android location APIs (`FusedLocationProviderClient`)

---

### Class: `MyEventDetailsFragment`

**Responsibilities**

* Display organizer-side details for a single event the organizer owns.
* Provide a **Lottery** control button to:

  * Call `event.drawLottery(...)` using `winnerNumber`, `waitList`, or `lostList`.
  * Update the event document in Firestore.
* After a lottery run, create `NotificationJ` records for:

  * All entrants in `wonList` (“You won the lottery!”).
  * All entrants in `lostList` (“You were not selected…”).
* Serve as entry point to `EntrantInfoFragment` for participant management.

**Collaborators**

* `Event`
* `Profile` (entrants, organizer)
* `NotificationJ`
* Firebase Firestore
* `NavController`

---

### Class: `EntrantInfoFragment`

**Responsibilities**

* Show organizer-facing participant lists for an event:

  * Waitlisted, Won/Enrolled, Lost, Accepted, Cancelled (via spinner selection).
* Display entrants using a `ProfileAdapter`.
* Allow organizer to **remove** entrants from a given list:

  * Update relevant event list(s) in Firestore.
  * Create a notification when an entrant is removed (e.g., “Removed from event”).
* Provide a **notification overlay**:

  * Select group (Waitlisted / Enrolled / Cancelled).
  * Compose a custom message.
  * For each profile in the group:

    * Create a `NotificationJ` in `Profiles/{id}/Notifications`.
    * Respect `notificationsEnabled` on each recipient.
* Optionally use `NotifyUser` for direct OS notifications in some flows.

**Collaborators**

* `Event`
* `Profile`
* `NotificationJ`
* `NotifyUser`
* Firebase Firestore
* `MyEventDetailsFragment`
* RecyclerView / `ProfileAdapter`

---

### Class: `NotificationFragment`

**Responsibilities**

* Load all notifications for the current user (`Profiles/{id}/Notifications`).
* Display notifications in a `RecyclerView` (newest first).
* On notification click:

  * Fetch the related `Event` using `eventID`.
  * Navigate to `EventFragment` with the full event object.
* Reflect read/unread state according to Firestore data.

**Collaborators**

* `NotificationJ`
* `Event`
* Firebase Firestore
* `NavController`
* RecyclerView adapter (notifications list)
* `MainActivity` (currentUser)

---

### Class: `AdminListFragment`

**Responsibilities**

* Load and display all notifications from the global `Notifications` collection for admin oversight.
* For each `NotificationJ`, fetch the sender `Profile` to show human-readable organizer/admin name.
* Provide an overview for administrators to audit notification activity (who sent what to whom).

**Collaborators**

* `NotificationJ`
* `Profile`
* Firebase Firestore
* RecyclerView adapter (admin notification list)

---

### Class: `ProfileFragment`

**Responsibilities**

* Display the logged-in user’s profile info (username, email, phone, avatar).
* Allow editing and saving profile data back to Firestore.
* Show a `Switch` to enable/disable notifications:

  * Update `Profile.notificationsEnabled` locally and in Firestore.
* Handle sign-out flow and navigation back to the sign-in screen.

**Collaborators**

* `Profile`
* `ProfileViewModel`
* Firebase Firestore
* `MainActivity`
* `NavController`

---

### Class: `ProfileViewModel`

**Responsibilities**

* Hold and expose the list of `Profile` objects as `LiveData` for UI layers.
* Fetch profiles from Firestore (e.g., to resolve organizer names by id).
* Provide observable data for fragments like `ProfileFragment` and `EntrantInfoFragment`.

**Collaborators**

* `Profile`
* Firebase Firestore
* `ProfileFragment`
* `EntrantInfoFragment`
* `MyEventDetailsFragment` (indirectly via organizer names)

---

### Class: `EventViewModel`

**Responsibilities**

* Manage QR code bitmap loading for events.
* Given a QR code URL, download and decode it into a `Bitmap`.
* Expose the `Bitmap` via `LiveData` so `EventFragment` can observe and display it.
* Clear cached bitmap when an event is changed or fragment is recreated.

**Collaborators**

* `Event`
* `EventFragment`
* Firebase Storage / network
* Android `Bitmap` / image APIs

---

### Class: `SignIn` (Activity/Fragment)

*(Keeps your existing conceptual CRC, doesn’t conflict with notifications work.)*

**Responsibilities**

* Allow users to register or sign in.
* Validate credentials against stored profiles in Firestore.
* Load the user’s `Profile` and set it as `MainActivity.currentUser`.
* Route users to different screens based on role (`type`: Entrant, Organizer, Admin).

**Collaborators**

* `Profile`
* Firebase Firestore
* `MainActivity`
* `NavController`

---