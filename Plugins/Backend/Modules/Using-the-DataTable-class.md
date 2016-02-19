# Introduction

The CMS was created around the idea of *pages*. But not everything fits this idea. Product data-bases for example or any kind of *list* which hold data that is displayed at more than one page. Maybe sorted and filtered using user-defined criteria. 

For everything that can be stored as list of homogeneous items the CMS has a feature called a *DataTable*. It provides you with a set of classes which are designed to work together in a custom backend-module.

A backend-module deriving from these classes will provide the user with a sortable list of items containing the fields you defined. For better overview the fields can be grouped into tabs. The data will be stored in a database-table administered by you. Every item in the list is stored as a row in the table. Every field of the item corresponds to one column in that row. 

On the server side the following classes located in *system/core/library* can be derived for use in a custom backend-module:

- *DataTable*
- *DataTableExchangeController*

On the client side the module *data-table* found in *system/core/backend/public/js/modules/data-table.js* returns an object which can be used in conjunction with the classes mentioned above.

These files will do most of the heavy lifting for you. In the simplest case you just provide a list with the necessary fields. In more complex cases it may be necessary to overwrite some of the inherited functions of the *DataTable*-class. But all files of the *DataTable*-feature including the JavaScript code were developed with this possibility in mind. Therefore the methods were written as fine-grained as possible. 

# Limitations of *DataTable*

**An important warning:** The *DataTable*-feature was (like the whole CMS) developed with small websites / small business owners in mind. It is not capable of managing big data sets. If you have up to a couple of hundred items in the list - fine. If you have a couple of thousand items in the list - not so much. At the backend all rows of the database-table are loaded up front. Too many items will cause long loading time. At the frontend PHP´s array-sorting functions are used because of the complex translation-capabilities which defy the use of MySQL´s ORDER BY-directive. In our experience everything up to 500 to max. 1000 rows are fine. If you need more you will have to look for another solution.

# A simple example

In this example we will create custom backend-module based on the *DataTable*-feature. For the sake of simplicity we will only use two simple text-fields which are not translatable. 

In the first step you need to create database-table with two columns of the type *text* and one auto-incremented column called *id*. The *id*-column is mandatory for all modules which are derived from *DataTable*.

You can use the following SQL-code to create the table for the example:

```sql
CREATE TABLE IF NOT EXISTS `pm_datatable_example` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `textfield1` text CHARACTER SET utf8,
  `textfield2` text CHARACTER SET utf8,
  PRIMARY KEY (`id`)
);
```

The file-structure of our new backend-module looks like this:

```
> system
    > custom
        > backend
            > modules
                > datatable-example
                    > public
                        > js
                            data-table.js
                    datatable-example.php
                    DataTableExampleController.php
                    DataTableExampleDataExchangeController.php
        > library
            DataTableExample.php

```

Our *model* which will be used both at the frontend and the backend is located in the *system/custom/library*-folder. It's a class derived from *DataTable* (located in *system/core/library/DataTable.php*).

```php
system/custom/library/DataTableExample.php
<?php
    class DataTableExample extends DataTable
    {
        public function __construct()
        {
            // Important: Call the inherited constructor
            parent::__construct();

            // The name of database-table we want to use (without the prefix)
            $this->setDbTable('datatable_example');
            
            // The fields we like to define, the IDs map to the column names of the table
            $this->setFields(
                array(
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'textfield1',
                        'caption' => 'Text-field 1',
                        'untranslatable' => true,
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'textfield2',
                        'caption' => 'Text-field 2',
                        'untranslatable' => true,
                        'parameters' => array(),
                    ),
                )
            );

            // The fields we would like to show in the main list
            $this->setColumns(
                array(
                    array(
                        'id' => 'textfield1',
                        'caption' => 'Text-field 1',
                    ),
                    array(
                        'id' => 'textfield2',
                        'caption' => 'Text-field 2',
                    ),
                )
            );

            // Important for this example: We do not make use of the translation-table
            // (this feature will be explained later in this chapter)
            $this->setLanguagesConfig(null);
        }
    }
?>
```

