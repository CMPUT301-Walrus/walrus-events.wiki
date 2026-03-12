# Entrant

**Description:** Represents a user who signs up for events via the lottery system.

| Responsibilities | Collaborators |
| :--- | :--- |
| Request deletion of own profile and personal data | `ProfileRepository` |
| Scan QR codes to view specific event details | `QRCodeService` |
| Join or leave an event's waitlist | `Event` |
| Accept or decline an invitation to register for an event | `Waitlist` |
| Manage personal information and device identification | `Profile` |
| Filter and view discoverable events | `EventRepository` |
| Opt-in or opt-out of system notifications | `NotificationSystem` |

# Organizer

**Description:** The entity responsible for creating and managing events.

| Responsibilities | Collaborators |
| :--- | :--- |
| Create, update, and publish events | `QRCodeService` |
| Set registration periods and waitlist capacity limits | `Event` |
| Trigger the sampling/lottery process | `LotteryEngine` |
| Draw replacement entrants if a selected invitee declines | `GeoLocationService` |
| View waitlist maps and manage geolocation rules | `Waitlist` |
| Cancel entrants and export final enrollment lists | `NotificationSystem` |
| Send manual notifications to entrants |  |

# Administrator

**Description:** The system moderator responsible for maintaining platform policies.

| Responsibilities | Collaborators |
| :--- | :--- |
| Browse and remove events | `Event` |
| Browse and remove user profiles or organizers | Profile` |
| Browse and remove inappropriate images (posters) | `ImageStorageService` |
| Review system logs for notifications sent by organizers | `NotificationSystem` |
|  | `EventRepository` |
|  | `ProfileRepository` |

# Event

**Description:** The core domain object representing a scheduled activity.

| Responsibilities | Collaborators |
| :--- | :--- |
| Store event details (name, time, poster, price, capacity) | `QRCodeService` |
| Manage the registration timeline (open/close dates) | `GeoLocationService` |
| Hold the unique promotional QR Code reference |  |
| Define geolocation requirements for joining the waitlist |  |

# Waitlist (Pooling System)

**Description:** Manages the collection of Entrants interested in a specific Event.

| Responsibilities | Collaborators |
| :--- | :--- |
| Maintain the list of all interested Entrants | `Entrant` |
| Track the status of Entrants (pending, invited, accepted, declined, cancelled) |  |
| Provide the total count of waitlisted Entrants |  |

# Lottery Engine

**Description:** The algorithmic core responsible for fairly selecting attendees.

| Responsibilities | Collaborators |
| :--- | :--- |
| Randomly sample a specified number of users from the waitlist | `Waitlist` |
| Trigger win/loss alerts when a draw is completed | `NotificationSystem` |

# Profile

**Description:** The data container holding a user's personal info and history.

| Responsibilities | Collaborators |
| :--- | :--- |
| Clear all personal data when a deletion is triggered | `Waitlist` |
| Store contact info (name, email, phone) | `Event` |
| Store device ID for passwordless authentication |  |
| Maintain a history of events registered for and their outcomes |  |

# Notification System

**Description:** The communication layer for dispatching alerts and updates.

| Responsibilities | Collaborators |
| :--- | :--- |
| Dispatch "Lottery Won" and "Lottery Lost" messages | `Entrant` |
| Deliver organizer broadcasts to waitlisted/selected entrants | `Organizer` |
| Maintain logs of sent messages for administrative auditing | `Administrator` |
|  | `LotteryEngine` |

# QR Code Service

**Description:** Utility service handling promotional QR codes.

| Responsibilities | Collaborators |
| :--- | :--- |
| Generate unique QR codes linking to specific event pages | `Event` |
| Decode scanned codes to fetch associated event data | `Entrant` |

# GeoLocation Service

**Description:** Utility service managing device location verification.

| Responsibilities | Collaborators |
| :--- | :--- |
| Capture an Entrant's device location upon joining a waitlist | `Entrant` |
| Validate an Entrant's location against Event requirements | `Event` |
| Plot Entrant origin points on a map for Organizers | `Organizer` |

# Profile Repository

**Description:** The database manager for user and organizer accounts.

| Responsibilities | Collaborators |
| :--- | :--- |
| Delete an Entrant's profile and all associated personal data completely | `Entrant` |
| Remove Organizer profiles that violate app policy (Admin action) | `Organizer` |
| Save, update, and fetch user profiles | `Profile` |
|  | `Administrator` |

# Event Repository

**Description:** The database manager responsible for the lifecycle of events.

| Responsibilities | Collaborators |
| :--- | :--- |
| Remove/Delete an event from the system entirely (Admin action) | `Event` |
| Save new events and fetch lists of discoverable events | `Administrator` |

# Image Storage Service

**Description:** The file manager responsible for handling uploaded media.

| Responsibilities | Collaborators |
| :--- | :--- |
| Remove/Delete inappropriate event poster images (Admin action) | `Event` |
| Store and retrieve uploaded event posters | `Organizer` |
|  | `Administrator` |