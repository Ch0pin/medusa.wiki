**_Welcome to Medusa's wiki. Please use the sidebar to navigate to a section:_**

![Medusa Logo Final](https://user-images.githubusercontent.com/4659186/220854944-d106c808-b0ea-4134-89a1-974a8cbc00c5.svg)
Quick start and use cases:

- https://www.youtube.com/watch?v=4hpjRuNJNDw&t=16s (credits [@ByteTheories](https://www.youtube.com/@ByteTheories))
- https://www.youtube.com/watch?v=kUqucdkVtSU&t=256s (credits [@ByteTheories](https://www.youtube.com/@ByteTheories))
- https://www.youtube.com/watch?v=D2-jREzCE9k (credits [@cryptax](https://twitter.com/cryptax))


## Quick start guide (medusa)

### Summary
<img width="814" alt="Medusa Options" src="https://user-images.githubusercontent.com/4659186/222375463-0a115e51-5b3f-4b6c-8560-a7b4c69e34b2.png">




### Searching for modules


***

Use the `show` command, followed one of the following options:

 * **all** to _Display all available modules_
 * **mods** to _Display stashed modules_
 * **categories** to _Display the available module categories_
 * **mods [category]** to _Display the available modules for the selected category_

***

Use the `info [module name]`to get help about a specific module 

***

### Stashing / Un-stashing 

 * Use the `use [module name]`to add a module to the stashed ones:

````
medusa> use http_communications/multiple_unpinner
````
 * Use the `rem [module name]`to remove a module to the stashed ones

````
medusa> rem http_communications/multiple_unpinner
````
 * Use the `reset` to empty the list of stashed modules and clear the unified script

 * Use the `swap` to change the compilation order of the stashed modules:

````
medusa> swap [index 1] [index 2]
````
***
### Compilation 

 * Use the `compile` to compile your stashed modules to a unified one:

````
medusa> compile
````
 * Use the `compile -t X` (X is the delay value in milliseconds) to add a loading delay:

````
medusa> compile -t 1000
````
***
### Starting a session

* Use the `run -f [package name]` or to `run -n [package number]` to start or restart an application and attach to it (you can use the `list` command to get the package number).

````
medusa> run -f com.foo.bar
````
* Use the `run [package name]` to attach to an application.

#### In session menu

`[in-session] |c:clear |e:exit |r:reload |
| rs:reset scratchpad |i:info |t:trace  |?:help |:`

While 'in session' you can use one of the following commands:

```
    'c'  (c)lear the sreen
    'e'  (e)xit the session
    'r'  (r)eload the script in case it changed
    'rs' (r)e(s)et the scratchpad
    'i'  print (i)nformation about the application
    't'  (t)race a function and print the stack trace (e.g. t com.foo.bar.func)
    '?'  print this help message
```
***

 

