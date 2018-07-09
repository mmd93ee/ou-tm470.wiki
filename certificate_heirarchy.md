# Background
In order to provide assurance on organisations that will be submitting data into the Blockchain a level of authority, assurance and validation is required to prevent malicious or fraudulent activity.  Two key mechanisms exist to support authorisation and/or authentication, I can either build a Role Based Access Control (RBAC) mechanism into a front end system using a registry of and have Blockchain as an assured storage platform or I can build identity validation alongside the data model using certificate authorities.
## RBAC
### Advantages
Relatively simple to implement, will be required at some level even if using a means other than names/passwords.
Clear alignment between people and access controls.

### Disadvantages
Requires high degree of management, such as password reset, identity validation.
ID and passwords are easily shared.

## Key Management / PKI
### Advantages
Can create disaggregated authority through use of intermediate authorities, removing many central administration requirements.
Simple to revoke and manage.
Can implement signing into the front end system.  The system is then authoritative and access to the system is the RBAC.

### Disadvantages
Management of keys can become complex.
Implementation of PKI is complex.
