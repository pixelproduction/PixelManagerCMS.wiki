[[_TOC_]]

# System vs user data

On the root level the CMS is divided into the system part (in the directory *system*) and the user data (in the directory *user-data*).

The *user-data*-directory has to be writable by PHP, because its contents are managed by the system. All files wich contain user-managed data or are changed at runtime should be kept in the *user-data*-directory.


# Core vs custom

The *system*-directory is divided into *core* and *custom*.

*core* contains the core-system wich is ideally the same in all projects.

All parts of the system wich are uniqe to a project belong into the *custom*-directory. It is a good idea to have the same directory structure in both directories.

The *custom*-directory in its simplest form has to contain the data structure and its own configuration file(s), wich build upon the configuration files in the *core*-directory.

Changes to the core should be avoided - otherwise one looses the ability to easily upgrade the system core to a newer version.


# Frontend vs backend

Both the *core*- and the *custom*-directory are divided into *frontend*- and *backend*-directories.

Frontend and backend each have their own *index.php* which is invoked by the *index.php* in the root folder. Please be aware that the *index.php*-files are part of the *core*-system and cannot be overwritten or modified in the *custom*-folder.


# Page- and element-templates

There can be any number of different page-templates (but there has to be a least one) and any number of element-templates.

Each template consists of a PHP-file wich contains an array of field-definitions and a Smarty template file (ending with *.tpl) which contains the corresponding HTML code. 

Each template has an unique ID.


# Pages, elements and fields

## Pages

Pages are the main units of data in this CMS. A page can contain an unlimited number of arbitrarily nested sub-pages. Every page consist of a set of properties (like the URL, the title etc.) and the actual page-content. The page-properties are stored in the SQL database while the page-content is stored as JSON files in the *user-data*-directory. 

Every page has a *name*-property which corresponds with the name of the directory its files are kept in. The sub-pages are stored as sub-directories in the directory of their parent. The name of a page therefor has to be uniqe within its parent's directory. The name of a page is also used as the URL (for multi-lingual websites language-specific aliases can be used instead).

Upon creation of a page the user can select one of the page-templates. The template can be changed afterwards but all content will be lost.

## Elements

If the template of a page defines one or more containers the user can add an unlimited number of elements in any order into the container(s). Every element consists of one or more fields.

## Fields

A field is the smallest building block of the CMS. Although the available field-types are extendable via plugins the core-system contains a standard set. Some are simple like *singleLineText* (just a text input), some are complex like *image*, which makes it possible for the user to upload, crop and downsample images.


# Multi language support

Any number of languages can be defined in the configuration. Every field can be translated individually no matter the type - even images. Every aspect of the content is translatable, including the URLs and the page-titles in the navigation.


# The DataEditor and its plugins

One of the key parts of the CMS is the *DataEditor*, wich is realized as a jQuery-plugin and is itself extendable via plugins.

The DataEditor basically takes two arrays as input: One array contains a list of fields, the other array (wich can be empty) contains the actual user-defined data.

It returns an array with the user-defined data after the user has made his changes to it.
Every available field-type is implemented as a plugin for the DataEditor.

It is possible to extend the standard set with additional plugins in the *custom*-folder. 


# Editing data in the backend vs output in the frontend

The actual data is saved in JSON files and is passed to the DataEditor in the backend. This is the raw data. For the output in the frontend the data is processed by a couple of plugins which are called the *modifier-stack*. It reduces the multi-lingual data to the requested language, sorts arrays according to the settings, enhances the data with additional information like the actual width/height of images and so on.

It is important to remember that the raw data and the output in the frontend can be radically different. At the backend one can never determine for sure how the output at the frontend will be. But usually that is no problem. 


# Implementation of the MVC pattern at the backend

The CMS does not rely on some sort of PHP-framework. But it has its own (simple) implementation of the MVC-pattern.

## Controllers

The front-controller-pattern is used: All requests are routed via mod_rewrite to the index.php in the root directory. It is then determined if the backend should be invoked (if the URI is in the form of "[server]/admin/[...]") or the frontend. Both have their own second index.php which is located in the corresponding directory. 

The file *system/core/backend/index.php* contains the front-controller for the backend. The URLs have to follow the scheme "/admin/[type]/[controller]/[action]", for example:

"/admin/data-exchange/pagetree/get"

In this example the class *PagetreeController* located in file *system/core/backend/controllers/data-exchange/Pagetree.php* gets instantiated and the method *getAction()* is called.

* All controllers are located in *system/core/backend/controllers*.
* All controllers are classes which extend the *Controller*-class located in *system/core/libary/Controller.php*.
* Most controllers are of the type *HtmlOutput* (the request returns HTML-code) or *DataExchange* (the request returns JSON-data) and extend the class *HtmlOutputController* or *DataExchangeController*.

## Views

Views are plain PHP-files wich contain mostly HTML code. They are included by the function getTemplateOutput() in the *View*-class located in *system/core/library/View.php*. The controllers may assign variables to the view wich are available in the PHP-file via the object "$var".

The controllers derived from the class *DataExchangeController* all use the same template file located in *system/core/backend/views/data-exchange/json.php* wich just outputs the assigned data as a JSON-encoded string.

## Models

The system makes no assumptions about models. A model can be any PHP class located anywhere. Most of the time the core business logic is shared between backend and frontend so a good place to store the models is *system/core/library* (where the core API ist located) or *system/custom/library* (classes specific to a project).


# From URL to HTML: How the system processes a request at the frontend

The front-controller-pattern is used: All requests are routed via mod_rewrite to the index.php in the root directory. It is then determined if the backend should be invoked (if the URI is in the form of "[server]/admin/[...]") or the frontend. Both have their own second index.php which is located in the corresponding directory.

If the URL requests the frontend, the file *system/core/frontend/index.php* is included by the main *index.php*.

This file loads the data-structure, frontend-plugins, frontend-modules and data-modifiers as defined by the configuration.

In the configuration the key *frontendController* defines which class should be loaded as the frontend controller. By default the class *StandardFrontendController* (located in *system/core/library/StandardFrontendController.php*) is loaded.

The contoller-class then loads the router-class which can be configured using the key *frontendRouter*. The router determines the ID of the requested page.
If a page could be found, the controller (by default) loads the page-builder-class which can be configured using the key *pageBuilder*.

The page-builder loads the page content and outputs a string (in most cases HTML-code). The building process can be fairly complex as the loaded plugins, modules and the modifier-stack may change the return-value in all kinds of ways.

The standard-version of the page-builder uses the Smarty template-engine. But it is of course possible to write your own page-builder class which uses a different template-engine (or just plain PHP).