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


# Cryptography
### salt
16 randomized bytes, used for password hash and encryption key generation, stored at the first 16 bytes of the hashed master password in the database

### aad or associated data or additional associated data:
a variable used in AES-GCM-256 for authentication. It is not stored in the database.
In current implementation, the username and websiteName together are used as aad

### iv 
this is the InitialVector - Initialization Vector of 12 randomized bytes used in AES-GCM-256. Stored at the first 12 bytes of the encrypted password entry in the database
* iv-list includes all InitialVector under the same encryption key - necessary for security reasons

### tag
The tag of 16 bytes generated after the encryption in AES-GCM-256 and stored in the last 16 bytes of the encrypted password entry in the database, is used to verify the authentication at the decryption process.

> len means length in c

# Database
### dao
Data-Access-Objects - conventional name in Room-Database