In this simple example we only overwrite the constructor to tell the class which database-table to use and which fields to define. It's important to call the inhertited constructor so it can set up everything we didn't.

The fields passed to *setFields()* looks basically the same like the field-definitions used in the data-structure of the page- and element-templates. There is one important additional key: *dbFieldType*. For the use in a descendant of *DataTable* this key is mandatory. Its purpose is mapping the types of the database-table columns to the types available in PHP.

**dbFieldType** can be one of the following values:

- string
- int
- float
- boolean

In most cases *string* is appropriate. 

The folder of our new backend-module contains a couple of files. First, the *view* (a PHP template-file):

```php
system/custom/backend/modules/datatable-example/datatable-example.php
<!doctype html>
<!--[if lt IE 7]> <html class="no-js lt-ie9 lt-ie8 lt-ie7" lang="en"> <![endif]-->
<!--[if IE 7]>    <html class="no-js lt-ie9 lt-ie8" lang="en"> <![endif]-->
<!--[if IE 8]>    <html class="no-js lt-ie9" lang="en"> <![endif]-->
<!--[if gt IE 8]><!--> <html class="no-js" lang="en"> <!--<![endif]-->
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
    <title>DataTable Example</title>
    <meta name="viewport" content="width=device-width">
    <link rel="stylesheet" href="<?php echo $var->publicUrl; ?>css/libs/bootstrap/css/bootstrap.min.css">
    <link rel="stylesheet" href="<?php echo $var->publicUrl; ?>css/libs/jquery-ui/jquery-ui.css">
    <link rel="stylesheet" href="<?php echo $var->publicUrl; ?>css/libs/data-tables/css/jquery.dataTables.css">
    <link rel="stylesheet" href="<?php echo $var->publicUrl; ?>css/style.css">
    <?php echo $var->additionalStylesheets; ?>
    <script src="<?php echo $var->publicUrl; ?>js/libs/modernizr.js"></script>
    <?php include(APPLICATION_ROOT . "system/core/backend/views/html-output/require-js-config.inc.php"); ?>
    <script data-main="<?php echo $var->modulePublicUrl; ?>js/datatable-example.js" src="<?php echo $var->publicUrl; ?>js/libs/require.js"></script>
</head>
<body>
    <div class="pixelmanager-iframe-wrapper"></div>
</body>
</html>
```

As most of the HTML-code will be generated on-the-fly by the JavaScript-code this file only defines a HTML-skeleton which loads a bunch of CSS- and JavaScript-files. It's very similar to the template used in the previous chapter. The only difference is that it loads the additional CSS file *system/core/backend/public/css/libs/data-tables/css/jquery.dataTables.css* which contains the necessary styles for the *DataTable*-feature. 

It loads the JavaScript-file in the public folder of our custom backend-module:

```javascript
system/custom/backend/modules/datatable-example/public/js/datatable-example.js
'use strict';
require(
[
    "jquery",
    "modules/translate",
    "modules/data-table",
    "modules/modal-popup"
], 
function(
    $, translate, DataTable, modalPopup
) {
    $(function() {

        // Create a new instance of the DataTable-object
        // we pass the URL as the first parameter, the same we will define in the configuration
        // the second parameter is a jQuery-selector for the container-element
        var ExampleDataTable = new DataTable('datatable-example', '.pixelmanager-iframe-wrapper');

        // The inerited init()-function triggers the creation of the necessary DOM-elements
        // into the container-element we passed to the constructor above
        ExampleDataTable.init();

    });
});
```

This module loads the necessary modules (most importantly the DataTable-module). It creates a new instance of the DataTable-object returned by the loaded DataTable-module and passes the necessary parameters to the constructor. After a call to the inherited method *init()* everything is handled by the inherited functionality.

Now the only things still missing are the two *controllers*. First, a descendant of *HtmlOutputController*:

```php
system/custom/backend/modules/datatable-example/DataTableExampleController.php
<?php
    class DataTableExampleController extends HtmlOutputController
    {
        public function defaultAction()
        {
        }
    }
?>
```

