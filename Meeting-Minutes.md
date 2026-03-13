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

### Sprint Planning - Week 08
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


### Sprint Meeting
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
