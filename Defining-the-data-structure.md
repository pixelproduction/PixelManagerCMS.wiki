[TOC]

# Introduction

The data-structure is located in *system/custom/data-structure* and is the central piece of information for the CMS (alongside the configuration). It's important to know that the data-structure is solely defined in the *custom*-folder. The core-system does not define any standard structure.

The data-structure is divided into pages and elements. Every page and every element is defined as an associative array in it's own PHP-file. PHP provides the ability to return an array from any PHP-file like this:
```
#!php
<?php return array(1, 2, 3); ?>
```

# Fields

Fields are the smallest building blocks of the CMS. Every page and element can define an unlimited number of fields. Each field has an uniqe ID (unique within the element or page it is defined in). The ID is used as the key in the JSON files which the CMS stores the pages in. The content of the field is assigned to the Smarty-template at the frontend and the ID is used as the variable name. Therefor it is sensible to use camelCase for naming the fields otherwise you may have to use square brackets in the template to access the field's content. If the ID for example is "data-field" you would have to write "$['data-field']" to access the content in the template. If on the other hand the ID is "dataField" you can write "$dataField" to access the content.

Every field is defined as an associative array with at least these three mandatory keys:

- **type**: the ID of an DataEditor-plugin
- **id**: an user defined uniqe ID mentioned above
- **caption**: An user defined caption which is used for display at the backend

Some optional keys can be defined as follows:

- **parameters**: an array of parameters passed to the DataEditor-plugin (every plugin has it's own set of parameters which usually are all optional)
- **help**: a string for displaying a helpful hint at the backend
- **untranslatable**: a boolean, can be set to true to make the field not translatable

Simple example:

```
#!php
<?php return array(
    array(
        'type' => 'singleLineText',
        'id' => 'name',
        'caption' => 'Name'
    ),
    // [...]
); ?>
```

Advanced example:

```
#!php
<?php return array(
    array(
        'type' => 'image',
        'id' => 'portrait',
        'caption' => 'Portrait',
        'help' => 'An image of the person'
        'untranslatable' => true,
        'parameters' => array(
            'maxWidth' => 250,
            'maxHeight' => 500,
            'additionalSizes' => array(
                array(
                    'id' => 'popup',
                    'maxWidth' => 1000,
                    'maxHeight' => 1000
                )
            )
        )
    ),
    // [...]
); ?>
```

# Arrays of fields

The special field-type **array** is available to define arrays of fields. At the backend an array is displayed as a table. The columns are defined along with the fields in the **parameters**-array of the parent field. By default the user can sort the array by hand via the appropriate buttons at the backend. But it is possible to define one or more fields of the array as the sort key(s).

The **parameters**-array of the field must define at least these two mandatory keys:

- **columns**: an array containing associative arrays with the keys 
*caption* and *fieldId*. At least one column has to be defined.

- **fields**: an array defining the sub-fields.

In its most simple form an array of fields is defined as follows:

```
#!php
<?php return array(
    array(
        'type' => 'array',
        'id' => 'aSimpleArray',
        'caption' => 'A simple array',
        'parameters' => array(
            'columns' => array(
                array(
                    'caption' => 'Name',
                    'fieldId' => 'name'
                )
            ),
            'fields' => array(
                array(
                    'type' => 'singleLineText',
                    'id' => 'name',
                    'caption' => 'Name'
                )
            )
        )
    ),
    // [...]
); ?>
```

The example above defines an array with names, which are sortable by the user.
The optional **orderBy**-array can be used to define one or more of the sub-fields as the sort key(s). The **orderBy**-array itself can have the following keys:

- **fieldId**: the ID of the sub-field to sort by. This key is mandatory.

- **direction**: a string defining the sort-order. Possible values are: *asc* (ascending order) or *desc* (descending order). This key is optional and defaults to *asc*.

- **additional**: an array with additional fields to sort by. It consists of associative arrays with the keys *fieldId* and (optionally) *direction*.

A more advanced example including the **orderBy**-array:
```
#!php
<?php return array(
    array(
        'type' => 'array',
        'id' => 'aSlightlyLessSimpleArray',
        'caption' => 'A slightly less simple array',
        'parameters' => array(
            'columns' => array(
                array(
                    'caption' => 'First name',
                    'fieldId' => 'firstName'
                ),
                array(
                    'caption' => 'Last name',
                    'fieldId' => 'lastName'
                )
            ),
            'orderBy' => array(
                'fieldId'   => 'lastName',
                'direction' => 'asc',
                'additional' => array(
                    array(
                        'fieldId' => 'firstName',
                        'direction' => 'asc'
                    )
                )
            ),
            'fields' => array(
                array(
                    'type' => 'singleLineText',
                    'id' => 'firstName',
                    'caption' => 'First name'
                ),
                array(
                    'type' => 'singleLineText',
                    'id' => 'lastName',
                    'caption' => 'Last name'
                )
            )
        )
    ),
    // [...]
); ?>
```

The example above defines an array of Names devided into first- and last names. It is sorted alphabetically by the last name. If two persons share the same last name the first name is used to determine the sort-order.

**It is important to know** that at the frontend arrays are sorted on the fly subject to the current language. At the backend (which uses JavaScript for sorting) the sort order may differ from the actual output at the frontend (which uses PHP for sorting).

# Elements

An element consists of three parts:

**1)** A PHP-file which returns an array defining the fields (located in *system/custom/data-structure/elements*).

