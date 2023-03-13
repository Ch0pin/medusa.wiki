# Starting a session

When starting mango you have the option to start a new session or continue an existing one. A session is nothing more than a **SQLite db file** which is used by Mango to save a batch of parsed APKs. Imagine for example that you are working on a malware family or a vulnerability pattern, then you can import APKs in to a db (we will see how) and perform useful queries among the analysed entries. That being said when you run mango, you have one of the following options:

![mango init](https://user-images.githubusercontent.com/4659186/224638947-24a45d57-4ef5-473e-8a3e-e56039d5c790.png)

If you already have been working on a session you can resume it by giving it as an argument to the mango script:

![mango with given session](https://user-images.githubusercontent.com/4659186/224639976-166030a5-2d6c-47a0-a354-a338c448b045.png)

Mango will present you the already analysed APKs and ask you to choose one:

````
Enter the index of  application to load: 
````
Doing so, mango will present the following screen:

![session loaded](https://user-images.githubusercontent.com/4659186/224640941-bd9a6ef8-ce87-41ba-8e9e-2573238cbc26.png)

After this, mango will prompt you to connect to an existing mobile device in order to continue your session.

# Importing an APK

There are two ways to import an APK in to the Mango's database. This is either by typing:

````
mango> import /full/path/to/foo.apk
````

Or you can pull one from the connected device and then import it:

````
mango> pull package_name
````

````
mango> import base.apk
````
After doing so, mango will parse the APK and add db entries for its activities, services, receivers, providers, deeplinks, intent filters, permissions and resource strings. Out of mango, you can open the session file using a SQLite editor:

<img width="643" alt="opening a session with a sqlite editor" src="https://user-images.githubusercontent.com/4659186/224645157-94a28f9c-b3cc-4f89-9729-f14d564c6ca1.png">

Finally, you can load an APK which has already been analysed using the `load` command followed by the package name:

````
mango> load package_name
````

>**Important:** you can always use the tab key after typing a command to see the available options 

# Working with application components 

> Under construction !
