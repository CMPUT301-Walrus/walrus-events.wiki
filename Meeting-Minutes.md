[Meeting Minutes Google Doc](https://docs.google.com/document/d/1S1Bq-2EGHwRDlJ0EqncrJTqIuDGi0LkLtLFzCTppFOg/edit?usp=sharing)

## Lab 5 Meeting
**Acceptance Criteria** - detailed breakdown of what needs to be done for the part to be finished Story Points - estimated time taken Risk Level

Some of the examples are bad so ask TA first

**Recommend:** 1 person does CRC cards, 2 people do backlog, 3 people storyboard -also do storyboard first -for the storyboard you need to show all the interface of the whole project (a lot of work)

**Storyboard:** -don't need a separate one for everything -important to be accurate since this is going to be a reference for everyone -figma -later on if the interface changes just screenshot the updated one from the project -arrows need to come from buttons, not just anywhere on the screen

CRC (1P) Melvin Backlog (2P) Om Lucas Storyboard (3P) Lyra Neila Adrian

## Online Meeting 1 (Feb. 8)
[Project Description](https://ualberta-cmput301.github.io/projects/project_problem_descr.html)  
1. Storyboard  
+ Tentative deadline: Feb. 15 
+ Storyboard Responsibilities 
    + Adrian 
        * Pooling System and QR Code Scanning 
    * Neila 
        * Multi-User Interaction & Firebase Integration(?) 
        * different UI for entrants, organisers, and admin w/ special roles with each actor 
        * show the storing details of event details, attendee lists, real-time check in updates 
        * (Ask about the specific parts of the storyboard and check in what others will do) 
    * Lyra 
        * Image Upload and Geolocation verification Figure out UI styling

2. Backlog 
* Clarify if we make the backlog from the user stories in the website 
* Put the user stories in the projects tab for the repository 
* Create labels for story points and risk level

## Lab 6 Meeting
Storyboards 
* have an arrow from every button showing what they will lead to 
* have a description under every screen 
    * have relevant requirements for each description 
* have a text description for each arrow 
* screenshots for each view 

Backlog 
* Story points don’t need to be exact, just an estimate

## Online Meeting (Feb. 15)
[Figma Board](https://www.figma.com/board/NBKg5l4Vz4mRP2kAiaYhs6/CMPUT-301-walrus-Events-Storyboard?node-id=0-1&t=0AQ33tJozoC7HliS-1)  
Storyboards (Reorganization) 
* Admin - Lyra 
* User - Neila 
* Organizer - Adrian 
* **user stories** are the best reference for building the storyboard

[Organization Doc](https://docs.google.com/document/d/11hAImY317Xxgs-_nTds8Hv9NEm4zbhyF1pq6SxKC8ms/edit?pli=1&tab=t.0#heading=h.7e64ax94ccs1)  
Backlog 
* Admin - First half Lucas, Second half Om 
* User - Lucas 
* Organizer - Om

Discord server 🦭  
* rather than using a group chat, we can have different channels to discuss separate parts 
    + 4 voice and 4 text channels 
    * 3 for each group (storyboard, backlog, CRC) and a general chat

## Online Meeting (Feb. 19)
* Checked in for each part and person on progress on their parts 
* Briefly discussed storyboard design 
* Briefly discussed which user stories should be completed for the halfway checkpoint

## Online Meeting (Feb. 22)
* *Optional Idea:* Change the theme/walrus-logo depending on the category of event the organizer chooses 
* Notifs: discussed how we should send notifications (to whom, when, how) & how to handle declined invitations 
* Went over how we should handle entrants in terms of awaiting confirmation, confirmed, and declined invitations 
* Screenshots of Storyboards on the wiki

## In-Person Meeting (Feb. 24)
* Use Google API for maps and images - available on Google Suite 
* Set up branch protection (2 Admins) 
* Set up a CI 
* Organize the codebase (different folders, e.g., database, model, view, viewmodel, utility) 
* Have a single file that talks to the collection of events (single point of communication) 
* Test cases include both intent and unit tests (focus on main stories, e.g., nav-bar, joining events, etc.) 
    + 15 unit tests and UI tests each. 
* Update storyboards as needed (screenshot from running app is probably the easiest) 
* Don’t commit maps API Key or the Firebase key (Google Services .json) to GitHub Delegate someone to model class and someone else to DB class (communicate as they work) 
    + Once this is done, the workflow will be much more efficient

## Online Meeting (Mar. 1)
* Model class: 
    * **Classes:** Event (Adrian), WaitList (Melvin), LotteryEngine (Lucas) 
    * Handles in-app data-related services 
    * Should be able to retrieve and give data to the DB class 
* DB class: 
    * **Classes:** ProfileRepository, EventRepository (Neila), ImageStoreService (Om) 
    * Handles API date-related services 
    * Should be able to talk to off-app services to store/retrieve data 
* Set up Firebase XML Files (Lyra):
    * Set certain UI to invisible depending on what account is logged in 
        * Replace whitespace with the walrus logo :) 🦭 
    * **Priority files:** Main event view, waiting list, event creation 
* Planning to do #6 of wow factor list (accessibility mode) 
* Add labels in each backlog (Om) (Y/N for halfway checkpoint) 
    + Each backlog with the “Checkpoint” label is planned to be completed by the halfway checkpoint Organize codebase (Om): possible folders - database, model, view, viewmodel, utility 
* Set up CI (protect keys)? (Lucas) 
    * CI = continuous integration

## In-Person Meeting (Mar. 3) 
* If we have instances of classes, can we have them persist when switching activities? Is it recommended? Or should we create new instances for each activity?
    * Fetch data from DB as needed 
    * Use objects to interact with Firebase
    * Fetch objects to represent data pulled from the DB
* When do we initialize classes? 
    + Create them when we actually push to a DB
    + Use pre-existing retrievable/upload functions for Firebase then convert to objects native to our app
    + Use said methods on objects rather than the native Firebase document functions 
* Should have Model & Database folders - everything can be organized as desired
* Make sure to continuously update backlog status as user stories are worked on
* Backlogs: 
    * Increase risk level for certain stories (Join event -> med/high, draw replacement applicants -> high) 
        + Use Must, Should, Could rule
    * Add labels for each risk level
* CRC Cards:
    + If we list event as a collaborator, we don't need to list event as a collaborator for every class it is already collaborator with
* Storyboards: 
    + Add icons for nav-bar
    + Make notification in nav-bar
* Pop up bell icon that takes you to a notification inbox
    * Will be more advanced for Project Part IV
* Make generic filter for events (newest to oldest)
    + Focus energy for WOW factor rather than filter/search functionality
* Focus on getting a working product (basic and somewhat organized)
* If we make a wait list class, how should it be implemented
    + Should be referring to event or can access directly
    + Communicate between the event and lottery system directly
    + Without interactivity it will be just an array, try connecting it to other classes/functionality

* Commit message convention:
    * feat = feature
    * fix = fixed a bug
    * update = updated an existing feature
    * chore = created documentation or reorganized files
    * test = created tests

### Sprint Planning
* Om - flush out functionality of (part of) DB class
* Melvin - wait list functionality
* Lyra - XML files 
* Neila - Events DB
* Adrian - Event class, model class
* Lucas - Lottery system, (maybe) notif system


## Online Meeting (Mar. 8)
* Make a new team account (gmail, firebase)
* XML files - make all the screens (keep them empty for now)
* Start self-assigning tasks now (will manually assign people tasks during Lab meeting if needed)
* Add story point label in backlogs
* StoryBoard fix: entrants should see only the num of people, not all the entrants like the organizer
* Push the db classes to the dev branch
    * method get: returns a object from the model class
    * insert the id from event (connects with db)
        * image db already has a set get func
* Waitlist will be a handler
* Add buttons/listeners when we do the main activitiy
* Set up XML skeleton for now
* Planning to push everyone's respective branches onto develop before this weeks meeting
* Creating new branches for each feature, push onto develop branch afterwards
* By Tuesday have branches for the features we are adding (w no git issues)
    * push things to develop branch - check no conflict issues 


## In-Person Meeting (Mar. 10)
* Part 3 is mostly just completion of the deliverables
* Fixed a bug that was not letting event info to Firebase
* XML files sort so each event/section of the app has it's own file
* Should each role (Admin, User, Organizer) have different XML files?
    + Someone can be all three roles
    + Render the needed UI for each role, keep others hidden
    + Organizer e.g.: Have an event icon in the nav-bar, keep two separate tabs for personal events and other events
    + Have roles have their own page (kind of like "Student View" for teachers on Canvas)
* Maybe implement lottery into EventController class
* Maybe have User as a parent class and Admin/Organizer as child class
    + User class is the entry point that can branch into Admin/Organizer/Entrant(sign up for events)
    + Be careful to make sure classes don't even inherit something they don't need
* Tests:
    * Test (main) UI page: 10-15 in total, test main functionality
    * Tests should be working and pass
* Every class should have some sort of comment, the Model/Controller/View classes should have java docs
* Correct storyboards
* UI needs to be functional
    + Can be polished during part 4
* Labels aren't too important - make sure to update the backlogs are moved along the pipeline
* Set up a discord channel to notify people of PRs 


### Sprint Planning
**Done**
* Melvin - got entrant working for the most part, implemented wait list
* Om - implemented imageRepo & APIManager, set up Firebase (Gmail account), QR generator
* Adrian - event model class, connected that to eventRepo, added activity classes to test
* Neila - got the database class
* Lyra - XML skeleton/files
* Lucas - lottery implementation, added class to track status in lottery, updated UML diagram as app gets developed 

**Working on**
* Melvin - controller working entrant and wait list, how to store wait list, clean up code
* Om - Poster generator, integrate poster and qr into events
* Adrian - update model class to store images, event creation flow, editing event details
* Nelia - events, test database class, main page functionality
* Lyra - fix storyboard, get UI activities ready for testing
* Lucas - implementing notifications, testing



## Online Work Session (Mar. 11)
* Any class with an O in front is for organizer
* Create a separate repository for emails/notifications when a user opens/refreshes their inbox it will scan the repository and add an email update about their status if it's changed



## Online Work Session (Mar. 12)
* Just worked on Project Part 3 deliverables



## In-Person Meeting (Mar. 17)
* Work on consistency
    + Normal naming conventions (Camel- vs Snake-case and all caps for some variables)
    + Try standardizing back buttons (format the same across files)
    + Number different pages (e.g.: admin-01, admin-02), might help with referencing
* Add a collection for each event to hold comments
* Comments for the WOW factor is a different concept than the updated US
    + US is single comments, no replying to comments (i think)
* For filtering, filter using the description for keywords
* Prefer element (button) id over referencing it through text
* Utilize the fact that we don't have different profiles for each device, keep it that way
    + One device can't have more than 1 profile (uses device ID)
    + Conditionally render UI for different roles
    + Make it so that if a user tries to swap over to organizer there is a application or something that enables them to 
* WOW factor:
    + **Easy** Comments one will be easy, make it a tree like structure
    + Carousal should be easy too
    + *Confirm whether we need to all WOW factors*
* **Presentation on April 7**
    + Make sure everyone says something
    + No need for slides, just need to demo the app in real time
    + Address the audience & speak clearly
    + App shouldn't crash in the demo
    * Stay under the allotted time
    * Don't take too long for the setup 
    * 1 min for setup, 5 min for demo, 1 min for questions
    * Sell the app, make it look attractive during the presentation
    * Preload data: have events and stuff we want to use during the demo made beforehand
* For QR codes we should be able to scan within the app, avoid deep links
    + Follow article provided
* Add a nav-bar with profile, qrcode/scanning, event -> my events, homepage, searching (if there is no search bar at the top), a way to see what events youre involved in, events you're organizing
* Maybe add functionality to the walrus icon on main screen
* Add date validation (shouldn't be able to set dates in the past)
* Remove generate new QR code button
* Event super class, have two children (private & public) or have different databases or have a field that differentiates the event type
* Maybe don't need a separate wait list collect, make it an array instead IF it's useful
* Add a no image icon for if the poster is not wanted
    + Have the poster as the thumbnail for simplicity
    + Make it user can select a portion of the poster they want to set as the thumbnail
    + Don't need description on poster, can have it as just an image
* Admin should be straight forward, mostly just querying the events and managing them
* Wait list have one activity with one function that filters to the filter set (four status options at the top)
* Use Firebase's querying (probably more optimized) rather than using in app querying
    + Use getByStatus function we made
* Settings - make a toggle for Geolocation
* Invite co-organizers to events
* Use the profile to track an event, don't need the event tracking the owner (don't really need "ownerId")
    * Create a field with an array list that holds all events that are owned by that organizer
    + Would avoid having to iterate through *all* events to find which events the organizer owns
* **Focus on entrant and organizer, admin will be easier, save the maps and image for last (takes longer)**
* Ideally have a working project a week before the presentation date
* Maybe have a work marathon
* Process efficiency over space efficiency
    + Better to make data easier to access than to save on the amount of data stored
* Notifs
    + bell icon option:
    + have a collections of notifications that connected to the user id
    + button at the top right 


### Sprint Planning
**Done**
* Adrian - waiting list view, accepting invites, connecting lottery to organizer system, edit event details 
* Lucas - lottery system, join and organizer side of lottery, navigation from organizer/user to event details
* Lyra - XML files, UI for most of the activities
* Melvin - profile and wait list repos, entrant class, event history
* Neila - main screen, activities for some pages
* Om - Integrated QR and posters into app, added functionality on miscellaneous buttons, notification set up
* **Note:** functionality tests were done by individuals developing the specific feature, UI tests will be done later

**Working on**
* Adrian - split up waiting list for organizer (accept, cancel, decline), comments
* Lucas - update backlogs with new user stories, better feedback for lottery results
* Lyra - fixing phone screen size adjustment, keep working on XML files (buttons, nav-bar, etc.)
* Melvin - setting functionality, login pop-up, possibly refactor event history to run smoother
* Neila - filtering for events (new US)
* Om - fixing up notifications, fix QR code and poster



## In-Person Meeting (Mar. 24)
* Will get a good amount of progress on Thursday
* **Proposed deadline: April 4th**
* Set up another meeting/grind session
* No more changes/additions to the project will happen
* WOW factors (changes coming)
    + Comments: adding like functionality (probably the easiest)
    + Carousal: general UI function
* Geolocation
    + Use Google maps API
    + Android GMS location package
    + Change Manifest to allow location permissions
    + Fuse location provider client -> .gitcurrent (should give give the location)
    + Returns longitude and latitude, use that for filtering (in a certain radius)
    * Places API 
    + Gives locations that match the first 4 characters that match the name
* Polish UI
* Make sure there are required tests
* Implement co-organizers, try not to use for-loops for scanning
* Have JDocs for everything that is required 


### Sprint Planning
**Done**
* Adrian - make event list show who's been accepted/declined/rejected
* Lucas - N/A
* Lyra - working on converting linear layout to constrained layout
* Melvin - worked on setting functionality, login pop-up, possibly refactor event history to run smoother
* Neila - N/A
* Om - Working on QR code remake, fixed minor bugs

**Working on**
* Adrian - work on comments (thread comments)
* Lucas - N/A
* Lyra - Finish converting linear to constrained, polish UI
* Melvin - continuing previous tasks
* Neila - N/A
* Om - Complete QR code/poster implementation, integrate proper notifications



## In-Person Meeting (Mar. 31)
* Everyone makes their own utility/unit tests
* Create a separate databases for public and private events
* Create a separate db for notifications, each instance should store entrantId, 
* Inbox button will be on the bottom bar
* Put a random event button in the middle of the home screen
* Prioritize UML, comments, code, leave testing for last if need be
* Presentation:
    + Don't go over time, time it ourselves (will lose marks for going over)
    + Prof/TA/student will ask at least one question
    + Have a pre-defined order of things we want to show
    + *Try to sell the app*
    + Rehearse beforehand
    + Have emulator and everything going beforehand, make it easy to set up
    + Have one laptop running two emulators
        + One entrant account
        + One Admin/Organizer 
    + Show only thing's we know will work regardless
* Make sure to update story boards
    + use screen shots and arrows for quick updates
* Make sure to have a full UML
    + Prioritize having all classes on the diagram over accuracy
* Event has a comment document, each document will hold all comments, organize/attribute for each comment (like notifications?)
    + Add icons for buttons on comments (instead of word buttons)
* Have each profile hold a collection of notifs, when organizer sends notifs just dump them into the correct collection
    + Query for notifications for given device id, load collection for notifs for that profile
* Maps/Geolocation:
    + Create event -> toggle geolocation -> if on, add extra field to store locations
        * When a user joins event, check toggle, if true, push location of entrant to field
        * Render map icon conditionally if event has geolocation on, iterate through field for all entrants and mark them on the event
    + *Conditional*:Remove conditional check if maps must be implemented for all events regardless of geolocation being active or not
    + Make a map and track entrants regardless of toggle settings, restrict if geolocation is toggled on
    + GMS Android, getLocation, deconstruct return value, add marker function
    + API in local.properties (**MAKE SURE TO PUT IT IN GITIGNORE**)
    + *OPTIONAL*: allow a setting for set radius for location -> restrict entrant sign up if they are in the radius
* Have a complete code base by the end of Friday
* Clear database after we're done, test and demo on a fresh db
* Every file needs an intro comment
* Add a couple more tests for new components
* **Make sure to have cascade deletion (if a parent is deleted then all children should be removed)**
* Have posters (and optionally profile pictures)
* New Discord channel for UI bugs/fixes
* If admin removes an entrant/organizer profile then the other profile shouldn't be removed
    + If an organizer is removed, their events should be removed
* If an entrant deleted their profile, remove device ID, instances of their profile in events (everything related to that entrant)
    + Keep organizer/admin profile for that device ID
* **Remove login functionality, don't have passwords for users**
* **Profile pictures aren't required**, use name/initials instead
* One device id for one account
* Browse profiles/other things:
    + Load all profiles, render available info for profile, renders buttons for each functionality that is permitted under the profile type (user, organizer, admin)
    + Use flags to check permissions


### Sprint Planning
**Done**
* Adrian - comments functionality
* Lucas - assisted on other features for team members
* Lyra - ensuring XML files are there and have the features set up, adapting walrus icon
* Melvin - settings for events, login
* Neila - worked on filter for events, keywords, search bar feature
* Om - QR code scanner, worked on notifications, started geolocation

**Working on**
* Adrian - (most) organizer backlogs, improve on comments, private/public events, CSV exporting
* Lucas -  UML diagram for all classes for the app
* Lyra - re-work backlogs to be more readable, switching back buttons to icons, general UI polish
* Melvin - leaving wait list if entrant is not selected placeholder info for profiles and have proper info, integrate profiles into system, flush out main activity functionality
* Neila - admin, (maybe) UI tests, poster images customization
* Om -  geolocation, maps, notifications