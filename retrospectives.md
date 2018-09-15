# Retrospectives (Retros)
Retros' capture the work done within the sprint and lookup back upon what has worked well, what has not worked so well and what we can change for subsequent sprints.

## Sprint 1: Delivery of the Data Model
### End status
The data model was developed as a JSON Schema file.  The wider model with data fields is captured within the project wiki.

### What worked well
JSON Schema is a useful extension that can be used to validate input JSON data to make sure it is compliant prior to data processing.  The use of the wiki is proving invaluable and the github Kanban board is a simple and effective way of tracking work.

### What didn't work well and needs to Change
The data model is developed very early on.  Some of the less functional requirements are not yet known, such as how to relate identifiers to the data model.

## Sprint 2: Delivery of technology decisions for Blockchain, Web Server and Network Topology
### End status
The decision criteria to support design work have initially been made.
### What worked well
Deciding, or forcing the decision, on technology design early allowed some quick analysis of the likely solutions to be discounted.  The final Design Decisions document will be developed throughout the project but this is a good start.
### What didn't work well and needs to Change
I have a large gap in my understanding of Blockchain and languages that can be used to effectively build some of the 'wrapper' capabilities around it, such as Encryption and Web Servers.  I will need to increase my knowledge in the area of Go programming.

## Sprint 3: Education on Blockchain and language decisions.  Investigate organisational hierarchy.
### End status
I managed to work through the language choices for Blockchain based on the amount of material available for programming blockchain and API servers within a single language construct.  I want to avoid using different technologies for different 'layers' in the design.  The easiest solution would be to build a web server (e.g. Apache) and to have the system output html files to be statically served.
### What worked well
A number of languages have abstractions of the TCP/IP streaming capabilities needed to dynamically provide an API endpoint.  The ability to shift content out from this Sprint as time ran out was useful.
### What didn't work well and needs to Change
The hierarchy has not been possible to complete and will move to SPRINT 5.

## Sprint 4: Build a prototype Blockchain
### End status
Prototype has been built using golang and a number of supporting libraries from third parties.  The prototype is available within the main OU-TM470 code base under 'Education\Go'
### What worked well
The use of a stepped through example worked well, particularly since it covers the key areas required in my solution.
### What didn't work well and needs to Change
The use of third party libraries removes the visibility into how the code works, in my version I would like to develop the web, JSON and other components directly.

## Sprint 5: Organisational Identity and openssl education
### End status
I have worked through how to construct a rootCA and create intermediate certificates that can be used to sign down-stream requests.  The use of certificates allows for specific entries within the Blockchain to be signed by the owning organisation.  This can be used to validate the authenticity of submissions.
### What worked well
OpenSSL has been around for a number of years and a large volume of reference material is available both on the openSSL website and also the internet more generally.  I created a shell script to run the builds to reduce the time it took to itterate through the configuration.
### What didn't work well and needs to Change
I under-estimated the time it takes to debug SSL.  Even though a wealth of documentation is available it relates to older versions, configuration that is different or deprecated features.  Due to complex configuration issues I have not managed to complete how the certificates work below the intermediate CA.

The errors in openSSL are complex to understand and a significant amount of time was lost chasing down resolution.  Future sprints to be less ambitous on output and to also appreciate that working an hour a day is not the same as a sustained 6-8 hr run at a problem.

## Sprint 6: Build final security environment for organisational validation.  First pass on Blockchain with data model.  Assess intermediate data repo. for user query.

### End status
This is a complex sprint ahead of TMA03 and I have needed to reduce the work within it to bring TMA03 forward.  The Blockchain package build has started, as has the web server and a mechanism for persisting data.

### What worked well
Using Go as the language you are both limited in what language construts you can use, however, the language is feature rich and many complex tasks in Java (The Open University language of choice) are much simplier in Go.

### What didn't work well and needs to Change
Assessment of the use of an intermediate database needs to be defered and may not be completed.  The subject of data queries against a blockchain is not well documented and requires investment in understanding performance and operational issues.

## Sprint 7: TMA03 and Data Model built out
### End status
TMA03 was successfully submitted and data model is in main package.
### What worked well
Using Sprints to plan work and Github to store the entire management log for the project, decisions, risks and other areas will work well for documenting progress and affirming the solution.
Investment in early stages on User Stories and logging Design Decisions has supported the state I am currently at.

The data model has had some areas collapsed into smaller strut's.  The fields that have a 'previous' and 'current' data construct are represented as an array, with the last index entry as the current value.
### What didn't work well and needs to Change
On reflection the TMA is duplicating the work I have already made available online under the project wiki and I could potentially have worked out a way of auto-generating project status and progress through parsing the wiki and project data from Github.

The data model is currently in the main package, ideally I would pull this out into an alternative package to aid reading of the main body.

## Sprint 8: Finish Blockchain Package and Assess Intermediate data repo.
### End status
Blockchain is still being worked through, so will carry into S9.  The need for intermediate data repositories has been identified and is required.
### What worked well
Assessing the need for intermediate storage as a decision point helped with focusing on core functional requirements.
### What didn't work well and needs to Change
The completion of Blockchain package is too broad and should have been split further to become an Epic.  The intermediate data stores are needed but are highly dependent on the queries being run against the chain since each repo. would ideally be tailored for the query type being performed.

I have hit an issue in how the package is arranged, within SCM the packages for data persistence, web server and blockchain are all within a single repository but this is not working when they are also dependencies between packages since 'go get' expects to see a .git file in the root of each package.

## Sprint 9: From S9: Build web interface to support User Stories.  Implement API into Blockchain (Data Handlers).
### End status
The API has been built into the package and I have created a human readable response if the API is hit at a point that does not have a web handler.

The User Interface has not been completed and will have to be completed if time permits.  I can simulate via the API data loading and data queries so do not lose ability to execute the activities against the blockchain but it is not a 'pretty' front end.
### What worked well
The combined package is easier to manage and maintain.  The build of the API has decoupled the need for a web interface to manage data input.  Go as a language is very concise and buidling a web handler is a simple task.
### What didn't work well and needs to Change
As part of building a data model for querying the blockchain the use a a map in Go means I introduced behaviour that is not 'thread safe'.  I have lost significant amounts of time in trying to get a means of locking the map while it is being updated in the event that two connections are made and update serviceevents at the same time.
