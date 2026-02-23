## User (Parent)
| Responsibilities | Collaborators |
|---|---|
|Stores common User information (device ID, name, email, phone number)| Entrant, Organizer, Administrator |
|Functionality to create, delete, or update user profile| Entrant, Organizer, Administrator |
|Provides identity when performing any public action in the app| Entrant, Organizer, Administrator |

## Entrant (Child of User)

### EventDetailsActivity
| Responsibilities | Collaborators |
|---|---|
| Displays event information (name, description, location, dates, capacity) | EventRepository |
| Shows **Join Waiting List** button only when registration is open and user is eligible | RegistrationValidator |
| On join, requests WaitingListController to add entrant to event waiting list | WaitingListController |
| Updates UI state after join (disable/hide button, refresh counts)| WaitingListController |
| Shows success/error message after join attempt | WaitingListController |

### WaitingListController
| Responsibilities | Collaborators |
|---|---|
| Validates join rules (registration window, capacity, duplicates) | RegistrationValidator |
| Adds/removes entrant from event waiting list in Firebase | EventRepository |
| Prevents duplicate joins for same event + same entrant | RegistrationValidator, EventRepository |
| Updates UI state after join/leave | EventDetailsActivity, MyWaitlistsActivity |

### EventRepository (Firebase)
| Responsibilities | Collaborators |
|---|---|
| Reads event data from Firebase | FirebaseConnector |
| Writes waiting list updates to Firebase | FirebaseConnector |
| Fetches entrant history/status for events | FirebaseConnector |

### MyWaitlistsActivity
| Responsibilities | Collaborators |
|---|---|
| Displays list of events the entrant has joined (“My Waitlists”) | EventRepository |
| Provides Leave/Withdraw action for a selected event | WaitingListController |
| On leave, requests WaitingListController to remove entrant from the event waiting list | WaitingListController |
| Updates UI after leave (removes event, refreshes list/count) | WaitingListController |
| Shows success/error message after leave attempt | WaitingListController |

### EventsListActivity
| Responsibilities | Collaborators |
|---|---|
| Displays a list of events available to join | EventRepository |
| Supports selecting an event to open EventDetailsActivity | EventDetailsActivity |
| Displays current filters (interests/availability) applied to the list | FilterController |
| Refreshes the list when filters change | FilterController, EventRepository |
| Shows empty state when no events match | EventRepository |

### FilterController
| Responsibilities | Collaborators |
|---|---|
| Stores entrant filter choices (interests & availability) | UserRepository |
| Applies filter criteria to the event list query/results | EventRepository |
| Provides “Apply” and “Clear” filter actions | EventsListActivity |
| Ensures filters are valid (e.g., availability range makes sense) | RegistrationValidator |

### ProfileActivity
| Responsibilities | Collaborators |
|---|---|
| Displays entrant profile info (name, email, optional phone) | UserRepository |
| Navigates to EditProfileActivity to update profile fields | EditProfileActivity |
| Provides Delete Profile action with confirmation | ProfileController |
| Refreshes displayed profile after edits | UserRepository |
| Shows success/error messages for profile actions | ProfileController |

### EditProfileActivity
| Responsibilities | Collaborators |
|---|---|
| Accepts profile inputs/edits (name, email, optional phone) | ProfileController |
| Validates inputs before saving | ProfileValidator |
| Submits profile changes to ProfileController | ProfileController |
| Shows success/error feedback and returns to ProfileActivity | ProfileController |

### HistoryActivity
| Responsibilities | Collaborators |
|---|---|
| Displays entrant’s event history list | HistoryRepository |
| Shows a status per event (waitlisted, etc) | HistoryRepository |
| Sorts history in a consistent order (e.g., most recent first) | HistoryRepository |

### ProfileController
| Responsibilities | Collaborators |
|---|---|
| Creates initial profile if missing when user first enters profile flow | UserRepository |
| Updates entrant profile fields in Firebase | UserRepository |
| Validates profile edits using ProfileValidator | ProfileValidator |
| Deletes entrant profile after confirmation | UserRepository |

### UserRepository (Firebase)
| Responsibilities | Collaborators |
|---|---|
| Reads entrant profile data from Firebase | FirebaseConnector |
| Writes entrant profile data to Firebase | FirebaseConnector |
| Updates entrant interests for filtering  | FirebaseConnector |
| Deletes entrant profile data from Firebase | FirebaseConnector |

### HistoryRepository (Firebase)
| Responsibilities | Collaborators |
|---|---|
| Fetches entrant event history/status records from Firebase | FirebaseConnector |
| Maps stored records into display friendly history items | FirebaseConnector |
| Deletes entrant history when profile is deleted (if required) | FirebaseConnector |

### ProfileValidator
| Responsibilities | Collaborators |
|---|---|
| Validates required fields (name, email) | EditProfileActivity |
| Validates email format and optional phone format | EditProfileActivity |
| Returns validation errors for UI display | ProfileController |

### RegistrationValidator
| Responsibilities | Collaborators |
|---|---|
| Validates whether the current date/time is within an event’s registration window | EventRepository |
| Validates that the entrant is eligible to join (not already joined) | EventRepository |
| Validates capacity rules (signup capacity) | EventRepository |
| Returns clear allow/deny results for UI/controller messaging | WaitingListController, EventDetailsActivity |

### FirebaseConnector
| Responsibilities | Collaborators |
|---|---|
| Connects to Firebase Firestore and provides collection/document references | EventRepository, UserRepository, HistoryRepository |
| Executes Firestore read operations used by repositories | EventRepository, UserRepository, HistoryRepository |
| Executes Firestore write/update/delete operations used by repositories | EventRepository, UserRepository, HistoryRepository |
| Centralizes Firebase configuration so repository code stays consistent | EventRepository, UserRepository, HistoryRepository |

### Organizer (Child of User)
| Responsibilities | Collaborators |
|---|---|
| Creating new events with configurable settings (date, time, title, waitlist size, geolocation, period)| Event, Waitlist |
| View entrants in waiting list and where they joined from (if using geolocation)| Event, Waitlist |
| Run lotteries and select winners, drawing additional winner(s) if pervious winner(s) decline | Waitlist, Lottery, Event, Invitation |
| Send notifications to chosen entrants, waitlisted entrants, selected entrants, or cancelled entrants | Notification, Invitation, Event |
| View final list of entrants & cancelled entrants | Event, Invitation |
| Export final enrolled entrant list in CSV format | Event, Invitation |

### Admin (Child of User)
| Responsibilities | Collaborators |
|---|---|
| Browse and remove events | Event |
| Browse and remove profiles | User, Entrant, Organizer |
| Browse and remove images/posters | Event, EventPoster |
| Remove organizers who violate policy | User, Organizer |
| Review logs of notifications sent to entrants by organizers| NotificationLog, Notification, Organizer |

### Event
| Responsibilities | Collaborators |
|---|---|
| Stores event details and organizer ownership | Organizer, EventPoster |
| Stores registration period and event constraints/settings | Waitlist |
| Associates QR code and poster with the event | QRCode, Eventposter |
| Tracks waitlist and invitation/enrollment records | Waitlist, Invitiation |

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
| Stores entrant status for an event (selected, not selected, accepted, declined, cancelled, enrolled) | Entrant, Event |
| Supports accept/decline/cancel transitions | Entrant, Organizer |
| Provides final enrolled/cancelled lists | Organizer, Admin |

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
| Provides a reviewable history of notifications for administrators | Administrator |


