# Basic Usage (medusa.py)

When running medusa, the first step is to select the device that you are going to use during your review. For this reason, medusa will display the currently detected devices and prompt you to choose one by entering the corresponding index number:

![Screenshot 2023-02-23 at 08 26 14](https://user-images.githubusercontent.com/4659186/220855843-11d27fea-cc2e-4f3c-9661-faf4e622262d.png)

After this, medusa will display various info, regarding the device but also the currently active modules:

![Screenshot 2023-02-23 at 08 28 43](https://user-images.githubusercontent.com/4659186/220856259-399b2019-80c3-4d11-be53-714a2a88772e.png)

**Make sure that a frida server is running on this device and you are good to go !**

>**IMPORTANT:** Medusa has an autocomplete functionality in order to indicate the available options. Simply said, you can always press the tab button to see your available options. For example, pressing the tab after the 'show' command, it yields 

![Screenshot 2023-02-23 at 08 37 58](https://user-images.githubusercontent.com/4659186/220858028-12c0725e-4905-400d-bc6e-c70832366d87.png)

> meaning that, after show you can either type: all, categories, mods or snippets

## ✳️ Searching for the right module ✳️ 

Medusa counts more than 90 modules, which are inactive until you add them to the stashed ones (we will see how). To navigate between these modules and find the right ones to stash, you can you the following commands:

The '**search**' command can be used to search for the module that fit your needs based on a given keyword. For example, to search for HTTP communications related hooks, you can simply type:

![Screenshot 2023-02-23 at 08 44 36](https://user-images.githubusercontent.com/4659186/220859209-b088ca11-3567-43bc-bbb5-3981b144c6b3.png)

The '**show**' command, combined with an options can be used for the following tasks:
- Show all available modules: `show all`
                
Modules are grouped according to their functionality, to see the available groups type:

- Display the available module categories: `show categories`
- Display the available modules for the selected category `show mods [category]`
- To list your stashed modules, type: `show mods`

Let's say you found a super useful frida script and you want to save it, so you can use it later. You can add it under the /medusa/snippets directory and later import it using the import command:

![Screenshot 2023-02-23 at 09 07 05](https://user-images.githubusercontent.com/4659186/220863706-f7bcaa85-7792-476d-9529-7b28a107f62f.png)

While using medusa, to list those scripts, simply type: `show snippets`

## ✳️ Getting info about a module ✳️ 

Use the `info [module-name]` command to get details about a hook and its functionality:

![Screenshot 2023-02-23 at 09 32 19](https://user-images.githubusercontent.com/4659186/220869211-2ea42d7d-2fa7-4e61-a324-54a3768d3c4b.png)

## ✳️ Stashing modules ✳️ 

To use the modules you first have to stash them, meaning that first you have to add them in a list of modules which later are going to be unified to a single script and run under a frida session. 

To stash a module simply type: `use` followed by the module name. Here are some tips regarding this command:
1. Pressing tab after the `use` command will list all the available modules 
2. Typing the initial letters of a module followed by a tab after the `use` command will list all the modules starting with those letters:

![Screenshot 2023-02-24 at 08 19 55](https://user-images.githubusercontent.com/4659186/221128137-fbad0162-3c33-4f5a-91b1-6bf0a1671163.png)

3. Typing `use` followed by the initial letters of a module category will add all the modules of this category:

![Screenshot 2023-02-24 at 08 21 42](https://user-images.githubusercontent.com/4659186/221128502-ea4570f0-28f7-4676-948c-31b20579818c.png)

To un-stash a module, simply type `rem` followed by the module name. Furthermore, the same options with the `use` can be used (tab, initial letters etc.)

You can empty the stashed modules by typing `reset`. Keep in mind that this will also reset the unified script !

Some modules have to be stashed before others. For example the SSL unpinning modules have to be stashed always firsts. For this reason you can use `swap` to change the order of your stashed modules:

![Screenshot 2023-02-24 at 08 30 32](https://user-images.githubusercontent.com/4659186/221130251-1187951d-530e-4b93-8e7d-94f36d49d12b.png)

Finally, you can stash modules which have not been loaded from the standard modules directory using the following command: 

`add [full-path-to-module]`

## ✳️ Compiling ✳️ 

### Simple compilation

After stashing your modules, the next step is to compile them to a single script. This script is called `agent.js` and you can find it under the medusa/ directory, although most of the times you won't have to deal with it. That being said, in order to compile your script, simply type `compile`. 

### Adding delay

Sometimes you might need to add delay on loading your script (e.g. it may take time for libraries to be loaded so Frida won't be able to find them). To do so you can type: `compile -t X` where X is the delay time in milliseconds. 

## ✳️ Starting a session ✳️ 

After you have selected, stashed and compiled your modules in to a unified script, the next step is to run the application. There are two main ways of doing that:
- Start or restart the app and attach to it, with: `run -f [package - name]` or `run -n [package - number]`
- Attach to the application while it is running, with `run [package-name]`

Regarding the first, you can simply type `run -f` followed by a tab, to get the installed packages. Alternatively, to start a session using a package number, type `list` and get the index number that corresponds to the app that you want to run from the output:

![Screenshot 2023-03-01 at 07 21 41](https://user-images.githubusercontent.com/4659186/222070959-5000ab8f-9ba3-4ad4-914f-9c1cb9715254.png)

![Screenshot 2023-03-01 at 07 22 37](https://user-images.githubusercontent.com/4659186/222071140-8487426c-21ff-47ad-a8a8-3c31b3f57cf2.png)

![Screenshot 2023-03-01 at 07 23 25](https://user-images.githubusercontent.com/4659186/222071310-7c37593e-9bbe-45c4-9af5-bae60403e8b9.png)


Regarding the second option, you can use the `run` followed by a tab in order to get the available packages and attach to the one you are interested about. 

### In-Session menu

When a session starts Medusa prints various info regarding the Frida server (that runs in the device) and the running application: 

![Screenshot 2023-03-01 at 07 26 59](https://user-images.githubusercontent.com/4659186/222071987-54e8ad19-7666-4108-bcc8-f7bd0f6962f0.png)

While in session, you have the following set of commands available:

![Screenshot 2023-03-01 at 07 38 08](https://user-images.githubusercontent.com/4659186/222074399-a0dc29e0-19fe-43a6-a4a9-953cf47be55f.png)

As it is depicted above, the in-session commands are pretty much self-explanatory. Regarding the `(t)race` and `(r)e(s)et`, they can be used to modify the scratchpad script on the fly (refer to the *scratchpad* section to get info about this module). 

## ✳️ Hooking beyond the modules ✳️ 

Each module intercepts a subset of Android APIs related to a specific functionality. For example the webviews/hook_webviews intercepts calls related to the Webview class, the intents/* to Intent and so on. To cover the gap of intercepting methods that belong to the app itself, Medusa provides a special module which is called **scratchpad**. That being said, it is possible to intercept Java or Native calls with a single command by using the `hook` command and its options. 

### The scratchpad

The scratchpad can be stashed/un-stashed similarly to any module using the `use scratchpad` and `rem scratchpad` respectively. It is also added by default in case you issue a `hook` or `pad` command. The available options regarding this module are the following:

- `hook -a [class_name]` Example: `hook -a com.dropbox.android.activity.d`. This option will add "hooks" to all the methods of the com.dropbox.android.activity.d and when a method will be invoked Medusa will log (if possible) its arguments and the value that it returns:    

<img width="608" alt="Screenshot 2023-03-02 at 07 19 35" src="https://user-images.githubusercontent.com/4659186/222358304-a74558e8-9485-4d75-9e31-9bae846353b7.png">

- `hook -f` This option can be used to intercept a single class method (including the constructor) and log its arguments, the returned value but also a stack trace of the methods that lead to this call. You can hook as many methods as you wish by entering a submenu and providing the requested information:

![Screenshot 2023-03-02 at 07 27 30](https://user-images.githubusercontent.com/4659186/222359928-752d7abe-fa0e-4548-849d-9d23c1bf1468.png)

When one of the hooked methods gets called the output will be as follows:

![Screenshot 2023-03-02 at 07 33 44](https://user-images.githubusercontent.com/4659186/222361450-1105b8bd-390c-4850-bd4f-4f7528e8e04f.png)

_You can also use the `jtrace full_path_to_method` to achieve the same result. Example: `jtrace com.dropbox.android.activity.d.d`_

- `hook -n` This option can be used to intercept a single native method by giving its name or offset:

![Screenshot 2023-03-02 at 07 38 03](https://user-images.githubusercontent.com/4659186/222362251-ce10b5b0-7ac9-4d23-8ed4-d114bb5998a9.png)

While most of the options are self-explanatory, the **backtrace** will print the call stack to the intercepted method, the 'memory read' will try to dump the method's arguments and returned values using a buffer size which is given in the subsequent input. 

- `hook -r` Resets the current hooks and clears the scratchpad. 

To further edit the scratchpad you can use the `pad` command which will open for edit it using vim:

![Screenshot 2023-03-02 at 07 48 56](https://user-images.githubusercontent.com/4659186/222364630-30b6d58d-6729-4e44-9174-1e283e98d7cf.png)

The scratchpad can also be modified during a session, using the in-session menu's (t)race and (r)e(s)et options:

![Screenshot 2023-03-02 at 07 57 30](https://user-images.githubusercontent.com/4659186/222366549-66294eb4-c6c8-418d-b401-08babee6be1f.png)

![Screenshot 2023-03-02 at 07 58 10](https://user-images.githubusercontent.com/4659186/222366735-2a5be281-1647-4d9b-b7b3-b6583405987b.png)

## ✳️ Importing Frida Scripts ✳️ 

You can save your favourite Frida scripts under the medusa/snippets directory and import them to the scratchpad using the `import` command. For example, assuming that you want to import the example.js script, then:
1. Remove the `Java.perform(function() { }` keeping only the part highlighted below:

<img width="706" alt="Screenshot 2023-03-02 at 08 10 44" src="https://user-images.githubusercontent.com/4659186/222369303-6d8ad065-e768-465d-92e6-ce1b77b7bb3d.png">

2. Save it as /medusa/snippets/example.js 
3. Use the `import example` to add it to the scratchpad 

You can view the currently saved scripts by issuing the command `snippet` followed by a tab and then `snippet [snippet_name]` to view the script's code:

![Screenshot 2023-03-02 at 08 15 10](https://user-images.githubusercontent.com/4659186/222370303-1ce5167c-4d6f-4f61-b815-b07c6da59b80.png)

## ✳️ Working with native libraries ✳️  

Medusa provides a wide variety of commands in order to simplify hooking of native methods. You can start by listing the loaded libraries of an application by issuing the `libs` command:

![Screenshot 2023-03-03 at 08 11 19](https://user-images.githubusercontent.com/4659186/222666761-3bd4156c-481a-4677-9e94-01ef15de05a4.png)

You can use the `-a` to list (a)ll the loaded native libraries, `-s` for the (s)ystem related ones and `-j` to list the application's native libraries.

The `--attach` option (which is usually better) will use an already running instance of the app and attach to it in order to list the libraries. 

The next step is to enumerate the application's exported methods. Use the `enumerate [package name] [libname] <--attach>` to do that:


![Screenshot 2023-03-03 at 08 25 02](https://user-images.githubusercontent.com/4659186/222669582-f8b9bd0d-3cc7-449b-a51e-933c4b19a6b6.png)

You can now hook any of these methods using the `hook -n` command as it was explained above. 

Finally, you can force the application to load a native library by using the `load package_name /full/path/to/library.so`

## ✳️ Working with the application's memory ✳️ 

You can view, search, write or dump the application's memory using the `memops` or `memmap` command. The former needs a library to be attached  to while the later is more flexible as it can be used to view or dump any memory region of the app. 

> Important: The application must be running in order for both of these commands to work !

### Running memops

Type `memops package_name libnative.so` 

<img width="677" alt="Screenshot 2023-03-03 at 08 54 33" src="https://user-images.githubusercontent.com/4659186/222676041-f84d05db-5878-41bf-b796-a1d4edfcd054.png">


By the time that Medusa will be successfully attached to the app you can use the memops's submenu to operate:

`|(E)xit |r@offset |w@offset |⏎ |scan |(h)elp| dump|:``

- Starting with the `r` option, you can use it in order to **read** a memory region given a specific offset. For example, the r@100 will add the 0x64 to the base address of the library and dump a memory region starting from the new address up to 0x128 bytes. You can read continued memory regions by using the r@X (where X is an offset) and then pressing the enter key.
- The `w` works in a similar way, but it can be used in order to (w)rite instead of reading the content of a memory address. It can be useful to dynamically patch an instruction and modify the code flow. 
- The `scan` can be used to scan the memory region given a string or byte array
![Screenshot 2023-03-03 at 09 08 52](https://user-images.githubusercontent.com/4659186/222679222-061ce586-b30b-499f-bd61-a96a6c32d437.png)

- The `dump` command will dump the memory region starting from the base address up to the _base address + module size_. The result will be saved in the local directory as 'libname' followed by the 'dat' extension. 

### Running memmap

Similarly to memops, **memmap** can be used to explore the application's memory without "depending" on a specific module. That being said, first make sure that the android application is running and then type `memmap package_name`. Finally, choose a memory region from the presented submenu: 

![Screenshot 2023-03-03 at 09 15 36](https://user-images.githubusercontent.com/4659186/222680735-5af5fd37-3eee-462c-9d64-e6ec6c72d33c.png)

After selecting a memory region, the process is similar to memops:

![Screenshot 2023-03-03 at 09 18 33](https://user-images.githubusercontent.com/4659186/222681442-f3a047c1-72cb-45e4-8dba-da64c3cacbe5.png)

Currently we support only read and dump, but other options will soon be available. 

> Regarding the dump: Medusa will dump the working memory region in chunks and save them under the [current dir]/dump/ folder

## ✳️ Getting a java class and object snapshot ✳️  

You can get details about a Java class of an Android application by running:

`describe_java_class full.path.to.class.name`

This will add code to the scratchpad that will log the details of a class during an active session:

![Logging a class's details](https://user-images.githubusercontent.com/4659186/223047993-027ae080-118b-4d0e-88db-968204824a44.png)

You can get current the value of a Java object's field (assuming that there is an existing instance) by running:

`get package_name full.path.to.class.field`

![Printing the payload value of the MainActivity](https://user-images.githubusercontent.com/4659186/223048741-91259af4-4fa3-46f7-93f0-6d9ea143ab34.png)


## ✳️ Useful utilities ✳️  

Medusa provides additional commands that can be use automate boring processes. These commands include:

- `c` executes a shell command. Example:

![Screenshot 2023-03-06 at 07 28 05](https://user-images.githubusercontent.com/4659186/223045347-10f99f89-aeda-415a-b5d4-4516c0c3f2b7.png)

- `cc` executes a shell command to the connected device:

![Screenshot 2023-03-06 at 07 29 48](https://user-images.githubusercontent.com/4659186/223045643-6dceeddd-43a9-4712-9d22-26b7b4b1069b.png)

- `shell` opens an interactive shell.

- `clear` clears the screen.

- `list` lists the current device's installed packages.
- `type` sends a word to the android device

![the type command](https://user-images.githubusercontent.com/4659186/223055756-7cbf9396-1f88-402e-9ea5-f8c992cb18ba.png)

***

- `dexload  /device/path/to/dex` forces the android application to load a dex file from a given directory 
- `dump package_name` dumps the dex files of a given package name
- `status` prints the loaded device id, libraries, native functions of the last loaded package (assuming that you run the native libraries related commands before). 
- `strace package_name` pseudo [strace](https://g.co/kgs/JCXjAP) for Android apps 
- `list` lists the connected device's package names
- `list package_name path` prints path details of an installed application 
 
![displaying details about an android application's paths](https://user-images.githubusercontent.com/4659186/223056730-dd314bd3-942e-4e9f-823f-5a039606f03b.png)

- `loaddevice` reloads the device (in case the device is gone) or loads another device.

![load device](https://user-images.githubusercontent.com/4659186/223057493-e81ea0e8-632e-4353-8c8d-6456f0511148.png)

- `reload [-r recipe_file]` reloads the medusa modules. Use it, when you change a module and you want to instantly reload it. Add the "-r recipe_file" option to load a previous session (see saving a session).  

## ✳️ Saving a session ✳️ 

You can save a session by typing `export session-name-file`

This command will save the current stashed modules and whatever is in the scratchpad to a file (given as an argument). This can give you the option to reload the modules and pad when:

- Starting medusa using the -r option. Example: `./medusa.py -r session-name-file`
- Using the `reload` command. Example: `reload -r session-name-file`

>_Tip:_ This option is also useful when you want to deploy your combination of scripts and scratchpad to other users. 

# Advanced Usage

Medusa simplifies the creation of complex Frida scripts using modules but this doesn't mean that you will be be missing any of the flexibility that Frida offers. In this section we will see how you can interfere to the script creation process more radically by creating your own modules, improving the final script and many more. 


## ✳️ The agent.js ✳️ 

When you running the `compile` command in Medusa, the stashed modules and scratchpad code will be unified under a single script which can be found under the medusa/ directory. This file is called _agent.js_ and consists of two main parts: 

- A set of "common" JS methods which can be used by any module which will be stashed and compiled
- The JS code fetched from the stashed modules and contains the "hooks"


### Common JS methods

The set of JS methods in the compiled script are imported from the /medusa/libraries/utils.js which you can edit in order to add your own methods or remove the ones that don't find useful. By the time of writing this wiki, some of the most important methods are indexed below:

- _enumerateModules_ : used to enumerate the application's loaded native libraries 
- _getApplicationContext_ : returns the application's context
- _displayAppInfo_ : logs useful information about an application (is added by default in the compiled script)
- _traceClass_ : used to trace the methods of a given class 
- _traceMethod_ : used to trace a given method
- _describeJavaClass_ : used to log details about a given class 
- _getJNIFunctionAdress_ : returns the address of a JNI function
- _dumpIntent_ : displays info about a given intent
- _printBacktrace_ : displays the call trace up to a specific method
- __byteArraytoHexString_ : returns a hex string given a byte array
- _hexToAscii_ : returns a string given a hex pattern which can consists of printable characters
- _byteArrayToString_ : returns a string given a byte array of printable chars
- _colorLog_ : see below

colorLog is method which you will see a lot of times within the modules as well as the compiled script. This method is used to color a text displayed by the compiled script's log. To call this method you simply type:

```js
colorLog('THIS TEXT WILL BE YELLOW ', {c:Color.Yellow}) 
````

The currently supported colors are: Black, Blue, Cyan, Gray, Green, Purply, Red and Yellow

> You can use any of these methods within your modules by adding a reference to them to the scratchpad or to a module (in case you are creating one). 

### The JS code fetched from the stashed modules

The JS hooks that Frida agent will use can be found in the _agent.js_ file under `AGENT SCRIPT STARTS HERE` comment:


<img width="640" alt="Screenshot 2023-03-07 at 07 07 35" src="https://user-images.githubusercontent.com/4659186/223349303-7969bb15-9446-45be-8379-f4f8d9bf7ffc.png">

That being said you can view or edit the compiled script just like an ordinary Frida script and run it in your Medusa session. For example the following 'edit':


<img width="519" alt="Medusa Hello World" src="https://user-images.githubusercontent.com/4659186/223352316-8f8c01e8-a1b1-49be-9e52-64804c388bd4.png">

Will print the following:

![helloworld](https://user-images.githubusercontent.com/4659186/223352711-c73e33b3-8873-4d12-a1a4-fd9e03b81629.png)

> **Important**: When you run "compile" in Medusa any changes in the agent.js will be lost and only the stashed module as well as the code under the scratchpad will be inserted. 

The best way to interfere with the agent.js is the following:

- Stash your modules/scratchpad 
- Compile the script 
- Edit the agent.js and save it
- Start the session 

This flow will include any changes made in the agent.js in the created session. 

You can also do your changes during an active session:

- Edit the agent.js and save it
- Type the 'r' option in the 'in-session' menu:

![reload a script](https://user-images.githubusercontent.com/4659186/223354910-d5ed41fc-52ff-4abc-8618-0a6a3bac7882.png)

### Creating a Medusa Module:

(Credits [@cryptax](https://github.com/cryptax))

A Medusa module is essentially a Frida script on steroids combined with multiple ready-made javascript functions that may enhance the final output. Assume that you found a super cool frida script online or you have many of them that you want to save in a classified manner:

1. Remove Frida script's prologue / epilogue by changing it

FROM:

````
	Java.perform(function() {

		var hook = Java.use("com.foo.bar");
    
		hook.function.implementation = function() {
			console.log("Info: entered target method");		
               }

	});  
````

TO:

````
		var hook = Java.use("com.foo.bar");
    
		hook.function.implementation = function() {
			console.log("Info: entered target method");		
                 }

````
2. Insert the modified code in the "code" segment of the following json object:** Do not forget to escape all 
quotes (`\"`):

   ```json
   {
       "Name": "foo_bar_dir/module_for_com_foo_bar",
       "Description": "What your module does ?",
       "Help": " How your module works ?",
       "Code": 
     "
       
       
   		var hook = Java.use(\"com.foo.bar\");
       
   		hook.function.implementation = function() {
   			console.log(\"Info\\n: entered target method\");		
       }
       
        
       
       "
   }
   ```

3. Save the result to the /medusa/modules directory

If you think that your module can be classified in one's of Medusa's categories (e.g. http_communications), save your module as .med under the corresponding folder:

```
/medusa/modules/foo_bar_dir/module_for_com_foo_bar.med
```

 Or if you think your modulde can be classified to an already existing category, add it to the corresponding folder (e.g. /medusa/modules/http_communications)

That's all ... this module is now accessible via the medusa cli:

> medusa> show all
>
> medusa> use foo_bar_dir/module_for_com_foo_bar

4. Contribute with a PR

​If you think that your module can be helpful to other users, do a pull request
