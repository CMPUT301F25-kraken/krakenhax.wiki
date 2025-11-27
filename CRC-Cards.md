---
Class: Profile

Responsibilities:

Store user details: id, username, email, phoneNumber, type ("Admin", "Organizer", "Entrant").

Track notification preference with notificationsEnabled.

Store geolocation (latitude, longitude) for events requiring location.

Maintain history : List<Action> of user actions (join, withdraw, accept, decline).

Provide getters/setters and Parcelable support.

Persist profile info and updates to Firestore.

Collaborators:

Event (as organizer and entrant in various lists)

NotificationJ (as sender/recipient)

NotifyUser

ProfileFragment

EventsFragment

EventFragment

EntrantInfoFragment

NotificationFragment

AdminListFragment

ProfileViewModel

MainActivity

FirebaseFirestore

Class: Action

Responsibilities:

Represent a single user history entry (e.g., “Join waitlist”, “Accept place in event”).

Store description, optional value, and associated eventId.

Provide simple getters for display and debugging.

Collaborators:

Profile (owns a list of Action objects)

EventFragment (creates actions when user joins/withdraws/accepts/declines)

Class: Event

Responsibilities:

Store and manage event data: title, eventDetails, location, categories, timeframe, dateTime, radius, poster, qrCodeURL, orgId, useGeolocation.

Maintain participant lists: waitList, wonList, lostList, cancelList, acceptList.

Enforce capacity and lottery config via waitListCap and winnerNumber.

Handle registration flows:

addToWaitList, removeFromWaitList

addToCancelList, addToAcceptList

Implement lottery logic in drawLottery(...):

Randomly sample winners from waitlist or lostList.

Update wonList and lostList accordingly.

Provide Parcelable support for navigation.

Persist changes to Firestore via collaborating fragments.

Collaborators:

Profile (organizer and entrants)

EventFragment

MyEventDetailsFragment

EntrantInfoFragment

EventsFragment

NotificationJ (lottery results notifications reference events)

EventViewModel (QR code / image handling)

FirebaseFirestore

MainActivity

Class: NotificationJ

Responsibilities:

Represent a single notification record in Firestore:

title, body, sender, recipient, eventID, timestamp, read.

Provide getters used by adapters and fragments.

Act as a link between:

Organizer/admin (sender)

Entrant (recipient)

Target Event (eventID)

Support marking notifications as read in Firestore.

Collaborators:

Profile (sender, recipient)

Event (via eventID for deep-linking)

NotifyUser (delivers system notifications when new docs appear)

NotificationFragment

AdminListFragment

EventsFragment (notification listener)

FirebaseFirestore

NotifAdapterS (entrant)

NotifAdapterJ (admin)

Class: NotifyUser

Responsibilities:

Encapsulate Android notification building logic.

Respect Profile.notificationsEnabled before sending.

sendNotification(Profile, String) to show a single OS notification.

sendBroadcast(List<Profile>, String) to send multiple OS notifications (where used).

Configure the notification style (icon, title, text, tap behavior via PendingIntent).

Work with a notification channel created in MainActivity.

Collaborators:

Profile (recipient)

MainActivity (channel initialization)

EventFragment (join/withdraw/cancel notifications)

EntrantInfoFragment (e.g., “Removed from event”)

EventsFragment (listener-driven delivery)

Android NotificationManager

Class: MainActivity

Responsibilities:

Serve as app entry point and host the NavController.

Maintain global currentUser : Profile.

Initialize the notification channel for the app.

Request runtime notification permissions (Android 13+).

Configure the bottom navigation visibility based on active fragment.

Collaborators:

Profile

NotifyUser

NavController

FirebaseFirestore

EventsFragment

ProfileFragment

EventFragment

NotificationFragment

AdminListFragment

Class: EventsFragment

Responsibilities:

Display the list of events in a RecyclerView.

Listen to Firestore "Events" collection via addSnapshotListener.

Maintain a local List<Event> and update adapter when data changes.

Start the per-user notifications listener (startNotificationListener) on "Profiles/{profileId}/Notifications":

Detect new unread NotificationJ docs.

Trigger NotifyUser to show local notifications.

Handle navigation to EventFragment when an event is clicked.

Collaborators:

Event

Profile (current user)

NotificationJ

NotifyUser

FirebaseFirestore

MyRecyclerViewAdapter

NavController

MainActivity

EventViewModel (indirect image loading if used through adapter)

Class: EventFragment

Responsibilities:

Display single event details: title, description, location, image, QR code, date/time, registration deadline.

Show and manage waitlist info and capacity.

Handle entrant actions:

Sign up (join waitlist), withdraw, accept, decline, cancel.

Enforce geolocation when useGeolocation is true:

Request location permission.

Fetch location and save to Profile.

Update Event and Profile history in Firestore.

Wire the Accept / Decline / Signup buttons based on entrant’s status lists.

Send notifications:

Join / withdraw via NotifyUser.

Self-cancellation via NotificationJ (Profile subcollection).