For example a element which allows the user to add a news-entry to a page:

```
#!php
system/custom/data-structure/elements/news.php
<?php return array(
    array(
        'type' => 'datePicker',
        'id' => 'date',
        'caption' => 'Date',
    ),
    array(
        'type' => 'singleLineText',
        'id' => 'headline',
        'caption' => 'Headline'
    ),
    array(
        'type' => 'multiLineText',
        'id' => 'text',
        'caption' => 'Text',
        'parameters' => array(
            'rows' => 2
        )
    )
); ?>
```

**2)** A Smarty template file (located in *system/custom/frontend/templates/elements*).

A simple template correspondent to the example above:

```
#!html
system/custom/frontend/templates/elements/news.tpl
<div class="element news-element">
    <h2>{$date|date:'d.m.Y'} - {$headline}</h2>
    <p>{$text|nl2br}</p>
</div>
```

**3)** An entry in the associative **elements**-array (located in *system/custom/data-structure/elements.php*).

For each element the array contains a key-value pair where the key defines the unique ID of the element and the value is an associative array with three mandatory keys:

- **name**: the name which is displayed at the backend.
- **structure**: the name of the PHP-file in the directory *system/custom/data-structure/elements*.
- **template**: the name of the Smarty template file in the directory *system/custom/frontend/templates/elements*.

An example correspondent to the examples above:

```
#!php
system/custom/data-structure/elements.php
<?php return array(
    // [...] 
    'newsEntry' => array(
        'name' => 'News entry',
        'structure' => 'news.php',
        'template' => 'news.tpl'
    ),
    // [...] 
); ?>
```

**It's important to know** that the ID of the element (*newsEntry* in the example above) is used in the JSON files the CMS stores the page's data in. So it must not be renamed after an user added some content using this element. The content the user saved would be lost otherwise.

# Pages (page templates)

Just like an element a page(-template) consists of three parts:

**1)** A PHP-file which returns a nested array defining the data-structure of the page (located in *system/custom/data-structure/pages*).

For example a simple page which defines a input for the page-title and an instance of the wysiwyg-editor TinyMCE for editing the page-content:

```
#!php
system/custom/data-structure/pages/simple-page.php
<?php return array(
    'page' => array(
        'type' => 'datablock',
        'caption' => 'Page',
        'fields' => array(
            array(
                'type' => 'singleLineText',
                'id' => 'title',
                'caption' => 'Page title'
            ),
            array(
                'type' => 'tinyMCE',
                'id' => 'content',
                'caption' => 'Page content'
            )
        )
    )
); ?>
```

**2)** A Smarty template file (located in *system/custom/frontend/templates/pages*).

A simple template correspondent to the example above:

```
#!html
system/custom/frontend/templates/pages/simple-page.tpl
<!DOCTYPE HTML>
<html>
    <head>
        <title>{$page.title}</title>
    </head>
    <body>
        {$page.body}
    </bod>
</html>
```

**3)** An entry in the associative **pages**-array (located in *system/custom/data-structure/pages.php*).
For each page the array contains a key-value pair where the key defines the unique ID of the page and the value is an associative array with three mandatory keys:

- **name**: the name which is displayed at the backend.
- **structure**: the name of the PHP-file in the directory *system/custom/data-structure/pages*.
- **template**: the name of the Smarty template file in the directory *system/custom/frontend/templates/pages*.

An example correspondent to the examples above:

