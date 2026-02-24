## User (Parent)
| Responsibilities | Collaborators |
|---|---|
|Stores common User information (device ID, name, email, phone number)| Entrant, Organizer, Admin, UserRepository |
|Functionality to create, delete, or update user profile| Entrant, Organizer, Admin, UserRepository |
|Provides identity when performing any public action in the app| Entrant, Organizer, Admin, UserRepository |

### Organizer (Child of User)
| Responsibilities | Collaborators |
|---|---|
| Creating new events with configurable settings (date, time, title, waitlist size, geolocation, period)| Event, Waitlist, EventRepository |
| View entrants in waiting list and where they joined from (if using geolocation)| Event, Waitlist, GeoMap, EventRepository |
| Run lotteries and select winners, drawing additional winner(s) if pervious winner(s) decline | Waitlist, Lottery, Event, Invitation, EventRepository |
| Send notifications to chosen entrants, waitlisted entrants, selected entrants, or cancelled entrants | Notification, Waitlist, Invitation, Event, EventRepository |
| View final list of entrants & cancelled entrants | Event, Invitation, EventRepository |
| Export final enrolled entrant list in CSV format | Event, Invitation, EventRepository |

### Admin (Child of User)
| Responsibilities | Collaborators |
|---|---|
| Browse and remove events | Event, EventRepository |
| Browse and remove profiles | User, Entrant, Organizer, UserRepository |
| Browse and remove images/posters | Event, EventPoster, EventRepository |
| Remove organizers who violate policy | User, Organizer, UserRepository |
| Review logs of notifications sent to entrants by organizers| NotificationLog, Notification, Organizer |

### Entrant (Child of User)
| Responsibilities | Collaborators |
|---|---|
| Join/leave an event waitlist (if eligible) | Event, Waitlist, HistoryRepository, EventRepository |
| View available events and event details | Event, QRCode, EventPoster, EventRepository |
| Accept or decline an invitation when selected | Invitation, Event, Waitlist, HistoryRepository, EventRepository |
| Provide optional geolocation when joining a waitlist if required by the event | Waitlist, Event, GeoMap, HistoryRepository |

### Event
| Responsibilities | Collaborators |
|---|---|
| Stores event details and organizer ownership | Organizer, EventPoster, EventRepository |
| Stores registration period and event constraints/settings | Waitlist, EventRepository |
| Associates QR code and poster with the event | QRCode, EventPoster, EventRepository |
| Tracks waitlist and invitation/enrollment records | Waitlist, Invitation, EventRepository |

### EventRepository (Firebase)
| Responsibilities | Collaborators |
|---|---|
| Adds event data to Firebase | FirebaseConnector |
| Reads event data from Firebase | FirebaseConnector |
| Writes waitlist/enrollment/cancellation/pending list updates to Firebase | FirebaseConnector |
| Fetches entrant history/status for events | FirebaseConnector |

### UserRepository (Firebase)
| Responsibilities | Collaborators |
|---|---|
| Reads profile data from Firebase | FirebaseConnector |
| Writes profile data to Firebase | FirebaseConnector |
| Deletes profile data from Firebase | FirebaseConnector |

### HistoryRepository (Firebase)
| Responsibilities | Collaborators |
|---|---|
| Fetches entrant event history/status records from Firebase | FirebaseConnector |
| Maps stored records into display friendly history items | FirebaseConnector |
| Deletes entrant history when profile is deleted (if required) | FirebaseConnector |

### FirebaseConnector
| Responsibilities | Collaborators |
|---|---|
| Connects to Firebase Firestore and provides collection/document references | EventRepository, UserRepository, HistoryRepository, FirebaseFirestore |
| Executes Firestore read operations used by repositories | EventRepository, UserRepository, HistoryRepository, FirebaseFirestore |
| Executes Firestore write/update/delete operations used by repositories | EventRepository, UserRepository, HistoryRepository, FirebaseFirestore |
| Centralizes Firebase configuration so repository code stays consistent | EventRepository, UserRepository, HistoryRepository, FirebaseFirestore |

### EventPoster
| Responsibilities | Collaborators |
|---|---|
| Stores poster/image data associated with an event (image reference/URL/path) | Event, Admin |
| Associates a poster with a specific event | Event, Organizer |
| Supports uploading/replacing/removing a poster for an event | Organizer, Admin, Event |
| Provides poster/image information for event display within the app | Event, Entrant |

### Invitation
| Responsibilities | Collaborators |
|---|---|
| Stores entrant status for an event (selected, not selected, accepted, declined, cancelled, enrolled) | Entrant, Event, HistoryRepository, EventRepository |
| Supports accept/decline/cancel transitions | Entrant, Organizer, HistoryRepository, EventRepository |
| Provides final enrolled/cancelled lists | Organizer, Admin, EventRepository, HistoryRepository |
| Ability to download list of enrolled entrants as a CSV | Entrant, Event, EventRepository, HistoryRepository |

### Waitlist
| Responsibilities | Collaborators |
|---|---|
| Associate and maintain list of entrants for an event | Event, Entrant |
| Add/Remove entrant from waitlist | Event, Entrant |
| Stores waitlist join metadata (join time, geolocation) | Entrant, Event |
| Provides the pool of eligible entrants for lottery selection/replacement draws | Lottery, Invitation, Event |

### Notification 
| Responsibilities | Collaborators |
|---|---|
| Represents a notification sent in the app | Entrant, Organizer, Event | 
| Supports notification delivery rules based on entrant preferences | Entrant |
| Stores notification information needed for auditing/logging | NotificationLog, Organizer, Entrant, Event |

### Lottery
| Responsibilities | Collaborators |
|---|---|
| Randomly select a specific number of entrants for an event | Waitlist, Event, Organizer |
| Notify entrants on whether they "win" or "lose" the lottery | Notification |
| Supports replacement selection when a selected entrant declines/cancels | Waitlist, Invitation, Entrant |
| Records/maintains the result of a draw for the event | Event, Invitation |
| Provides draw results for organizer actions and notifications | Organizer, Notification, Invitation |

### NotificationLog
| Responsibilities | Collaborators |
|---|---|
| Records notification activity sent to entrants (who sent it, who received it, when, and for which event) | Notification, Organizer, Entrant, Event |
| Stores notification type/category for audit and review (e.g., winner, loser, broadcast, cancellation) | Notification |
| Provides a reviewable history of notifications for admins | Admin |

### GeoMap
| Responsibilities | Collaborators |
|---|---|
| Stores location information for where an entrant joined a waitlist from | Entrant, Waitlist |
| Provides mapped/location view data for organizers to review entrant join locations | Organizer, Event, Waitlist |
| Associates location records with a specific event and entrant join action | Event, Entrant, Waitlist |

### QRCode
| Responsibilities | Collaborators |
|---|---|
| Stores/generates a unique QR code for an event | Event, Organizer |
| Links a QR code to the corresponding event details within the app | Event |
| Supports QR-based entry into the event sign-up/view flow | Entrant, Event |

### QRCodeScanner
| Responsibilities | Collaborators |
|---|---|
| Opens camera to scan QR code | ZXing library |
| Decode QR code content | ZXing library |
| Navigate to event details screen | EventRepository |