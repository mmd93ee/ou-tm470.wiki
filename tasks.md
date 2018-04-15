# Tasks and Use Cases
The Stories identified as part of the Persona requirements into an overall system will form the basis of future packages of work.  Each Story has a corresponding functional or non-functional activity to be perfromed as part of the system build.  The combination of Tasks and Use Cases allows for the Story to be realised through assigning Use-Cases to be realised and Tasks to be performed;

## Use Cases
Use Cases identified against User Stories.

![use cases](images/use_cases.png?raw=true)

### CREATE RECORDS
**Add Service Entries**
Through a web interface create service record entries.  The record entries need to be queued for approval into the ledger.

**Approve Service Entries**
Following creation of an event by a garage the end user needs to approve the release of the data onto the ledger.  This may be via a message pub/sub model or natively within the ledger to flag approved and non-approved entries depending on technical capabilities.

### SEARCH FOR VEHICLE RECORDS
Provide a web interface for searching for vehicle record data.  This is dependent on the blockchain native ability for record searching and specific search criteria.

### ACCREDITATION OF ORGANISATIONS
Model to represent an approval network based on technical and manufacturer accreditation.

**Approve Organisation**
Create and approve a sub-organisation.

**Revoke Organisation**
Revoke accreditation.

### ADMINISTRATE SYSTEM
Administration of required CRUD activities without violation of principles of immutable data.  For example, records cannot be removed from the Blockchain once they are added.
**Add Garage to System**
Ability to add an organisation.

**Rename Garage Details**
It should be possible to update information for a location or a garage and other data attributes (identified in the data model).

**Add Vehicle to System**
Any vehicle should be able to be added.  It will not exist on the Blockchain until an event is created to represent it.

**Correct Errors in Data Model**
The data model may contain errors, the ability should exist to correct these without requiring mutable ledgers.

## Tasks
**Identify a web server platform and user interface**
This is not a core component of the system proof of concept so will be a simplified technology capability with the use of (potentially) stubs to represent non-core features.

**Blockchain Platform Choice**
Decide on Blockchain platform (public / private) and key use-cases outside of immutable ledger capability such as requirements for smart contracts and permissioned systems.

**Mechanism for Key Management**
It is likely that public key management is the only way to work through accreditation of organisations and as such identify a mechanism early to implement, even if this is just as a test / proof of concept at thsi stage.

**Design a network topology**
Garages need access to submit records.  This will require a network or connectivity between garages to be established.  The network will need to use already established connectivity, likely to be the internet, to reduce investment costs within smaller premises.

**Build email as a workflow tool for the validation step before adding entries to the blockchain**
When work is carried out on a vehicle then the garage needs to submit the work to the system, however, the actual ledger cannot be updated until the work is confirmed.  This is likely to be accomplished via a message queue between the system and the owner.

**Provide an interface to check records against vehicles**
Owners and Buyers both need the ability to search for a vehicle and review the entries within the database.  An interface needs to be built that can query the  blockchain based upon vehicle attributes.

**Data model to identify different work types**
The Data m Model needs to include a classification of work activities.  THis allows for work to be assessed against the age and condition of the vehicle.

**Build a hierarchy of garages using cryptrography to sign organisational keys**
Garages and work locations need to be inter-related and validated by parent organisations.  A garage for a marque needs to be flagged as such through a reliable validation step.  Tasks is to create a key heirarchy to allow for signing of work and trust between organisations.  Preference is to use public key cryptogaphy, however, depending on the blockchain solution it may be possible to provide a level of authenticity of organisations within the blockchain natively.

**Include organisational attributes within the Data Model**
Data Model needs to include both the organsiation and some means of identifying heiarchy or association to quality standards.

**System for recording work needs to be integrated within existing IT system estates**
The user interface for work submission needs to be web based to minimise the requirements for installing software, requiring specialist garage IT equipment or maintenance on remote locations.

**Blockchain platform used for data and service ledger**
A blockchain provides immutable records and stores them in chronological order, this means that the order of events cannot be retrospectively applied.  The blockchain will show, over time, all events occurring to all vehicles.

**A mechanism is needed for partial record matching of vehicles**
When buying a vehicle the data I have access to is limited, typically only the number-plate.  I need to be able to search on partial data matches for record data.

**The User Interface needs to have a number of search and data lookups**
Data on the user interface needs to be searchable for dealers as well as vehicles.

**Some garages are not part of dealer networks**
The hierarchy of organisations needs to cater for not only manufacturers but authorised agents for aftermarket modifications, such as exhaust, tuning, handling and performance organisations.

**Main Dealers and Higher Level organisations need to validate lower levels**
Organisations need to self regulate who is considered a quality organisation.  This is likely to be implemented either in the blockchain itself depending on the platform or will require a public key cryptography solution to provide key management and signing to validate organisations.

**Blockchain needs to provide specific reporting data sets or integration**
Events within the blockchain need to be made available via an event driven design pattern or data sets need to be provided that identify vehicles and activities.  Depending on the overall solution design this will be either a pub/sub pattern or a data extract requirement that will drive the Data Model.
