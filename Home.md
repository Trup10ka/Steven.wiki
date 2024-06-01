Welcome to the Steven wiki!

Here you can find anything regarding this project as far is the technical solution concerned.

- Introductions
- Server 
- Client
- Shared code

## General idea
One person from the group,  is chosen as the event organizer. 
Event organizer creates an event and creates place for people to join the event.

Each event has a name, date, time, and a list of people who are going to attend the event.
Each person has a name, email, and phone number and ID, which event organizer shares among the group.

The whole Event interface is supposed to be simple and easy to use.
When client opens the event, a page with a map and list of all members connected to that event will be shown.

Client then can send his current location via "I'm alive!" button, which will update his location on the map.
Client can request location of other members via "Are they alive?" button, to refresh the event page

## Kotlin multiplatform target
This is a Kotlin Multiplatform project targeting Web, Server.

* `/webApp` is for code that will be shared across your Compose Multiplatform applications.
  It contains several subfolders:
  - `commonMain` is for code that’s common for all targets.
  - Other folders are for Kotlin code that will be compiled for only the platform indicated in the folder name.
    For example, `jsMain` is folder for JavaScript.

* `/server` is for the Ktor server application.

* `/shared` is for the code that will be shared between all targets in the project.
  The most important subfolder is `commonMain`. If preferred, you can add code to the platform-specific folders here too.


Learn more about [Kotlin Multiplatform](https://www.jetbrains.com/help/kotlin-multiplatform-dev/get-started.html),