@startuml
' ===== CLASS DEFINITIONS =====
class Profile {
  - name
  - email
  - userType
  + deleteAccount()
}
class Entrant {
  + joinWaitlist()
  + leaveWaitlist()
  + viewEvents()
}
class Organizer {
  + createEvent()
  + editEvent()
  + viewWaitlists()
}
class Administrator {
  + viewAllData()
  + removeContent()
}
class Event {
  - eventType
  - timeframe
  - maxSpots
  - location
  + registerEntrant()
  + closeRegistration()
}
class Waitlist {
  + addEntrant()
  + removeEntrant()
}
class WonList
class LostList
class CancelList
class Lottery {
  + selectWinners()
}
class NotifyUser {
  + sendNotification()
}
class NotifyLog {
  + recordNotification()
}
class EventList
class FilterEvent
class EventMap
class Location
class QRScanner
class Database

' ===== RELATIONSHIPS =====
Profile <|-- Entrant
Profile <|-- Organizer
Profile <|-- Administrator

Organizer "1" *-- "many" Event
Event "1" *-- "1" Waitlist
Waitlist "1" o-- "many" Entrant
Entrant "*" --> "*" Event : joins via Waitlist

Lottery "1" o-- "1" Waitlist
Lottery "1" o-- "1" WonList
Lottery "1" o-- "1" LostList

NotifyUser "1" --> "*" Entrant
NotifyLog "1" *-- "*" NotifyUser

Event "1" --> "1" Location
Organizer "1" --> "*" EventMap
EventMap "1" o-- "*" Location
FilterEvent <|-- EventList
QRScanner "1" --> "1" Event
Database "1" o-- "*" EventList
Database "1" o-- "*" Profile

CancelList "1" --> "*" Entrant
LostList "1" --> "*" Entrant
WonList "1" --> "*" Entrant
@enduml
