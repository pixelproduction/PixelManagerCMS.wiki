[TOC]

# DataEditor plugins

The DataEditor is a core part of the backend. Whenever the user opens a page for editing this jQuery-plugin is used to edit the multi-lingual nested data. Every field in the data-structure has a **type**. Every type is implemented as a DataEditor-plugin. 

The plugins are implemented as anonymous function which register objects in the scope **$.fn.dataEditorPlugins**. The registered objects must contain a number of mandatory methods.

You can use the following boilerplate code to write your own custom DataEditor-plugin:

```
#!JavaScript
system/custom/backend/public/js/plugins/data-editor-plugins/my-custom-plugin.js
(function($){
    'use strict';
    if (typeof($.fn.dataEditorPlugins) == 'undefined') {
        $.fn.dataEditorPlugins = {};
    }
    $.fn.dataEditorPlugins.myCustomPlugin = function( method ) {
        return {
            init: function() {},
            insertHtml: function(containerId, data, assignedParameters) {},
            bindEvents: function(containerId, assignedParameters, eventNamespace) {},
            unbindEvents : function(containerId, assignedParameters, eventNamespace) {},
            getData: function(containerId, assignedParameters) {},
            getRowHtml: function(data, assignedParameters) {},
            beforeMove: function(containerId, assignedParameters, eventNamespace) {},
            afterMove: function(containerId, assignedParameters, eventNamespace) {},
            sortCompareValues: function(value1, value2) {},
            getSortableValue: function(data, assignedParameters) {}
        };
    }
})(jQuery);
```

In the example above the name *myCustomPlugin* is used for the plugin. This name has to uniqe. It can be used as the value for the **type**-key in a field-definition in the data-structure.

As usual, before the plugin can be used we need to register it in the configuration. 

```
#!php
system/custom/config/main.config.php
<?php return array(
    // [...]
    'dataEditorPlugins' => array(
        'myCustomPlugin' => 'system/custom/backend/public/js/plugins/data-editor-plugins/my-custom-plugin.js',
    )
    // [...]
); ?>
```

Please note that this is the simple form. If it's necessary to load additional JavaScript- and/or CSS-files you can use an associative array instead of a simple string like this:

```
#!php
system/custom/config/main.config.php
<?php return array(
    // [...]
    'dataEditorPlugins' => array(
        'myCustomPlugin' => array(
            'file' => 'system/custom/backend/public/js/plugins/data-editor-plugins/my-custom-plugin.js',
            'additionalJavaScript' => array(
                '[absolute URL to JavaScript file]',
                '[...]'
            ),
            'additionalCSS' => array(
                '[absolute URL to CSS file]',
                '[...]'
            )
        )
    )
    // [...]
); ?>
```

In this case the **file**-key is mandatory while the keys **additionalJavaScript** and **additionalCSS** are optional and can be either a string (if you only want to load one file) or an array of strings (if you need to load multiple files). The given files are guranteed to be loaded before the plugin is executed the first time.

# How DataEditor-plugins work

Every plugin is loaded exactly once for each tab, no matter how many instances of the DataEditor jQuery-plugin are used in a tab. The **init()**-function is therefor called only once. The other functions may be called multiple times.

The DataEditor jQuery-plugin manages the overall structure of the user interface. It does all the heavy lifting regarding the multiple languages. A DataEditor-plugin only gets passed the data for one field, in one language at a time. Alongside the data for each call the plugin gets passed the ID of an empty HTML-container. It is expected to insert the DOM-structure of it's user interface into this container. A DataEditor-plugin should never change any DOM-elements outside it's own container.

