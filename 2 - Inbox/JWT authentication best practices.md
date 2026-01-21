#backend 
Structure of JWT token
(Header).(Payload)
Header -> JOSE Header -> contains the information of the encryption, signing of the token
Payload/Claims -> Information that JWT carries.

### Signing of JWT token
for authentication purpose signed jwt tokens are used. also known as JWSs -> Json Web Signatures
Structure -> `(Header).(Payload).(Signature)`
Signature-> 
- string of characters created by hashing the header and payload
- Signature = `hash( Header + Payload )`

### Problems that JWT aims to solve
- Removing the need to store password in localstorage or cookies for managing session for a user. Given that the private key used to sign token is kept very protected. 
- Removing the need for redundant database query : If claims of an user can be stored securly into a JWS and the integrity of the claims can be assured with the signature, we keep our DB away from redundant database calls
### Concerns while using JWT
- JWT aren't very secure/encrypted : Avoid storing sensitive information about user in JWT token
- Javascript has access to tokens-> If you are using a web app JS has access to JWT tokens and this has its own disadvantage. 
	- Storing token in cookies or sessions ->  Cross site Request forgery (CSRF) attack
	- Storing token in localStorage -> Cross site Scripting (XSS) attack
- Size constraint
	- Cookie -> 4kb
	- localStorage -> 5mb