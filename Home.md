## What is Hybrider-Passwotmanager?

Hybrider-Passwotmanager is intended to show a modern representation of an Android app which uses as many different languages as possible.

This is just an academic example and is created for data flow analysis with newly developed tools.

To illustrate the possible security-critical scenarios, a possible modern representation of a password manager was chosen.

## How Does Hybrider-Passwotmanager Accomplish Its Goals?

Hybrider-Passwotmanager does this by:
* Using java/[room](https://developer.android.com/training/data-storage/room) for saving user data
* Using a [precompiled](https://github.com/PurpleI2P/OpenSSL-for-Android-Prebuilt) C library for encryption ([openssl](https://www.openssl.org))
* Using [OnsenUI](https://onsen.io) ([distribution](https://github.com/OnsenUI/OnsenUI-dist/)) and html/js for UI
* Using webassembly for further data exchange

The graphic shows how the languages communicate with each other:

![](https://github.com/bp-group-60/Hybrider-Passwortmanager/blob/dev/App_Schnittstellen-Graph.png)
[![](https://github.com/bp-group-60/Hybrider-Passwortmanager/blob/dev/App_Schnittstellen-Graph.png)](https://github.com/bp-group-60/Hybrider-Passwortmanager/blob/dev/App_Schnittstellen-Graph.png)
