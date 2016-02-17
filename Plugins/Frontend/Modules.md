# Frontend-modules

Frontend-modules are another type of plugin. They are loaded and initiated once at startup and can then be used in the Smarty templates to insert some HTML-code at the place they are called.

For example the site's navigation can be inserted at any place as a nested <ul>-tag like this:

```
#!html
system/custom/frontend/templates/pages/simple-page.tpl
<!-- [...] -->
<div class="navigation">
    {module id="navigation" page=$pageId language=$languageId onlyactive=false}
</div>
<!-- [...] -->
```

The module gets passed the three parameters *page*, *language* and *onlyactive* as an associative array and a reference to the current Smarty-object. It returns a string with the sites's tree-structure as a nested <ul>-list. The return-value of the method is inserted into the template.

Frontend-modules are classes which implement the interface **FrontendModuleInterface** (declared in *system/core/library/FrontendModuleInterface.php*).

The interface defines two methods:

- **init($config)**: this method is called once after the creation of the class, the parameter **$config** is passed the optional configuration for the module.

- **output($params, $smarty)**: this method is called whenever the module is used in the Smarty template. The parameter **$params** contains an associative array with the parameters passed in the template. The parameter **$smarty** is a reference to the Smarty-object.

Usually a module is implemented as a sub-class of **FrontendModule** (declared in *system/core/library/FrontendModule.php*).

A simple example:

```
#!php
system/custom/frontend/modules/SimpleModule.php
<?php
    class SimpleModule extends FrontendModule
    {
        public function output($params, $smarty)
        {
            $test = $this->getStringParam($params, 'test', '');
            return('<div class="test">' . $test . '</div>');
        }
    }
?>
```

But before we can use it in any template we have to tell the CMS to load it by adding an entry to the **frontendModules**-array in the configuration.

```
#!php
system/custom/config/main.config.php
<?php return array(
    // [...]
    'frontendModules' => array(
        'simplemodule' => array(
            'classFile' => APPLICATION_ROOT . 'system/custom/frontend/modules/SimpleModule.php',
            'className' => 'SimpleModule'
        )
    )
    // [...]
); ?>
```

Now we could call this module in a template by writing something like this:

```
#!html
<!-- [...] -->
{module id="simplemodule" test="Some string..."}
<!-- [...] -->
```

The output in the browser should be this:

```
#!html
<!-- [...] -->
<div class="test">Some string...</div>
<!-- [...] -->
```

For more complex modules it might be a good idea to put the HTML-code into it's own seperate template-file. The recommended place for module-templates is the directory *system/custom/frontend/templates/modules*.

To render a template you can use the module's inherited method **renderTemplate($templateName, $data = array())**. Where **$templateName** is the file-name of the requested template (without the extension!), **$data** can be an associative array with variables to assign to the template.