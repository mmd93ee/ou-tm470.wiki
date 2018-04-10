Welcome to the ou-tm470 wiki!

# Heading 1
## Heading 2
### Heading 3

[link text](url)

* Bullet
  * Sub Bullet
1. Numbered Item
1. Sub Numbered Item

# Project Definition
## Problem Statement
When purchasing a second hand vehicle the Service History is often used as a measure of how well maintained a vehicle is assumed to be.  The current method of providing history is based upon placing stamps into a book that is then sold along with the car for the next owner to maintain.  The Service History in itself is a valuable guide to overall condition, or expectation of condition, when purchasing a used car.  A secondary check is currently possible through running a query against the DVLA database for MOT advisories, however this is not providing sufficient coverage for assessing condition.
The Service History is used as a differentiator against other vehicles of a similar age and millage it therefore attracts a price premium and the potential to be artificially completed to better warrant a vehicles condition.  
In order to validate a history is correct you are required to independently validate the following sources;
* Contact main dealers and check a vehicle was serviced and maintained in it’s earlier years, this is likely to be due to main dealer warranties only being valid if the vehicle is also main dealer serviced.
* Contact independent garages identified by the stamps in the booklet and see if they have a vehicle history.
* Reconcile the service history with the MOT database with DVLA to see if alignment exists in MOT and service events.

This approach is in-efficient taking both time and effort to locate organisations and potentially error prone as time progresses;
* A vehicle may not have had a main dealer service after it was purchased.
* Independent garages may not be able to be identified by their stamps.
* Independent garages may no longer be trading, however, they may have been effective at maintaining a vehicle.
* The quality of garages may be questionable, and no mechanism exists to suggest that a service is of equivalent quality across the industry.
* The steps undertaken at service time are not of sufficient depth to understand what has taken place.
* The MOT advisory list with DVLA can be circumvented if the faults are repaired prior to the MOT test, thereby artificially showing that a car has had no historic incidents or faults.

## Project Goals
The primary goal of this project is to prove that a number of disconnected and unrelated organisations (apart from having similar service models) can contribute to an immutable record of service history against a vehicle that is durable over the life of the vehicle.
Additionally the quality of work needs to be assured through a recognised means of creating a hierarchy between manufacturer, main dealer and authorised dealerships and specialists.
As part of this project I will also produce a data model and identify key data attributes that will be required in order to provide a consistent and reliable method of identifying vehicles, activities and organisations.

# Requirements Management
The project is broken into tasks that relate to personas as below, with each task being developed within a sprint.

[PERSONAS](personas.md) ---> [USER STORIES](stories.md) ---> [TASKS](tasks.md) ---> [SPRINT PLAN](sprints.md)

## PERSONAS ([personas.md](personas.md))
Definition of the broad stakeholder groups / identities within the boundary of the system.

## USER STORIES ([stories.md](stories.md))
High level explanation of a user experience or requirement in the context of the system user.

## TASKS ([tasks.md](tasks.md))
Each story is broken into a set of tasks that need to be accomplished to deliver the overall story.

## SPRINT PLAN ([sprints.md](sprints.md))
Tasks are built into backlog that is then groomed and then placed into sprints to be executed as blocks of capability.