Nothing special here, it inherits everything needed vom *HtmlOutputController*. Second, a descendant of *DataTableExchangeController*:

```php
system/custom/backend/modules/datatable-example/DataTableExampleDataExchangeController.php
<?php
    class DataTableExampleDataExchangeController extends DataTableExchangeController
    {
        public function __construct()
        {
            $data_table = new DataTableExample();
            $this->setDataTable($data_table);
        }
    }
?>
```

Here, too, most of the functionality is inherited. The constructor creates a new instance of the class we defined in the first file and passes the instance to the inherited method *setDataTable()* which connects the controller with the model.

Now we have all our files in place. The only thing left to do is registering the new backend-module in the configuration:

```php
system/custom/config/main.config.php
<?php return array(
    'backendModules' => array(
        'dataTableExample' => array(
            'name'                        => 'DataTable Example',
            'url'                         => 'datatable-example',
            'htmlOutputView'              => APPLICATION_ROOT . 'system/custom/backend/modules/datatable-example/DataTableExample.php',
            'htmlOutputControllerFile'    => APPLICATION_ROOT . 'system/custom/backend/modules/datatable-example/DataTableExampleController.php',
            'htmlOutputControllerClass'   => 'DataTableExampleController',
            'dataExchangeControllerFile'  => APPLICATION_ROOT . 'system/custom/backend/modules/datatable-example/DataTableExampleDataExchangeController.php',
            'dataExchangeControllerClass' => 'DataTableExampleDataExchangeController',
            'publicFolderUrl'             => 'system/custom/backend/modules/datatable-example/public/',
            'aclResourceId'               => 'DataTableExampleModule',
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

# How to make the example multi-lingual

In order to make translations possible we need a second database-table which stores one row per language per item. You can use the following MySQL-code to create such a table:

```sql
CREATE TABLE IF NOT EXISTS `pm_datatable_example_translations` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `row-id` int(11) DEFAULT NULL,
  `language-id` text,
  `multiLingualTextfield` text,
  PRIMARY KEY (`id`)
) DEFAULT CHARSET=utf8;
```

The name of the new table is expected to be the same as the first, but with "_translations" added to the end. The three columns *id*, *row-id* and *language-id* are mandatory (and need to be typed exactly as stated above). The fourth column in the example will store the actual data of the new field we define in the updated *DataTableExample*-class below:

```php
system/custom/library/DataTableExample.php
<?php
    class DataTableExample extends DataTable
    {
        public function __construct()
        {
            // Important: Call the inherited constructor
            parent::__construct();

            // The name of database-table we want to use (without the prefix)
            $this->setDbTable('datatable_example');

            // The fields we like to define, the IDs map to the column names of the table
            $this->setFields(
                array(
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'textfield1',
                        'caption' => 'Text-field 1',
                        'untranslatable' => true,
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'textfield2',
                        'caption' => 'Text-field 2',
                        'untranslatable' => true,
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'multiLingualTextfield',
                        'caption' => 'Multi-lingual',
                        'parameters' => array(),
                    ),
                )
            );

            // The fields we would like to show in the main list
            $this->setColumns(
                array(
                    array(
                        'id' => 'textfield1',
                        'caption' => 'Text-field 1',
                    ),
                    array(
                        'id' => 'textfield2',
                        'caption' => 'Text-field 2',
                    ),
                    array(
                        'id' => 'multiLingualTextfield',
                        'caption' => 'Multi-lingual',
                    ),
                )
            );
        }
    }
