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

After loading an application mango will parse the AndroidManifest and create entries in your session db for the application's components. You can start exploring these components using the `show` command followed by one of the following options:

- activities, e.g. `mango> show activities` 

Prints the application's activities in the following form:

<img width="516" alt="Screenshot 2023-03-14 at 07 25 27" src="https://user-images.githubusercontent.com/4659186/224925945-05b19127-a30f-4e30-ad05-8cf5d97c024f.png">

You can filter for exported only activities by using the `-e` additional option. The  `activityAlias`, `services`, `receivers`, `providers`, `permissions`, `deeplinks` and `intentFilters` work in exactly similar way. 

- exposure, e.g. `mango> show exposure` 

Prints the application's "attack surface", including deeplinks, exported activities, activity aliases, services, receivers and providers:

<img width="832" alt="Screenshot 2023-03-14 at 07 32 45" src="https://user-images.githubusercontent.com/4659186/224927596-bd55802a-6af9-47c1-bf54-392179e06703.png">

- info, e.g. `mango> show info`

Prints handy information about the loaded application:

<img width="657" alt="Screenshot 2023-03-14 at 07 37 25" src="https://user-images.githubusercontent.com/4659186/224928501-0410161f-264b-4d69-b257-eceb7a63c81b.png">

- manifest, e.g. `mango> show info`

Prints the application's manifest

- strings, e.g. `mango> show strings`

Prints the application's string resources

<img width="600" alt="Screenshot 2023-03-14 at 07 40 37" src="https://user-images.githubusercontent.com/4659186/224929167-e931e3a6-5439-405d-a33b-27c0a78784dc.png">

- database, e.g. `mango> show database`

Prints the structure of the database file. The output can be used to construct raw sql queries (see `query` command).

- applications, e.g. `mango> show applications`

This option can be used to load a different application or manage the existing applications:

<img width="814" alt="Screenshot 2023-03-14 at 07 46 11" src="https://user-images.githubusercontent.com/4659186/224930528-8dad222e-618d-43ec-9485-ae65899601d7.png">

You can issue "raw" SQL queries to the db of your current session by typing `query` followed by the query body:

![Screenshot 2023-03-15 at 07 05 58](https://user-images.githubusercontent.com/4659186/225232405-86a42ee3-d068-40c9-b561-2bbd8b10c749.png)

>Important: mango as well as medusa supports the redirection of the output to another command using common pipes. 

Example:

<img width="851" alt="Screenshot 2023-03-14 at 07 49 13" src="https://user-images.githubusercontent.com/4659186/224931223-f58755b1-bd94-4b8e-b4b1-74429900a696.png">

# Interacting with application components

* You can force the currently loaded application to start an activity by typing `start` followed by tab or the full name of an activity:

<img width="391" alt="Screenshot 2023-03-14 at 07 59 41" src="https://user-images.githubusercontent.com/4659186/224933801-cca8287e-5528-45c1-b7f4-739adb4765fe.png">

* Similarly you can force the application to start a service by typing `startsrv` followed by tab or the full name of a service:

<img width="758" alt="Screenshot 2023-03-14 at 08 01 37" src="https://user-images.githubusercontent.com/4659186/224934244-df17878f-c6ec-4758-b50f-eb706966c40c.png">

* To stop a service, type: `stopsrv` followed by tab or the full name of the service.

> Note: The components don't have to be exported 

* To trigger a deeplink, type `deeplink` followed by tab or the full uri of the deeplink:

<img width="1036" alt="Screenshot 2023-03-14 at 08 09 06" src="https://user-images.githubusercontent.com/4659186/224936186-ca208130-cf21-41be-ad1a-138288a80316.png">

* Additionally, you can kill or start an application by typing `kill` or `spawn` respectively followed by the application's name:

`mango> kill com.example.package`

# Interacting with the device

Mango provides multiple commands that can help you to interact with a mobile device or emulator in multiple ways. What follows is a full list of the relative commands and their usage:

* You can install an application by using the `mango> install /full/path/to/foo.ak` or uninstall one by typing `mango> uninstall [package name]`
* To install a burp certificate, type `installBurpCert` and follow the steps indicated by mango 
* To modify the device's proxy settings, type `proxy` followed by one of the following options:
  * `get` to print the current proxy configuration
  * `set ip:port` to set a proxy configuration. Adding -t (e.g. `mango> proxy set -t 192.168.1.2:8080` will set a transparent proxy
  * `reset` will clear the device's proxy 

**Examples:**

![Screenshot 2023-03-15 at 06 48 17](https://user-images.githubusercontent.com/4659186/225228700-084ae226-56ef-452e-a584-1fd754b1dc9f.png)

![Screenshot 2023-03-15 at 06 50 07](https://user-images.githubusercontent.com/4659186/225229050-1cac3ed2-40f1-428d-9d44-6327bf7944b9.png)

* To start an interactive adb session, type `adb`
* To start an interactive shell with busybox support type `box` and follow the given instructions:

![busybox session](https://user-images.githubusercontent.com/4659186/225230569-846edda8-1b14-44a1-9bb2-aa0639cd65d0.png)

* To get a package specific logcat, type `logcat [package name]`. You can also get the device's native logs by using `nlog` or the Java crash logs by using `jlog`:

![Screenshot 2023-03-15 at 07 15 39](https://user-images.githubusercontent.com/4659186/225234217-e4c4f60d-e233-40bf-b1cc-c38ded83dd0a.png)

![Screenshot 2023-03-15 at 07 17 45](https://user-images.githubusercontent.com/4659186/225234896-9f238323-6133-4b91-935e-1d82b599220c.png)

* To get a screenshot, type `screencap -o [filename.png]`

* To run a shell command to the connected device, type: `cc [command]`:

![Screenshot 2023-03-15 at 07 23 00](https://user-images.githubusercontent.com/4659186/225235964-d76d133a-7779-451c-8bc8-c287deb41339.png)

* You can send a notification to the device by typing `notify notification_title notification_body`. The command requires the installation of the medusa agent which can be done by using the `ìnstallagent` command. 

# Patching an APK

* You can set the debuggable flag to `true` of a given APK by typing `patch /full/path/to/foo.apk`. This option requires the apksigner and zipalign to be installed in the device. If they aren't mango will download them locally and use them. 

* Setting the debuggable flag can give you (among others) the option to dynamically debug an APK. You can do that by using the `jdwp [package name]` command or (out of mango) you can use Android studio or the latest jadx version.   

* Finally, you can use the `trace` followed by one of the options below to start a frida-trace session:
 * `-j` to trace all the functions of a java class. Example: `trace -j com.myapp.name* // Trace all the functions of the com.myapp.name* class`
 * `-n` to trace a native function. Example: `trace -n name*`
 * `-a` to trace the all the functions of a native library. Example `trace -a libfoo.so`




