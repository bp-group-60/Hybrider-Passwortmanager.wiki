# User Data
Hybrider-Passwortmanager uses uniform naming of variables for user data in order to illustrate the expected data at the appropriate places at any time. These are directly related to the entities of the database

## User Entity
### username
this is just a user identifier, which is always in plain text.
### userPassword
this is used to generate a encryption key.
* hashedUserPassword
  * this is used to confirm a user has given the correct password, it's also stored in the database

> notice: hashedUserPassword and the generated encryption key aren't originate from the same procedure
### email
left over of dummy plain identifier
## Website Entity
### websiteName
this is just a website identifier, which is always in plain text.
### loginName
this is a websites login information which is always in plain text.
### loginPassword
this is a website's login information in its plain form.
* encryptedLoginPassword
  * this is an encrypted instance of a loginPassword stored in the database

## URL Entity
###  webAddress
plain address which is shown in a Password's detailed view


# Crypto Entity
### salt
salt for encryption is located in the first 16 Bytes of the stored masterpassword in database.


### associatedData

### tag_len

### IV 
this is the InitialVector - it is used for the masterpassword security aspect and encryption of passwords
* iv-list includes all IVs - necessary for security reasons


# Database Entity
### dao
Data-Access-Objects - conventional name in Room-Database