?>
```

In contrast to the first example we defined a third text-field, but this time without the *untranslatable*-key. Please note that we removed the call to *$this->setLanguagesConfig(null)*. The inherited constructor now copies the language configuration from the main configuration file.

Now the new third text-field is translatable. For each used language the system will create a row in the translation-table. 

# How to use tabs

If you define a lot of fields it can quickly get confusing for the user. To create a clean user interface you can use tabs to split the fields into logical groups. Take look at the next example: 

```php
system/custom/library/DataTableExample.php
<?php
    class DataTableExample extends DataTable
    {
        public function __construct()
        {
            // Important: Call the inherited constructor
            parent::__construct();

            // The name of database-table we want to use (without the prefix)
            $this->setDbTable('datatable_example');

            // The fields we like to define, the IDs map to the column names of the table
            $this->setFields(
                array(
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'textfield1',
                        'caption' => 'Text-field 1',
                        'untranslatable' => true,
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'textfield2',
                        'caption' => 'Text-field 2',
                        'untranslatable' => true,
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'multiLingualTextfield',
                        'caption' => 'Multi-lingual',
                        'parameters' => array(),
                    ),
                )
            );

            // Set up the tabs
            $this->setEditorTabs(
                array(
                    array(
                        'id' => 'firstTab',
                        'caption' => 'First tab',
                        'fields' => array(
                            'textfield1', 'textfield2',
                        )
                    ),
                    array(
                        'id' => 'secondTab',
                        'caption' => 'Second tab',
                        'fields' => array(
                            'multiLingualTextfield',
                        )
                    ),
                )
            );

            // The fields we would like to show in the main list
            $this->setColumns(
                array(
                    array(
                        'id' => 'textfield1',
                        'caption' => 'Text-field 1',
                    ),
                    array(
                        'id' => 'textfield2',
                        'caption' => 'Text-field 2',
                    ),
                    array(
                        'id' => 'multiLingualTextfield',
                        'caption' => 'Multi-lingual',
                    ),
                )
            );
        }
    }
?>
```

The method *setEditorTabs()* is passed an array with tabs. For each tab an associative array defines the three keys *id*, *caption* and *fields* where the last is an array containing the IDs of the desired fields. This array also defines the sort-order of the fields within the tab.

# How to output the data at the frontend

The most flexible way to output the data from a *DataTable*-module is to write a plugin which creates an instance of the *DataTable*-descendant and then use this instance to do whatever is necessary. But sometimes you only want to display all items of an list in a particular order. Or you have the IDs of some items you want to display and only need to load them and assign them to the template.

For such cases you can use some Smarty-plugins built into the CMS. 

A simple example:

```
#!smarty
system/custom/frontend/templates/pages/standard.tpl
{block name=content append}
    {$content}
    {getDataTableAllRows var="allRows" class="DataTableExample"}
    {debug}
{/block}
```

In this example we use the Smarty-plugin *getDataTableAllRows* (defined in *system/core/frontend/plugins/smarty/function.getdatatableallrows.php*) to load all items of our example-module. This plugin expects two mandatory parameters: *var* defines a new template variable, *class* is passed the name of the class to instantiate (the class has to be a descendant of *DataTable*). It then creates an instance of the desired class, calls its *getAllRowsForFrontend()*-method and assigns the result to the template using the name passed in the *var*-parameter. 

If you take a look at the output of *{debug}* you should see an array with the name *allRows* which contains all rows of the database-table.

Besides *getDataTableAllRows* there are *getDataTableRow* to get one item by its ID, *getDataTableSomeRows* to get some, but not all, items of the list and last but not least *getDataTableSearchResult* to get all items which contain a certain string. Please see the Reference for details.

## Sorting arrays

Often it is necessary to display the content of a list in an sorted order. You can use the modifier *sortDataTableRows* to accomplish this. An example:

```
#!smarty
system/custom/frontend/templates/pages/standard.tpl
{block name=content append}
    {$content}
    {getDataTableAllRows var="allRows" class="DataTableExample"}
    {$test = $allRows|@sortDataTableRows:'textfield2':'asc'}
    {debug}
{/block}
```

The modifier takes two parameters: the name of the column to sort by and the sort-order (*asc* or *desc*). You have to prefix the name of the modifer with *@* so Smarty applies the modifier to the array itself and not to every element of the array as it does by default. The modifier expects the column-rows to be strings and sorts the array alphabetically using PHP´s *usort()*-function in conjunction with *strnatcasecmp()*.

# How to use the *autoMagic* feature

Whenever data from a *DataTable*-based module has to be displayed at the frontend the content of the database-table is displayed more or less as it is stored. No processing happens. Thats fine for simple text-fields like in the examples above. But what about internal links, the content of WYSIWYG editors, images? All these fields need some kind of processing before displaying them. Usually the modifier-stack called by the page-builder class handles this. The most processing is needed by image-fields - because the actual images need to be stored somewhere when the user clicks the save-button.

Let's take a look at the next example:

```php
system/custom/library/DataTableExample.php
<?php
    class DataTableExample extends DataTable
    {
        public function __construct()
        {
            // Important: Call the inherited constructor
            parent::__construct();

            // The name of database-table we want to use (without the prefix)
            $this->setDbTable('datatable_example');

            // The fields we like to define, the IDs map to the column names of the table
            $this->setFields(
                array(
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'textfield1',
                        'caption' => 'Text-field 1',
                        'untranslatable' => true,
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'textfield2',
                        'caption' => 'Text-field 2',
                        'untranslatable' => true,
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'multiLingualTextfield',
                        'caption' => 'Multi-lingual',
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'image',
                        'dbFieldType' => 'string',
                        'autoMagic' => true, // this makes the magic happen :-)
                        'id' => 'image',
                        'caption' => Translate::get('Image'),
                        'parameters' => array(
                            'maxWidth' => 400,
                            'maxHeight' => 400,
                            'additionalSizes' => array(
                                array(
                                    'id' => 'popup'
                                )
                            )
                        ),
                    ),
                )
            );

            // The fields we would like to show in the main list
            $this->setColumns(
                array(
                    array(
                        'id' => 'textfield1',
                        'caption' => 'Text-field 1',
                    ),
                    array(
                        'id' => 'textfield2',
                        'caption' => 'Text-field 2',
                    ),
                    array(
                        'id' => 'multiLingualTextfield',
                        'caption' => 'Multi-lingual',
                    ),
                    array(
                        'id' => 'image',
                        'caption' => 'Image',
                    ),
                )
            );

            // Set up a folder relative to /user-data/ to store the images in
            $this->setImageFolder('datatable-example/');
        }
    }
