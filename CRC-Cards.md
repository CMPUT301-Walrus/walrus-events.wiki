# CRC Card: Entrant

**Description:** Represents a user who signs up for events via the lottery system.

| Responsibilities | Collaborators |
| :--- | :--- |
| Request deletion of own profile and personal data | `ProfileRepository` |
| Scan QR codes to view specific event details | `QRCodeService`, `Event` |
| Join or leave an event's waitlist | `Waitlist`, `Event` |
| Accept or decline an invitation to register for an event | `Waitlist` |
| Manage personal information and device identification | `Profile` |
| Filter and view discoverable events | `EventRepository` |
| Opt-in or opt-out of system notifications | `NotificationSystem` |

# CRC Card: Organizer

**Description:** The entity responsible for creating and managing events.

| Responsibilities | Collaborators |
| :--- | :--- |
| Create, update, and publish events | `Event`, `QRCodeService` |
| Set registration periods and waitlist capacity limits | `Event`, `Waitlist` |
| Trigger the sampling/lottery process | `LotteryEngine`, `Waitlist` |
| Draw replacement entrants if a selected invitee declines | `LotteryEngine`, `Waitlist` |
| View waitlist maps and manage geolocation rules | `GeoLocationService` |
| Cancel entrants and export final enrollment lists | `Waitlist` |
| Send manual notifications to entrants | `NotificationSystem` |

# CRC Card: Administrator

**Description:** The system moderator responsible for maintaining platform policies.

| Responsibilities | Collaborators |
| :--- | :--- |
| Browse and remove events | `EventRepository`, `Event` |
| Browse and remove user profiles or organizers | `ProfileRepository`, `Profile` |
| Browse and remove inappropriate images (posters) | `ImageStorageService`, `Event` |
| Review system logs for notifications sent by organizers | `NotificationSystem` |

# CRC Card: Event

**Description:** The core domain object representing a scheduled activity.

| Responsibilities | Collaborators |
| :--- | :--- |
| Store event details (name, time, poster, price, capacity) | None |
| Manage the registration timeline (open/close dates) | None |
| Hold the unique promotional QR Code reference | `QRCodeService` |
| Define geolocation requirements for joining the waitlist | `GeoLocationService` |

# CRC Card: Waitlist (Pooling System)

**Description:** Manages the collection of Entrants interested in a specific Event.

| Responsibilities | Collaborators |
| :--- | :--- |
| Maintain the list of all interested Entrants | `Entrant` |
| Track the status of Entrants (pending, invited, accepted, declined, cancelled) | `Entrant` |
| Provide the total count of waitlisted Entrants | None |

# CRC Card: Lottery Engine

**Description:** The algorithmic core responsible for fairly selecting attendees.

| Responsibilities | Collaborators |
| :--- | :--- |
| Randomly sample a specified number of users from the waitlist | `Waitlist` |
| Guarantee fairness based on established criteria | None |
| Trigger win/loss alerts when a draw is completed | `NotificationSystem` |

# CRC Card: Profile

**Description:** The data container holding a user's personal info and history.

| Responsibilities | Collaborators |
| :--- | :--- |
| Clear all personal data when a deletion is triggered | None |
| Store contact info (name, email, phone) | None |
| Store device ID for passwordless authentication | None |
| Maintain a history of events registered for and their outcomes | `Waitlist`, `Event` |

# CRC Card: Notification System

**Description:** The communication layer for dispatching alerts and updates.

| Responsibilities | Collaborators |
| :--- | :--- |
| Dispatch "Lottery Won" and "Lottery Lost" messages | `Entrant`, `LotteryEngine` |
| Deliver organizer broadcasts to waitlisted/selected entrants | `Organizer`, `Entrant` |
| Maintain logs of sent messages for administrative auditing | `Administrator` |

# CRC Card: QR Code Service

**Description:** Utility service handling promotional QR codes.

| Responsibilities | Collaborators |
| :--- | :--- |
| Generate unique QR codes linking to specific event pages | `Event` |
| Decode scanned codes to fetch associated event data | `Entrant`, `Event` |

# CRC Card: GeoLocation Service

**Description:** Utility service managing device location verification.

| Responsibilities | Collaborators |
| :--- | :--- |
| Capture an Entrant's device location upon joining a waitlist | `Entrant` |
| Validate an Entrant's location against Event requirements | `Event` |
| Plot Entrant origin points on a map for Organizers | `Organizer` |

# CRC Card: Profile Repository

**Description:** The database manager for user and organizer accounts.

| Responsibilities | Collaborators |
| :--- | :--- |
| Delete an Entrant's profile and all associated personal data completely | `Profile`, `Entrant` |
| Remove Organizer profiles that violate app policy (Admin action) | `Organizer`, `Administrator` |
| Save, update, and fetch user profiles | `Profile` |

# CRC Card: Event Repository

**Description:** The database manager responsible for the lifecycle of events.

| Responsibilities | Collaborators |
| :--- | :--- |
| Remove/Delete an event from the system entirely (Admin action) | `Event`, `Administrator` |
| Save new events and fetch lists of discoverable events | `Event` |

# CRC Card: Image Storage Service

**Description:** The file manager responsible for handling uploaded media.

| Responsibilities | Collaborators |
| :--- | :--- |
| Remove/Delete inappropriate event poster images (Admin action) | `Event`, `Administrator` |
| Store and retrieve uploaded event posters | `Event`, `Organizer` |