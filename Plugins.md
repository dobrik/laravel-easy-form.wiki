## Plugins concept

Plugins it's classes extended from `HtmlAbstract` which applies to other `HtmlAbstract` object and make some changes, like attributes or value changing.
You only need to redefine `setParent` method of your plugin. 
Every plugin can have own template which will be appended to html element where it's used.  
Usually most plugins need to JavaScript initialization, you can do it in plugin template. 
But you should to know something about element that applied for like `id`.  
In plugin template available variable `$object` it's `HtmlAbstract` plugin object, so you can call on it $object->getParent()->getId() to get ID of parent `HtmlAbstract` object for use it for JavaScript initialization.