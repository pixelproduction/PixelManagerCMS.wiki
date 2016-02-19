# The main plugin system

The CMS features a simple plugin system which implements the idea of *hooks*.

The configuration contains the two arrays **frontendPlugins** and **backendPlugins**. 

The plugin system used by the frontend and the backend is exactly the same. So it is possible to load the same plugin for the frontend and for the backend (there are some cases in which this could be useful). Because the code is usually strictly divided into seperate directories for frontend and backend it would be reasonable to outsource the functionality of the plugin into a seperate class and keep it in the directory *system/custom/libray*. In most cases the plugins apply only to either the frontend or the backend so this is not necessary.

## How do plugins work?

There are a few dozen of different [hooks available](Plugin-hooks) in the CMS. For instance hooks which are called whenever a page is loaded, when a page is saved, deleted or published. The most frontend plugins however need to assign additional data to the Smarty templates before the output is sent to the browser.

This is exactly what we will do in the following simple example:

```php
system/custom/frontend/plugins/SimplePlugin.php
<?php
    class SimplePlugin implements PluginInterface
    {

        public function register()
        {
            return array(
                array(
                    'hookId' => Plugins::ASSIGN_PAGE_DATA,
                    'methodName' => 'onAssignPageData'
                )
            );
        }

        public function onAssignPageData($parameters, &$data)
        {
            if ($parameters['templateId'] == 'simplePage') {
                $parameters['smarty']->assign('foo', 'bar');
            }
        }
    }
?>
```

The class in the example above implements the interface **PluginInterface**. The only method this interface declares is the **register()**-method. It is expected to return an array of associative arrays. Each of this associative arrays represents exactly one hook. The value of the key **hookId** should match one of the available hooks. The value of the key **methodName** has to match the name of the corresponding method in the plugin's class. It is recommended to use the name of the hook, in camelCase, prefixed with *on* as the method's name. Every plugin class can register as many hooks as it needs to fulfill it's purpose.

**So what does the simple plugin do?**

At this point it does exactly nothing - because the system doesn't know about it and therefor doesn't load it. We have to edit the configuration first. To get our plugin loaded, registered and executed we need to add an entry to the configuration's "frontendPlugins"-array.

```php
system/custom/config/main.config.php
<?php return array(
    // [...]
    'frontendPlugins' => array(
        'simpleplugin' => array(
            'classFile' => APPLICATION_ROOT . 'system/custom/frontend/plugins/SimplePlugin.php',
            'className' => 'SimplePlugin'
        )
    )
    // [...]
); ?>
```

Every entry in the associative **frontendPlugins**-array consists of an uniqe ID for the plugin and an associative array with the keys **classFile** and **className** whose values should be self-explanatory.

The **backendPlugins**-array works exactly the same.

The plugin's IDs are useful if one wants to exchange a plugin from the core-system with a custom one. Just define a custom plugin with the same ID and it will be loaded instead of the one in the core-system. 

After editing the configuration our plugin should be loaded and the method **onAssignPageData()** should be called at the frontend as soon as any page is requested by the browser.

Let's have a closer look at the registered method:


```php
<?php
    // [...]
    public function onAssignPageData($parameters, &$data)
    {
        if ($parameters['templateId'] == 'simplePage') {
            $parameters['smarty']->assign('foo', 'bar');
        }
    }
    // [...]
?>
```

The method is passed two variables: an associative array called **$parameters** and a second variable which is called **$data** and is passed by reference (via the **&**-character).

The content of the **$parameters**-array depends on the nature of the registered hook. But most hooks pass parameters like *pageId*, *languageId* etc. All hooks which are called upon assignment of variables to the Smarty templates also pass a parameter called *smarty* which contains a reference to the smarty-object.

All hooks which enable the registered plugins to change data pass this data via the **$data**-variable. Because it is passed by reference the registered methods can make their changes directly to it. The return-values of the plugins' methods are in fact ignored. The value of **$data** may be *NULL* if there is no data to be changed.

Whenever a hook is called the CMS executes all registered plugins in the order they have been loaded by the configuration. If more than one plugin registers itself to a hook they are all called one after the other in the order defined by the configuration. If these plugins make changes to the same data, the order of execution might be of great importance.

In the case of our example the hook we registered is called exactly once per page and the variable **$data** is *NULL*. The **$parameters**-array contains some useful information though. For example we can test **$parameters['templateId']** to restrict the plugin to a specific page-template. And we can use  **$parameters['smarty']** to access the smarty-object. 