?>
```

In order for this example to work you need to add a new column *image* (typed as *text*) to the database-table. In fact to the table which stores the translated rows as we defined the image as translatable. 

Now you should be able to insert images which are stored automatically in *user-data/database-example/*. The *DataTable*-class will create a subfolder for each entry in the list with the ID of the database-table row as the name of the folder. The content of the folder passed to *setImageFolder()* is administered automatically - the file-names of the images are guaranteed to be uniqe, unused old images will be deleted automatically.

If you take a look at the stored values in the database you will see that the data of the image-field is stored as JSON-encoded strings in the database. The *DataTable*-class will store the data of complex fields as JSON-encoded strings. All fields which return a single string-value (like the SingleLineText, MultiLineText, and the WYSIWYG-editors) will be stored "as is".

## Arrays of fields

An array of fields can also be defined as *autoMagic*. All of it's sub-fields will be handled as *autoMagic* also. Please note that for the use in a *DataTable*-based module you have to define the array as *untranslatable* and need to set the *dbFieldType* to *string*.

The complete content of the array will be stored as one single JSON-encoded string. If you want to store the items in a sperate database-table you will need to handle this by yourself. 

Let's take a look at a more complex *autoMagic*-example:

```php
system/custom/library/DataTableExample.php
<?php
    class DataTableExample extends DataTable
    {
        public function __construct()
        {
            // Important: Call the inherited constructor
            parent::__construct();

            // The name of database-table we want to use (without the prefix)
            $this->setDbTable('datatable_example');

            // The fields we like to define, the IDs map to the column names of the table
            $this->setFields(
                array(
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'textfield1',
                        'caption' => 'Text-field 1',
                        'untranslatable' => true,
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'textfield2',
                        'caption' => 'Text-field 2',
                        'untranslatable' => true,
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'multiLingualTextfield',
                        'caption' => 'Multi-lingual',
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'array',
                        'dbFieldType' => 'string', // The array will be stored as an JSON-encoded string
                        'autoMagic' => true,       // All sub fields have autoMagic => true automatically
                        'untranslatable' => true,  // The array itself cannot be translatable
                        'id' => 'imageGallery',
                        'caption' => 'Image gallery',
                        'parameters' => array(
                            'columns' => array(
                                array(
                                    'caption' =>'Image',
                                    'fieldId' => 'image'
                                ),
                                array(
                                    'caption' =>  'Alt text',
                                    'fieldId' => 'altText'
                                ),
                                array(
                                    'caption' =>  'Title',
                                    'fieldId' => 'title'
                                ),
                            ),
                            'fields' => array(
                                array(
                                    'type' => 'image',
                                    'id' => 'image',
                                    'caption' => 'Image',
                                    'parameters' => array(
                                        'maxWidth' => 400,
                                        'maxHeight' => 400,
                                        'additionalSizes' => array(
                                            array(
                                                'id' => 'popup'
                                            )
                                        )
                                    ),
                                ),
                                array(
                                    'type' => 'singleLineText',
                                    'id' => 'altText',
                                    'caption' => 'Alt text',
                                    'parameters' => array(),
                                ),
                                array(
                                    'type' => 'singleLineText',
                                    'id' => 'title',
                                    'caption' => 'Title',
                                    'parameters' => array(),
                                ),
                            )
                        )
                    ),
                )
            );

            // The fields we would like to show in the main list
            $this->setColumns(
                array(
                    array(
                        'id' => 'textfield1',
                        'caption' => 'Text-field 1',
                    ),
                    array(
                        'id' => 'textfield2',
                        'caption' => 'Text-field 2',
                    ),
                    array(
                        'id' => 'multiLingualTextfield',
                        'caption' => 'Multi-lingual',
                    ),
                )
            );

            // Set up a folder relative to /user-data/ to store the images in
            $this->setImageFolder('datatable-example/');
        }
    }
