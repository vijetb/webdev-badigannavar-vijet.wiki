## Introduction ##
A techno treasure hunt for engineers. Often engineers learn and forget what they have studied. This application is going to test how best they can map the images to the concepts and guess them. 

The admin or any user is going to pay for the event. The application is going to setup the questions and event is created. The event organizer is going to share the event code to all the participants. The event starts at a specific time and the participants can login using the event code. As soon as the event starts, the questions appear and the participants have to guess them. Once they guess it correctly, they move to the next question. At last the one who answers all the questions in less time leads the leader board. 

The application is built as MEAN Stack. 

## Domain Objects ##
a. Users

b. Events

c. Questions

## Users & Responsibilities ##
a. Admin
    * View the statistics of the whole application(Dashboard)
    * Add/remove/modify users/question
    * Create/delete/update events
b. Organizer(can also be a participant)
    * can sign up for the event
    * can organize the event
c. Participant
    * Answer the questions
    * View the leader board
    * Rate the event

## Relations between the Users ##
+ Admin can manage all the users (1:*)
+ Event Organizer can be a participant
+ Event Organizer is associated with N participants (1:N)
+ Each participant is idempotent wrt to other participant

## Relations between Users and Domain objects ##
Admin
+ Admin can manage Questions (1:*)
+ Admin can manage Users (1:*)
+ Admin can manage Events (1:*)


Organizer:
- Organizer can create Event
- Organizer can share the Event
- Event is associated with Questions


Participant
- Participant is associated with Event
- Participant is associated with Questions

## Relationship between Domain Objects ##
a. Users are classified as Admin, Users

b. Event is associated with set of Questions

c. Each question belong to a category and contains solution

d. A user can belong to many Events

e. Each Event contains N users


## APIs ##
a. google images api

b. Pixabay (https://www.pixabay.com)

c. Pinterest(if possible)