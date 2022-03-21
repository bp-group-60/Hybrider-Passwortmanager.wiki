Hybrider-Passwortmanager is divided into 5 segments.
Each of it has it own workplace, purpose and language

## Overview
[![](https://raw.githubusercontent.com/bp-group-60/Hybrider-Passwortmanager/main/images/App_Schnittstellen-Graph.png)](https://raw.githubusercontent.com/bp-group-60/Hybrider-Passwortmanager/main/images/App_Schnittstellen-Graph.png)

### Javascript
> Path: app/src/main/assets/src/js

This segment is responsible for the frontend view and data representation for the user. The login and regist actions and the password-manager page is shown here. Javascript is sending or requesting all data from the Javascript_Interface in Java. Therefore, all data between these 2 modules are in plaintext. Javascript is managing the request from the user about create or login into account; create, edit and delete passwords regarding the user.
> External Libraries: OnsenUI


### Webassembly
> Path: app/src/main/assets/src/webassembly

This module is compiled from C into webassembly and Javascript. The javascript is imported into the password-manager page and is used in the add/edit password view. Here, the Webassembly is triggered for username/password generation or getting the password and showing in a separate text-field

### C-Modul
> Path: app/src/main/cpp

This segment is managing all executions about the encryption. Hashing, en- and decryption is here and is triggered from the Java-section.
Hashing is mostly used for the masterpassword verification and the en- and decryption is used for the application passwords.
Scrypt is used for masterpassword-hashing, PBKDF2 with HMAC-SHA3-256 to generate encryption key and AES-256 GCM for encryption
> The master password is derived 2 times with different algorithms. One with Scrypt of 64 bytes long as result to store in the database and the other one with PBKDF2-HMAC-SHA3(256) of 32 bytes long for encryption key. The latter isn’t stored in the database. Both algorithms use the same random generated salt.
The password entries that the user wants to save will be encrypted with AES-GCM-256. The username and website name together will be used as additional associated data (aad) in the process to increase the grade of authentication. Initialization Vector(IV) of 12 bytes is unique for each entry.

> External Libraries: precompiled openSSL

### Java
> Path: app/src/main/java/tu/bp21/passwortmanager

This module is the Dataflow-Manager of the app. Here, all information are coming together. All informations from and to Javascript are pulled from here. The Java-Datamanager is then getting or setting the information in the database. If the information has to be crypted, it also is triggered by the Java-module and sending the data to the c-modul for the encryption.

### Database
> Path: app/src/main/java/tu/bp21/passwortmanager/db

This Room-Database is storing all information for the whole app regarding the user-login and password-manager.
Here are 3 tables, which are in use. One table is holding information about user, email and master-password (encrypted). The other 2 tables are for the password management holding information about application, URLs, username and password.

[![](https://developer.android.com/images/training/data-storage/room_architecture.png)](https://developer.android.com/images/training/data-storage/room_architecture.png)
