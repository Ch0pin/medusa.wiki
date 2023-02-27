**_Welcome to Medusa's wiki. Please use the sidebar to navigate to a section:_**


![Medusa Logo Final](https://user-images.githubusercontent.com/4659186/220854944-d106c808-b0ea-4134-89a1-974a8cbc00c5.svg)


Quick start and use cases:

- https://www.youtube.com/watch?v=4hpjRuNJNDw&t=16s (credits [@ByteTheories](https://www.youtube.com/@ByteTheories))
- https://www.youtube.com/watch?v=kUqucdkVtSU&t=256s (credits [@ByteTheories](https://www.youtube.com/@ByteTheories))
- https://www.youtube.com/watch?v=D2-jREzCE9k (credits [@cryptax](https://twitter.com/cryptax))

## Quick start guide (medusa)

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

### Compilation 

 * Use the `compile` to compile your stashed modules to a unified one:

````
medusa> compile

````
 * Use the `compile -t X` (X is the delay value in milliseconds) to add a loading delay:

````
medusa> compile -t 1000

````