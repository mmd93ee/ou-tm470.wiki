# Data Model
The Data Model is a more descriptive view and owning elements of data level attributes and the relationships between elements of the data model ([data_model](data_model_link)).

The data model is related back to Personas and Stories whereby each model element is attributed to achieving a functional requirement.

![logical data model](images/data_model_ldm.png?raw=true)

## Vehicle Based Attributes
A unique identifier, or collection of identifiers is required to constitute a fingerprint for a vehicle.  A vehicle can be represented with a number of data points but over the life of a vehicle many of them may change, fall into and out of use as a vehicle is modified, taken off the road or put back onto the road.

## identifier
An identifier is defined per vehicle service transaction.  Due to the nature of distributed blockchain and not having overall control anywhere within the network the identifier is a combination of Milage, Vehicle and Garage that is then hashed to produce a unique fingerprint for the entry.

A unique fingerprint for the entry will potentially allow for validation of unique events and allow a single entry on the blockchain to be addressable through external systems.

## Garage attributes
A garage is the organisation that is performing the work.  Some attributes could change over time, such as addresses, names and potentially the type of garage.  The unique identifier for the garage is an id variable that is associated with the owner.  The owner, or id, is also a potential security validator for the basis of a permissioned blockchain. 