Listen to changes in the corresponding Event document and refresh UI.

Collaborators:

Event

Profile

Action

NotifyUser

NotificationJ

EventViewModel (QR code bitmap)

ProfileViewModel (organizer name lookup in some flows)

FirebaseFirestore

MainActivity

NavController

Class: MyEventDetailsFragment

Responsibilities:

Provide organizer-facing view for a single event.

Show organizer controls (edit, delete, manage entrants).

Trigger the lottery:

Call event.drawLottery(...).

Persist updated event to Firestore.

After draw, create NotificationJ entries for winners and losers in each entrant’s "Profiles/{id}/Notifications" subcollection.

Navigate to EntrantInfoFragment for detailed entrant management.

Collaborators:

Event

Profile (winners, losers, organizer)

NotificationJ

FirebaseFirestore

EntrantInfoFragment

NavController

Class: EntrantInfoFragment

Responsibilities:

Show organizer a detailed view of entrants:

Waitlisted, Won, Lost, Accepted, Cancelled (via spinner).

Manage entrant lists:

Remove entrant from selected list and update Firestore.

Move entrants implicitly to cancel list where applicable (through Event methods).

Send notifications to entrants:

Use overlay to broadcast NotificationJ to:

All Waitlisted, Enrolled (Won), or Cancelled entrants.

Respect each Profile.notificationsEnabled when deciding whether to deliver to profile.

For organizer-initiated removal:

Send “Removed from event” notification (global "Notifications" collection + OS notification).

Collaborators:

Event

Profile

NotificationJ

NotifyUser

FirebaseFirestore

ProfileAdapter

MyEventDetailsFragment

NavController

Class: NotificationFragment

Responsibilities:

Display notifications for the currently logged-in entrant.

Query "Profiles/{currentUserId}/Notifications" ordered by timestamp.

Attach a snapshot listener to refresh list in real-time.

Show notifications using NotifAdapterS.

Handle notification clicks:

Call openEvent(NotificationJ) to fetch the associated Event (eventID) and navigate.

Collaborators:

NotificationJ

Event

Profile (current user)

FirebaseFirestore

NavController

MainActivity

NotifAdapterS

Class: AdminListFragment

Responsibilities:

Display a list of notifications from the global "Notifications" collection.

Listen for changes to these notifications in real-time.

Use NotifAdapterJ to show sender/recipient and message.

Provide admin oversight into system-wide notifications.

Collaborators:

NotificationJ

Profile (sender/recipient lookup)

FirebaseFirestore

NotifAdapterJ

MainActivity

Class: ProfileFragment

Responsibilities:

Display current user profile info (username, email, phone, picture).

Allow the user to update profile fields and persist them to Firestore.

Provide a Switch to toggle notificationsEnabled and update Firestore.

Provide sign-out behavior and navigate back to login / main screens.

Collaborators:

Profile

FirebaseFirestore

MainActivity

ProfileViewModel

NavController

Class: EventViewModel

Responsibilities:

Convert remote URLs (event poster / QR code images) into Bitmap objects.

Expose a LiveData<Bitmap> (downloadedBitmap) observed by EventFragment.

Clear cached bitmap when new event is loaded or fragment changes.

Collaborators:

Event

EventFragment

FirebaseStorage

Picasso / image loading library

Class: ProfileViewModel

Responsibilities:

Expose a LiveData<List<Profile>> that can be used across fragments (e.g., to resolve organizer names).

Encapsulate Firestore profile fetching and caching logic.

Provide profiles to EventsFragment, EventFragment, EntrantInfoFragment, etc.

Collaborators:

Profile

FirebaseFirestore

EventsFragment

EventFragment

EntrantInfoFragment

ProfileFragment

Class: MyRecyclerViewAdapter (Events adapter)

Responsibilities:

Bind Event objects to a RecyclerView row in EventsFragment.

Display event title, location, date/time, and poster image.

Handle click events on a row and notify EventsFragment to navigate to EventFragment.

Collaborators:

Event

EventsFragment

EventViewModel (indirectly for images)

Class: ProfileAdapter

Responsibilities:

Bind Profile objects (entrants) to views in EntrantInfoFragment.

Show basic profile info (username, email/phone).

Provide UI buttons (e.g., remove) and callback to EntrantInfoFragment when organizer removes an entrant.

Collaborators:

Profile

Event

EntrantInfoFragment

Class: NotifAdapterS (entrant notifications adapter)

Responsibilities:

Bind NotificationJ objects to the entrant notifications RecyclerView in NotificationFragment.

Display notification title, body, and timestamp.

Forward click events on a notification to NotificationFragment to call openEvent.

Collaborators:

NotificationJ

NotificationFragment

Class: NotifAdapterJ (admin notifications adapter)

Responsibilities:

Bind NotificationJ objects to the admin notification list in AdminListFragment.

Resolve and display sender and recipient usernames based on profile IDs.

Help admins quickly inspect system-wide notifications.

Collaborators:

NotificationJ

Profile

AdminListFragment

FirebaseFirestore

---