It's important to understand that there is only one instance of the plugin. Most of it's functions are passed the ID of the container the DataEditor wants the plugin to work with. That means that the plugin has to tie all of it's internal data to the containers which they belong to. jQuery's [.data()](https://api.jquery.com/jquery.data/)-function is a suitable solution.

## The mandatory functions

### init()

Is called once after the plugin has been loaded. It can be used to prepare data, load resources etc.

### insertHtml(containerId, data, assignedParameters)

Is called when the DataEditor wants the plugin to create the the DOM-structure of the user interface for a field. The parameter **containerId** contains the uniqe ID of an empty DOM-element. **data** contains the current data of the field for a single language. **assignedParameters** contains the content of the **parameters**-array as defined in the data-structure. This function is not expected to return anything.

### bindEvents(containerId, assignedParameters, eventNamespace)

Is called after the DOM-structure of a field has been created by a call to **insertHtml**. If the plugin needs to bind events to any of the DOM-elements it created then this is the place to do it. **containerId** and **assignedParameters** are the same as in **insertHtml**. **eventNamespace** contains an uniqe ID which can be used as the jQuery event-namespace (for an explanation see [http://api.jquery.com/on/](http://api.jquery.com/on/)). This function is not expected to return anything.

### unbindEvents(containerId, assignedParameters, eventNamespace)

The conterpart to **bindEvents**. Is called before the DOM-container of a field is destroyed. If the plugin bound any events or loaded any resources bound to a specific field this is the place to unbind / free / destroy it. The parameters are exactly the same as for **bindEvents**. This function is not expected to return anything.

### getData(containerId, assignedParameters)

Is called when the DataEditor is asked to return the current state of it's data. The parameters are the same as for **insertHtml** (minus the **data**-parameter of course). This function is expected to return the current data of the field refered to by **containerId**. The return value may be a scalar, an array or a key-value object. It is required to be JSON-compatible. 

### getRowHtml(data, assignedParameters)

Is called when the DataEditor wants to display the data of a field in a table-row. Usually that happens if the field is part of an array of fields. The function is expected to return a string with the data of the field (passed in the parameter **data**) as HTML-code ready to be inserted into a HTML table-cell. 

### beforeMove(containerId, assignedParameters, eventNamespace)

Is called before the container of a field is re-created (that may happen whenever the user moves elements around). Usually this function is not needed. In some cases (I'm looking at you, TinyMCE) it may be necessary destroy and recreate objects, rebind events etc. upon re-creation of the DOM-container.

### afterMove(containerId, assignedParameters, eventNamespace)

The counterpart to **beforeMove**, is called after re-creation of the DOM-container.

### sortCompareValues: function(value1, value2)

Called whenever the DataEditor needs to sort an array of fields. The return value is expected to be **-1** if *value1* is smaller than *value2*, **0** if both values are the same or **1** if *value1* is greater than *value2*.

### getSortableValue(data, assignedParameters)

This function is not used by the DataEditor itself. It may be called by descendants of the DataTable-object (*system/core/backend/public/js/modules/data-tables.js*). The function is expected to return a string suited to be sorted alphabetically. If the data of the plugin is not sortable in any practical way it may return an empty string.

## Handling default values for the assigned parameters

Many of the functions mentioned above get passed the parameter **assignedParameters**.  It contains a key-value object which is a copy of the **parameters**-array in the field's definition in the data-structure. To make things easy for the developers responsible for the templates and data-structure it is recommended to keep all parameters optional. The following example shows how this can be achived using the [jQuery.extend()](https://api.jquery.com/jquery.extend/)-function.

```
#!JavaScript
(function( $ ){
    
    'use strict';
    
    if (typeof($.fn.dataEditorPlugins) == 'undefined') {
        $.fn.dataEditorPlugins = {};
    }

    $.fn.dataEditorPlugins.myCustomPlugin = function( method ) {
        
        var defaultParameters = {
            param1: 'some value',
            param2: 99,
            param3: null,
            param4: {
                nestedParam1: 'it is possible to have nested parameters',
                nestedParam2: {
                    deeplyNestedParam1: 'maybe a little over the top'
                }
            }
        };

        return {

            insertHtml : function(containerId, data, assignedParameters) {  
                
                // Here the magic happens
                var parameters = {};
                $.extend(parameters, defaultParameters, assignedParameters);

                // This will return the value if set or 'some value' at default
                console.log(parameters.param1);

                // This also will always work wether assignedParameters is empty or not
                console.log(parameters.param4.nestedParam2.deeplyNestedParam1);
            },

            // [...]

        };
    }
})( jQuery );
```

## Assigning the data of a field to the corresponding container

As mentioned above it's necessary to assign the data associated with a field to it's DOM-container. Because the plugin's functions have only the ID of the container to keep track of a field's state. The following example shows how this can be achived with the [jQuery.data()](https://api.jquery.com/jquery.data/)-function.

```
#!JavaScript
(function( $ ){
    
    'use strict';
    
    if (typeof($.fn.dataEditorPlugins) == 'undefined') {
        $.fn.dataEditorPlugins = {};
    }

    $.fn.dataEditorPlugins.myCustomPlugin = function( method ) {
        
        return {

            insertHtml : function(containerId, data, assignedParameters) {  
                
                // Assign a value to the DOM-container
                $('#' + containerId).data('foo', 'bar');

            },

            bindEvents: function(containerId, assignedParameters, eventNamespace) {

                // Retrieve the value
                var foo = $('#' + containerId).data('foo');

                // Should print 'bar'
                console.log(foo);

            },

            // [...]

        };
    }
})( jQuery );
```

## Binding and unbinding events

The following example shows how to create button, bind a function to the click-event, and unbind the event using the event-namespace.

```
#!JavaScript
(function( $ ){
    
    'use strict';
    
    if (typeof($.fn.dataEditorPlugins) == 'undefined') {
        $.fn.dataEditorPlugins = {};
    }

    $.fn.dataEditorPlugins.myCustomPlugin = function( method ) {
        
        return {

            insertHtml : function(containerId, data, assignedParameters) {  
                
                // Insert a button into the DOM-container
                $('#' + containerId).append('<button class="a-custom-class-for-the-button">Click me!</button>');

            },

            bindEvents: function(containerId, assignedParameters, eventNamespace) {

                // Bind a handler to the click-event
                $('#' + containerId).on('click.' + eventNamespace, '.a-custom-class-for-the-button', function(event){
                    console.log('The button was pushed');
                });

            },

            unbindEvents : function(containerId, assignedParameters, eventNamespace) {

                // Unbind all events using the given namespace
                $('#' + containerId).off('.' + eventNamespace);
            },

            // [...]

        };
    }
})( jQuery );
```
