## Entrant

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