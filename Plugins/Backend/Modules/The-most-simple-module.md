# The most simple backend-module

A backend-module is a complete, self-contained unit within the CMS. Each backend-module resides in its own directory which contains:

1. a PHP-based template file (the *View*)
2. its own *public*-folder, containing any number of CSS-, image- and JavaScript-files
3. two *Controllers*: one descendant of **HtmlOutputController** and one descendant of **DataExchangeController**

After a backend-module has been installed by adding an entry to the **backendModules**-array in the configuration the user can open it at the backend via the *Modules*-tab. Each backend-module will be loaded into its own tab.

The example below is assumed to be located in its own sub-directory in *system/custom/backend/modules*. It can be used as a boilerplate for your own custom backend-modules.

First, the template file...

```php
system/custom/backend/modules/simple-module/simple-module.php

<!doctype html>
<!--[if lt IE 7]> <html class="no-js lt-ie9 lt-ie8 lt-ie7" lang="en"> <![endif]-->
<!--[if IE 7]>    <html class="no-js lt-ie9 lt-ie8" lang="en"> <![endif]-->
<!--[if IE 8]>    <html class="no-js lt-ie9" lang="en"> <![endif]-->
<!--[if gt IE 8]><!--> <html class="no-js" lang="en"> <!--<![endif]-->

    <head>

        <meta charset="utf-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
        <meta name="viewport" content="width=device-width">

        <title>A simple module</title>
        
        <link rel="stylesheet" href="<?php echo $var->publicUrl; ?>css/libs/bootstrap/css/bootstrap.min.css">
        <link rel="stylesheet" href="<?php echo $var->publicUrl; ?>css/style.css">
        <?php echo $var->additionalStylesheets; ?>
        <link rel="stylesheet" href="<?php echo $var->modulePublicUrl; ?>css/simple-module.css">
        
        <script src="<?php echo $var->publicUrl; ?>js/libs/modernizr.js"></script>
        <?php include(APPLICATION_ROOT . "system/core/backend/views/html-output/require-js-config.inc.php"); ?>
        <script data-main="<?php echo $var->modulePublicUrl; ?>js/simple-module.js" src="<?php echo $var->publicUrl; ?>js/libs/require.js"></script>

    </head>

    <body>

        <div class="pixelmanager-iframe-wrapper">
            <h1>Hello world!</h1>
            <div class="test-box">A box to test if the custom stylesheet is loaded</div>
            <button class="test-button">Click me!</button>
        </div>

    </body>

</html>
```

This file is fairly complex. Let's have a look at the details. The file defines a complete HTML-skeleton. As it is loaded into its own seperate iFrame (every tab in the CMS is a implemented as an iFrame) the module is responsible for everything it does - but also it is free to do everything it wants.

The example above loads the Bootstrap CSS-framework alongside the custom styles of the CMS. Additional stylesheets defined in the configuration are loaded by printing *$var->additionalStylesheets*. The last stylesheet which is loaded is the custom stylesheet of the module itself. The template-variable *$var->modulePublicUrl* can be used to print the URL of the module's own public folder. 

