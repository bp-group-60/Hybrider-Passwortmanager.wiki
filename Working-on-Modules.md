# JavaScript
We use [OnsenUI navigator](https://onsen.io/v2/api/js/ons-navigator.html) and [OnsenUI pages](https://onsen.io/v2/api/js/ons-page.html) for UI.
Explore the [OnsenUI components](https://onsen.io/theme-roller/) page for UI elements. App.html

# Webassembly

We use [emscripten](https://emscripten.org/index.html) for compiling to webassembly. Read the [emcc documantation](https://emscripten.org/docs/tools_reference/emcc.html) for further details on how to use it.
Use the [**Makefile**](https://github.com/bp-group-60/Hybrider-Passwortmanager/blob/main/app/src/main/assets/src/webassembly/Makefile) to describe the build process. 

# C

[Android's NDK](https://developer.android.com/ndk/guides) uses Java Native Interface is used to communicate between Java and C. For Compilation use [**CMakeLists.txt**](https://github.com/bp-group-60/Hybrider-Passwortmanager/blob/main/app/src/main/cpp/CMakeLists.txt).

### Config

The parameters used for cryptography is defined under [**Constants.java**](https://github.com/bp-group-60/Hybrider-Passwortmanager/blob/main/app/src/main/java/tu/bp21/passwortmanager/Constants.java) and can be changed to suit implementation purpose.

```sh
SALT_LENGTH     : the length of salt in byte for password hash and encryption key generation
SCRYPT_PARAM_N  : the parameter N in scrypt but as power of 2. Will be calculated as 2^n
SCRYPT_PARAM_R  : the parameter R in scrypt
SCRYPT_PARAM_R  : the parameter P in scrypt
```
Users which were created under the specific values of N, P and R parameters can only be accessed on the same value of the parameters.
The total ram cost of scrypt algorithm is calculated as 128 * 2^n * r * p bytes. If this exceeds 600 MB on Android Studio emulator, the algorithm may fail due to low ram resources on the emulator.

```sh
HASH_OUTPUT_LENGTH  : the length of hash value of user password stored in database
PBKDF2_ITERATIONS   : amount of iterations for PBKDF2 algorithm, this should match ENCRYPT_KEY_LENGTH
KEY_OUTPUT_LENGTH   : the output length of PBKDF2 used to generate key for encryption
ENCRYPT_IV_LENGTH   : IV length for encryption and decryption, this should be 12 if using GCM
ENCRYPT_KEY_LENGTH  : length of key in bytes used in encryption and decryption, should be 32 if using GCM 256
GCM_TAG_LENGTH      : the tag length in GCM mode, should be 16
```