?>
```

You can now insert as many items in the *imageGallery*-array. In the frontend-templates you can use the Smarty-plugins mentioned above to load the array and display its contents. Everything works just like the fields and arrays of fields work in the page- and element-templates explained in the previous chapters - automagically :D

# How to connect two or more *DataTables* with each other

One quite complex but powerful feature of *DataTable*-based modules is the ability to connect an item of a list with an arbitrary number of items of another list. For example you have a list called *Products* holding information about products and a list called *ProductsKeywords* containing keywords. At the frontend you want to display a list of keywords. Whenever the user clicks on a keyword all products which have this particular keyword assigned to them should be displayed. So you need the possibility to assign the items of the *ProductsKeywords*-list to a product. 

To accomplish this connection we need an additional database-table wich stores pairs of IDs. Every row in this table represents the connection between one item of the first list and one item of the second list. 

You may use the next example to create such a table:

```sql
CREATE TABLE IF NOT EXISTS `pm_products_to_products_keywords` (
  `products-row-id` int(11) DEFAULT NULL,
  `products-keywords-row-id` int(11) DEFAULT NULL
);
```

The next two examples for the sake of brevity contain only the bare essentials.

```php
system/custom/library/Products.php
<?php
    class Products extends DataTable
    {
        public function __construct()
        {
            // Important: Call the inherited constructor
            parent::__construct();

            // The name of database-table we want to use (without the prefix)
            $this->setDbTable('products');

            // The fields we like to define, the IDs map to the column names of the table
            $this->setFields(
                array(
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'article-number',
                        'caption' => 'Article number',
                        'parameters' => array(),
                        'untranslatable' => true,
                    ),              
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'name',
                        'caption' => 'Name',
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'assignDataTableRows',
                        'dbFieldType' => 'string',
                        'autoMagic' => true,
                        'untranslatable' => true,
                        'id' => 'assigned-keywords',
                        'caption' => 'Keywords',
                        'connectionId' => 'ProductsKeywords',
                        'parameters' => array(
                            'dataTableClassName' => 'ProductsKeywords',
                        ),
                    ),
                )
            );

            // The fields we would like to show in the main list
            $this->setColumns(
                array(
                    array(
                        'id' => 'article-number',
                        'caption' => 'Article number',
                    ),
                    array(
                        'id' => 'name',
                        'caption' => 'Name',
                    ),
                )
            );

            // The content of the column with the passed ID is used for display in the assignment list
            $this->setAssignmentListColumnId('name');

            // Now we set up the connection to the class "ProductsKeywords"
            $this->setConnectedDataTables(
                array(
                    'ProductsKeywords' => array(
                        'dataTableClassName' => 'ProductsKeywords',
                        'dbTable' => 'products_to_products_keywords',
                        'dbKeySelf' => 'products-row-id',
                        'dbKeyForeign' => 'products-keywords-row-id',
                    ),
                )
            );
        }

    }