Then it gets a little more complicated. The module loads *[Modernizr.js](https://modernizr.com/)*. Then it includes *system/core/backend/views/html-output/require-js-config.inc.php*. This PHP-file prints all the HTML-code needed to load and configure *[Require.js](http://requirejs.org/)*, the JavaScript module loader used all-around the CMS' backend. The last JavaScript file loaded is the custom JavaScript of the module itself. It is not loaded directly but by using *Require.js* (and therefore it has to be a *Require.js*-compatible module).

The *public*-folder of the module is located (in this example) in *system/custom/backend/modules/simple-module/public*. It contains a CSS- and a JavaScript-file.

The stylesheet in this example only contains a simple test-case:

```css
system/custom/backend/modules/simple-module/public/css/simple-module.css
.test-box {
    background: #000;
    color: #fff;
    padding: 20px;
    margin: 20px 0;
}
```

The JavaScript module loaded by the template looks like this:

```javascript
system/custom/backend/modules/simple-module/public/js/simple-module.js
'use strict';
require(
[
    "jquery"
], 
function(
    $;
) {                                                         
    $(function() {
        $('.test-button').click(function(){
            console.log('The button of the simple module has been clicked!');
        });
    });
});
```

The example above defines a JavaScript module compatible to *Require.js*. For more information see [the documentation of Require.js](http://requirejs.org/). Because the template did include the necessary configuration for *Require.js* we can use jQuery just like we are used to. The inner part...

```javascript
$(function() {
    $('.test-button').click(function(){
        console.log('The button of the simple module has been clicked!');
    });
});
```

...uses jQuery to define a function which is executed when the DOM is ready. This function then defines a click-handler for the button we defined in the template. 

Please note that you do not have to use *Require.js*, *Bootstrap*, *Modernizr.js* or anything else. **A module is completely free to do anything within its iFrame.** But as it is recommended to maintain the look and feel of the CMS within modules im most cases the boilerplate code above is appropriate.

Now that we have all three parts of the *View* in place (HTML, CSS and JavaScript) we can deal with the *Controllers* of our module. The first is a descendant of the *HtmlOutputController*-class. It does not much on its own, everything it does it inherits from its parent class.

```php
system/custom/backend/modules/simple-module/SimpleModuleController.php
<?php
    class SimpleModuleController extends HtmlOutputController
    {
        public function defaultAction()
        {
        }
    }
?>
```

The second controller-class is a descendant of the class *DataTableExchangeController*. It does nothing in this example because we do not make use of the DataExchange module of the backend. But it needs to be present. 

```php
system/custom/backend/modules/simple-module/SimpleModuleDataExchangeController.php
<?php
    class SimpleModuleDataExchangeController extends DataTableExchangeController
    {
    }
?>
```

Last but not least we have to register our new module in the configuration.

```php
system/custom/config/main.config.php
<?php return array(
    'backendModules' => array(
        'simpleModule' => array(
            'name'                        => 'Simple Module',
            'url'                         => 'simple-module',
            'htmlOutputView'              => APPLICATION_ROOT . 'system/custom/backend/modules/simple-module/SimpleModule.php',
            'htmlOutputControllerFile'    => APPLICATION_ROOT . 'system/custom/backend/modules/simple-module/SimpleModuleController.php',
            'htmlOutputControllerClass'   => 'SimpleModuleController',
            'dataExchangeControllerFile'  => APPLICATION_ROOT . 'system/custom/backend/modules/simple-module/SimpleModuleDataExchangeController.php',
            'dataExchangeControllerClass' => 'SimpleModuleDataExchangeController',
            'publicFolderUrl'             => 'system/custom/backend/modules/simple-module/public/',
            'aclResourceId'               => 'SimpleModuleModule',
            'showInTabGroup'              => 'myModules',
            'position'                    => 1,
        ),
        // [...]
    ),
    'backendModulesTabGroups' => array(
        'myModules' => array(
            'caption'                     => 'My modules',
            'position'                    => 1,
        ),
        // [...]
    ),
    'showBackendModulesMenu'              => true,
    'showBackendModulesTab'               => true,
    // [...]
); ?>
```

This may look a bit complicated. But let's break it down. On the root level there are two keys: **backendModules** which contains a list of all installed backend-modules and **backendModulesTabGroups** which contains an optional list of groups to put the modules in. If you do not define any groups, all modules are automatically put into one group labeled *Common*. Both arrays are associative. The keys define the unique IDs of the modules/tabs.

Each item in the **backendModules**-array defines a set of (mandatory) key-value pairs as follows:

- **name**: the name of the module, used as the caption in the modules-tab (should be unique).
- **url**: The part URL of the module (has to be uniqe obviously). A module can be refered to like */admin/modules/[module URL]/[type]/[action]*
- **htmlOutputView**: the template file.
- **htmlOutputControllerFile** and **htmlOutputControllerClass**: specify a descendant of *HtmlOutputController*.
- **dataExchangeControllerFile** and **dataExchangeControllerClass**: specify a descendant of *DataExchangeController*.
- **publicFolderUrl**: absolute URL of the module's public folder.
- **aclResourceId**: an unique ID for the ACL-system which is used to determine which users are allowed to use the module
- **showInTabGroup**: the ID of the tab group the module should be part of.
- **position**: An arbitrary number to sort the modules within their group.

Each item in the **backendModulesTabGroups**-array defines a set of (mandatory) key-value pairs as follows:

- **caption**: The caption of the group.
- **position**: An arbitrary number to sort the groups within the modules-tab.

The **showBackendModulesMenu**- and **showBackendModulesTab**-keys control if the backend displays the modules in a submenu in the menu-bar and / or in the *Modules*-tab. Both are set to *false* by default, therefore we set them to *true* in our custom configuration.

# How to use the DataExchange-subsystem to make Ajax-calls

Most modules have to make Ajax-calls frequently. The CMS offers a little framework which builds upon jQuery's $.ajax()-function. The *DataExchange*-subsystem makes the following things transparent to the programmer:

- error handling
- logging in users who have been kicked out due to inactivity

The core-system uses the *DataExchange*-subsystem for all its Ajax-calls. It is highly recommended to use it in all custom backend-modules too. 

Building upon the simple module we created above we change the JavaScript-code like this:

```javascript
system/custom/backend/modules/simple-module/public/js/simple-module.js
'use strict';
require(
[
    "jquery"
], 
function(
    $;
) {                                                         
    $(function() {

        // get an unique ID and insert an invisible element to the body of the iFrame
        var requestCallBackId = parent.pixelmanagerGlobal.dataExchange.createCallbackItem('body', window.frameElement.id);

        // We now can bind an custom event to this element
        $("#" + requestCallBackId).on("success.pixelmanager", function(event, data){
            console.log('The request was successful!');
            console.log(data);
        });

        // If the DataExchange-subsystem was not able to fulfill the request, another event is triggered:
        $("#" + requestCallBackId).on("fail.pixelmanager", function(event){
            console.log('The request failed!');
        });

        // Click-handler for the button
        $('.test-button').click(function(){

            // Make the request
            parent.pixelmanagerGlobal.dataExchange.request(
                // A caption for the request-window
                'Our custom request',
                // The requested URL
                parent.pixelmanagerGlobal.baseUrl + 'admin/modules/simple-module/data-exchange/getsomething',
                // An key-value object with parameters which are posted to the controller
                {
                    'someParameter': 'Some data'
                },
                // The ID of the callback-element
                requestCallBackId,
                // The ID of the iFrame
                window.frameElement.id,
                // A reference to the current jQuery-object
                $
            );

        });

    });
});
```

Now we can create a function in the DataExchange-controller to handle the request:

```php
system/custom/backend/modules/simple-module/SimpleModuleDataExchangeController.php
<?php
    class SimpleModuleDataExchangeController extends DataTableExchangeController
    {
        public function getsomethingAction()
        {
            // Read the parameters
            $someParameter = Request::postParam('someParameter', null);

            // If a mandatory parameter is not set,
            // we should use the inherited function $this->error()
            if ($someParameter === null) {
                $this->error(self::RESULT_ERROR_BAD_REQUEST);
                return;
            }

            // We build an associative array with the data to return
            $data = array(
                'someReturnValue' => 'The data is automatically JSON-encoded',
                'anotherKey' => array(
                    'nested' => 'Deeply nested arrays are welcome',
                )
            );

            // If everything worked as expected we return
            // the requested data via the inherited function $this->success() 
            $this->success($data);
        }
    }
?>
```