```
#!php
system/custom/data-structure/pages.php
<?php return array(
    // [...] 
    'simplePage' => array(
        'name' => 'Simple page',
        'structure' => 'simple-page.php',
        'template' => 'simple-page.tpl'
    ),
    // [...] 
); ?>
```

**It's important to know** that the ID of the page-template (aka template-ID, *simplePage* in the example above) is used in the database table the CMS stores the page's properties in. So it must not be renamed after an user added some content using this page-template. The content the user saved would be lost otherwise.

## Data-blocks and containers

In contrast to elements which just define a list of fields page-tamplates introduce one additional layer: *content-blocks*. These blocks can be defined as either a **data-block** or a **container**. A page can contain an unlimited number of content-blocks.

A **data-block** defines a list of fields for the user to fill with content.

**A container** gives the user the possibility to insert an unlimited number of different elements. For every container a list of potential element-IDs is defined. So it is possible (for example) to define three containers which respresent the three columns of the site's design (news, main content, sidebar). And then one could define some elements which can only be used in the container for the news-column but not in the other two.

A content-block is defined as a key-value pair where the key defines the unique block-ID and the value is an associative array with these two mandatory keys:

- **type**: can be of the value *datablock* or *container*.

- **caption**: a caption for the block at the backend.

The third mandatory key depends on the value of the key **type**: For every *datablock* the array must define a key-value pair with the key **fields** which contains an array of fields. For every *container* the array must define a key-value pair with the key **parameters** which itself contains an associative array. This array has to contain a mandatory key-value pair with the key **allowElements** which is an array of strings representing the IDs of the elements the user at the backend is allowed to insert into the container.

It actually sounds more complicated than it is. Let's look at the next example:

```
#!php
system/custom/data-structure/pages/slightly-less-simple-page.php
<?php return array(
    'head' => array(
        'type' => 'datablock',
        'caption' => 'Page head',
        'fields' => array(
            array(
                'type' => 'singleLineText',
                'id' => 'title',
                'caption' => 'Page title'
            ),
            array(
                'type' => 'singleLineText',
                'id' => 'metaDescription',
                'caption' => 'Meta description'
            )
        )
    ),
    'news' => array(
        'type' => 'container',
        'caption' => 'News column',
        'parameters' => array(
            'allowElements' => array(
                'newsEntry'
            )
        )
    ),
    'main' => array(
        'type' => 'container',
        'caption' => 'Main column',
        'parameters' => array(
            'allowElements' => array(
                'textBlock', 'imageGallery', 'downloads'
            )
        )
    ),
    'sidebar' => array(
        'type' => 'container',
        'caption' => 'Sidebar',
        'parameters' => array(
            'allowElements' => array(
                'textBlock', 'downloads', 'tagCloud'
            )
        )
    )
); ?>
```

The example above defines a page-template which consists of four content-blocks. One block for meta data and three containers which respresent the three columns of the site's design. The example assumes the existence of five different elements (with the IDs *newsEntry*, *textBlock*, *imageGallery*, *downloads* and *tagCloud*). While the element with the ID *newsEntry* is solely used for the news-column the others are partially shared between the main-column and the sidebar.

A content-block can define one of these optional keys:

- **closed**: a boolean, if set to true the container is displayed as closed when a page using this page-template is opened at the backend.

- **colors**: an associative array defining custom colors for the block's header title at the backend.

```
#!php
system/custom/data-structure/pages/a-more-colorful-simple-page.php
<?php return array(
    'head' => array(
        'type' => 'datablock',
        'caption' => 'Page head',
        'closed' => true,
        'colors' => array(
            'blockHeaderBackground' => '#5a9bd7',
            'blockHeaderText' => '#ffffff',
        ),
        'fields' => array(
            array(
                'type' => 'singleLineText',
                'id' => 'title',
                'caption' => 'Page title'
            ),
            // [...]
        )
    ),
    // [...]
    'main' => array(
        'type' => 'container',
        'caption' => 'Main column',
        'colors' => array(
            'blockHeaderBackground' => '#73af46',
            'blockHeaderText' => '#ffffff',
            'elementHeaderBackground' => '#b7dd9a',
            'elementHeaderText' => '#000000',
        ),
        'parameters' => array(
            'allowElements' => array(
                'textBlock', 'imageGallery', 'downloads'
            )
        )
    ),
    // [...]
); ?>
```

The example above shows how to define custom colors for content-blocks. For blocks defined as *datablock* one set of background- and foreground-colors is sufficient. Blocks defined as *container* require two sets of colors because the elements have their own headers.