?>
```

```php
system/custom/library/ProductsKeywords.php
<?php
    class ProductsKeywords extends DataTable
    {
        public function __construct()
        {
            // Important: Call the inherited constructor
            parent::__construct();

            // The name of database-table we want to use (without the prefix)
            $this->setDbTable('products_keywords');

            // The fields we like to define, the IDs map to the column names of the table
            $this->setFields(
                array(
                    array(
                        'type' => 'singleLineText',
                        'dbFieldType' => 'string',
                        'id' => 'name',
                        'caption' => 'Name',
                        'parameters' => array(),
                    ),
                    array(
                        'type' => 'assignDataTableRows',
                        'dbFieldType' => 'string',
                        'autoMagic' => true,
                        'untranslatable' => true,
                        'id' => 'assigned-products',
                        'caption' => 'Products',
                        'connectionId' => 'Products',
                        'parameters' => array(
                            'dataTableClassName' => 'Products',
                        ),
                    ),
                )
            );

            // The fields we would like to show in the main list
            $this->setColumns(
                array(
                    array(
                        'id' => 'name',
                        'caption' => 'Name',
                    ),
                )
            );

            // The content of the column with the passed ID is used for display in the assignment list
            $this->setAssignmentListColumnId('name');

            // Now we set up the connection to the class "Products"
            $this->setConnectedDataTables(
                array(
                    'Products' => array(
                        'dataTableClassName' => 'Products',
                        'dbTable' => 'products_to_products_keywords',
                        'dbKeySelf' => 'products-keywords-row-id',
                        'dbKeyForeign' => 'products-row-id',
                    ),
                )
            );
        }
    }
