# Database Platform
In order to support immutability of the data and an enduring history / transaction timeline the database layer will be provided through blockchain.

# Blockchain Consensus
The Owner will provide an email address at the point of work being completed and will use it to validate if the work completed as identified by the garage and that the owner wishes the entry to be added to the ledger.

# Blockchain
The payload specific to the data model will be formed from JSON entries against higher level block level attributes.  This will allow the lower level detail (e.g. vehicle identifiers such as adding digital identifiers in future) does not require a fundamental change to the object model within the blockchain itself.

To be added as FURTHER ACTIVITY is the understanding of how data queries against a blockchain work, for example, if you need to view 'all vehicles associated with organisation X' then the computational cost to inspect each block may be too great.  Solution needed that preserves data integrity.

The 'COLOUR' attribute will be a slice (array) with Index 0 used as current colour.  This avoids logic around moving a colour value from a field called 'current' to a field called 'previous'.

Require an offline list of VEHICLES, GARAGES, EVENTTYPES to then add into chain.

To support data lookups will require out of chain data lookups based on query type.

Garage struct is collapsed to not have a seperate type for the owner and the ownerID to support brevity of the program.

The hash in the block is created from the v5c number, time, previous hash and blockid

# Blockchain Private or Public
I will use a private blockchain, i.e. the Blockchain has a permission mechanism that controls access to blocks, assets and data.  

I will assume that participants in the blockchain are contained within the industry and will likely be hosted on a private network with ingress for public data queries.

I will not be designing a Blockchain that is public, whereby the community owns the consensus algorithm and trust is based on > 66% consensus on the network.  The primary goal is to provide digital history of service records, and a timestamped ledger.

# Data model
The data model will consist of two files, a descriptive text that provides a reference to the model.  The model will be written in JSON since it is more human readable than XML with a supported Schema definition (JSON Schema)

In order to avoid issues with Data Privacy owner details will not be stored.  This impacts the ability for Insurance Organisations (see Personas) to identify people that are historically careful in maintaining vehicles.

In order to avoid tracking and data aging and duplication problems the address of a vehicle will not be stored, the approximate location can be assumed based on the locations being used for servicing activities.

For data that already exists within a V5C there will not be a duplication of recording unless it provides a distinct advantage to identifying a vehicle without knowledge of the V5 reference number.

For Garage Types we will not record if they previously had a different designation, for example 'Main Dealer' to 'Specialist Garage'.  We will only record the current designation.

The 'Identifier' for a garage will be associated with a named person that is also associated with the registered business.

# Architectural Principles
The system will be event driven application design.  The overall system is a collection of external events that require validation prior to being written to an immutable platform.

It is the owner of the vehicles responsibility that they have entries placed onto the ledger that represent the vehicle.

Any organisation can be added to the system, but the organisation may not exist on the Blockchain until it performs an activity to avoid spurious creation attempts.

Any vehicle can be added to the system but it will not exist on the Blockchain until an entry is created for it to perform work.

The Blockchain can hold data records, it cannot be used to provide validation or details of data entries, for example;
- Organisations and relationships / certificate status.
- Cache data for vehicle identifiers or garages to support data query.

The Web Server will be deployed programmatically, in practice the web server will not be decoupled from the overall system and will be deployed using language native TCP listeners.  The implication is that we do not need to deploy a standalone web server to provide static (or dynamically created, but static deployed) content.

# Security
The certificates will not be implemented with a CRL capability at this stage, it is sufficient to implement the CA hierarchy and prove digital signatures for now.

For the Root and Intermediate CA structure the Organisation and Organisational Unit are optional components since it is likely the intermediate will not be directly associated with the root due to the way the organisations are independent.

The Domain Component is used to identify the master DNS domain of the system, in this case md5589.open.ac.uk.  All certificates need to represent this name and it will be a representation of <URI>.<DOMAIN>.  This allows for the validation of the name used to access against the name of the certificate.

# Implementation
The Garages, Vehicles and Events will be populated as a function.  In reality this would be a database load and sync to maintain an easily loadable reference data set.

The replacement of the Blockchain may require implementing outside of a web handler so it will be implemented as a standalone function.

I will use a Lock() for the blockchain write process to make the system thread safe
