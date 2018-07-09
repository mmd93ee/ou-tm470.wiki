# The openssl solution
The solution creates a root CA that is used to generate intermediate certificates.  The intermediate certs are used to sign requests for end user (discrete organisations).

The use of intermediate authorities places the ability to validate and authorise consumers of the system with the intermediary, this could be a marque, chain of service centres or other organisational construct that is not related to any other intermediary.

Certificates can be used to then 'sign' submissions and provide assurance that the organisation submitting is validated by a more traditional industry construct, such as a manufacturer.

# Building the Certificate Authority certificates, keys and revocation lists
A bash script is used to (somewhat crudely) build the required files.  Available here: <INSERT LINK TO PROJECT AREA AND BUILD SCRIPT>

# Configuration files for Root CA and Intermediate CA
The configuration enforces certain attributes and encryption standards, these are split into the CA, here: <INSERT CA LINK> and Intermediate here: <INSERT INTERMEDIATE>