?>
```

In the examples above you can see three new aspects. The first is the definition of a field of the type *assignDataTableRows*. **Important:** Please note that you need to define such fields as *autoMagic* as well as *untranslatable*. Otherwise the results will be unexpected. Also you need to define the *connectionId*. Last but not least it needs one mandatory entry in the *parameters*-array: *dataTableClassName* defines the *DataTable*-descendant which should be used to load the assignment-list at the backend. 

The second new aspect is the call to the inherited method *setAssignmentListColumnId()*. It defines which column should be displayed when the *assignDataTableRows*-field mentioned above creates an instance of the class to load the items to assign.

The third is the call to *setConnectedDataTables()* which is passed an array of connections. In this example only one is used but you may connect as many *DataTable*-descendants with each other as you like. 

Every connection is defined as an associative array with the ID of the connection as the key and another associative array as the value. The keys of the inner array are defined as follows (all keys are mandatory):

- **dataTableClassName**: the name of the class of the connected *DataTable*-descendant
- **dbTable**: the name of the database-table which stores the connections (as usual without the prefix)
- **dbKeySelf**: the name of the column which stores the ID of the elements of this *DataTable*-descendant
- **dbKeyForeign**: the name of the column which stores the ID of the elements of the connected *DataTable*-descendant

When implemented as in the examples above the backend-users will be able to assign keywords to products and vice versa.

*Hint:* It is possible to use the *assignDataTableRows*-field in page- and element-templates. So you could create (for example) a template which empowers the user to display a selection of products within any page of his website. JustWorks®™ :D

# Advanced features

Below we will touch briefly some advanced topics. Please note that working examples would go beyond the scope of this chapter. For details you can take a look at the source code of the *DataTable*-classes. Sadly, it's not documented - but quite readable, we think :D

## Custom data sources for fields

Sometimes the data of a field can not be stored as one column in the database-table. In such cases you can set the key *customDataSource* to *true* when defining the field. 

You then can overwrite the methods *getCustomDataSource()* and *saveCustomDataSource()* which get called for each field defined as custom  whenever an item is loaded or saved. This enables you to save the data of that field not in the database-table but wherever/however you need. 

## Query before creating, updating or deleting rows

If you need to be able to reject some change the user wants to make you can use the *Query*-functions of the *DataTable*-class. 

If you want for example to inspect the data of a new item before actually creating the new row in the database you need to do these two steps:

1. in the constructor call *$this->setQueryBeforeCreate(true)*
2. overwrite the method *queryCreateRow()*
3. inspect the data passed in *$data* and return *false* if you do not like what you see and want to cancel the creation process or *true* if everything is ok. You can use the method *setLastQueryErrorMessage()* to set an appropriate error message for the user.

The mechanisms for the *update*- and *delete*-actions are similar.

## Displaying error messages for CRUD actions

Sometimes things go wrong. And if they doe it is important to inform the user that something bad happend.
If you want to inform the user that for example it was impossible to create the new entry because the article-number the user provided already exists you could use:

```php
$this->setCrudMessage('Sorry, but this article-number is already in use', self::CRUD_MESSAGE_TYPE_ERROR);
```

After the controller finished its work the user will be presented with a nice red error message which tells him that his data was in fact NOT SAVED. And how he can solve the problem...

There are four different types of message with an appropriate color-code: CRUD_MESSAGE_TYPE_INFO (blue), CRUD_MESSAGE_TYPE_SUCCESS (green), CRUD_MESSAGE_TYPE_WARNING (orange) and CRUD_MESSAGE_TYPE_ERROR (red).

## How to extend the JavaScript-code

Inheritance in JavaScript works fundamentally different than in PHP for example. But nonetheless it is possible and often useful. So take a look at the next example to see how you can overwrite methods of the *DataTable*-object in JavaScript...

```javascript
'use strict';
require(
[
    "jquery",
    "modules/translate",
    "modules/data-table"
], 
function(
    $, translate, DataTable
) {                                                         
    $(function() {

        // Create a derived instance of the DataTable-object
        function DerivedDataTable(moduleUrl, containerSelector, languagesConfig){
            DataTable.apply(this, arguments)
        }
        DerivedDataTable.prototype = new DataTable();
        DerivedDataTable.constructor = DerivedDataTable;

        // Overwrite the method which controls the default sorting
        // Now on first display the list will be sorted descending by the second column
        DerivedDataTable.prototype.getDataTablesDefaultSorting = function() {
            return [[2, "desc"]];
        }

        // Overwrite the method which is called everytime a row is successfully saved
        DerivedDataTable.prototype.saveRowSuccess = function(event, data) {
            
            // but in this case we want to call the original, inherited method first
            DataTable.prototype.saveRowSuccess.apply(this, arguments);
            
            // now we can do some additional things...
            // [...]
        };

        // Sometimes it is necessary to edit the DOM-structure
        DerivedDataTable.prototype.insertHtml = function() {

            // First call the inherited functionality
            DataTable.prototype.insertHtml.apply(this, arguments);
            
            // Now make some interesting changes to the DOM, like removing the Add-button...
            $('#btn_add').remove();
        }
        
        // In the last step we create a new instance of the derived object...
        var InstanceOfDerivedDataTable = new DerivedDataTable('datatable-example', '.pixelmanager-iframe-wrapper');
        
        // ...and let the inherited code handle everything else
        InstanceOfDerivedDataTable.init();
    });
});
```

**Important to know**: The *DataTable*-object encapsulates the jQuery-plugin *DataTables* by SpryMedia Ltd. Version 1.9.4 of the plugin is used to be precise. Here you can find the documentation: https://datatables.net/docs/DataTables/1.9.4/DataTable.html
