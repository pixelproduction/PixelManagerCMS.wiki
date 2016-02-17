# Configuration

## allowPageAliases

A boolean value, controls if the user is able to define language-specific URLs for the pages at the backend. Defaults to *true*.

## autoLoader

An associative array defining the setup of the autoloader-class. Each item of the array can be a string representing a path or an associative array containing the following keys
* **path**: a string, defines the path
* **subDir**: a boolan value, defines if the sub-directories should be searched as well
* **except**: an array of strings, defines the sub-directories which should NOT BE searched

## backendBranding

An associative array, defines the branding of the backend (the logo at the upper left hand).

### Sub-keys

* **logo:** a string, defines the path to the logo
* **companyName:** a string, defines the alternative text of the logo´s img-tag.
* **linkToAboutPage:** a boolean value, if *true* the logo links to the *About*-page of the CMS.

## backendLanguages

An associative array, defines the languages available for the backend UI.

### Sub-keys

* **standard:** a string, defines the ID of the language, which should be used as the default
* **list:** an associative array, defines the available languages. The key defines the ID of the language. The value is again an associative array with the keys **name**, **locale**, **translationServerside** and **translationClientside**. For examples see the configuration file in */system/core/config/main.config.php*.

## backendModules

An associative array defining the backend modules. For details see [Plugins / Backend / Modules / The most simple module](The-most-simple-module).

## backendModulesTabGroups

An associative array defining the groups of backend modules displayed in the *Modules*-tab at the backend. For details see [Plugins / Backend / Modules / The most simple module](The-most-simple-module).

## backendPlugins

An associative array defining the plugins which the system loads at the backend. For details see [Plugins / The main plugin system](The-main-plugin-system).

## baseUrl

A string defining the base URL of the CMS WITHOUT the protocol or server-name. In most cases it is set to "/".

## cacheActivated

A boolean value, defines if the page-caching mechanism is used. Defaults to *false* if the enviroment is set to *development*, defaults to *true* if the enviroment is set to *production*.

## database

An associative array, defines the settings for the database-connection.

### Sub-keys

* **name:** a string, the name of the database
* **user :** a string, the login-name of the database-user
* **password :** a string, the password associated with the login-name
* **host:** a string, defines the hostname of the database-connection. Defaults to "localhost".
* **tablePrefix:** a string, defines the prefix which is used by the functions of the *Db*-class. Defaults to "pm_".

## dataEditorPlugins

An associative array defining the plugins which the system loads for the DataEditor at the backend. For details see [Plugins / Backend / DataEditor plugins](DataEditor-plugins).

## dataModifiers

An associative array defining the plugins loaded by the modifier-stack. For details see [Plugins / Frontend / The modifier-stack](The-modifier-stack).

## elFinderThumbnailSize

An integer, defines the size of the thumbnails displayed in the file browser of the backend. Defaults to *48*.

## fileUtils

An associative array, sets the configuration for the *FileUtils*-class.

### Sub-keys

* **useChmod:** a boolean, defines if the permissions of files created by the CMS are set via *chMod*. Defaults to *true*.
* **directoryMode:** an integer, defines the permissions for created folders. Defaults to the octal value 0777.
* **fileMode:** an integer, defines the permissions for created files. Defaults to the octal value 0777.

## forceAdminHttps

A boolean value, if *true* the backend will be redirected to a HTTPS-secured URL. Defaults to *false*.

## frontendController

An associative array, defines which class is loaded as the frontend controller.

### Sub-keys

* **classFile:** a string, defines the path to the PHP file containing the class
* **className:** a string, defines the name of the class to instantiate

## frontendModules

An associative array defining the frontend-modules. For details see [Plugins / Frontend / Modules](Modules).

## frontendPlugins

An associative array defining the plugins which the system loads at the frontend. For details see [Plugins / The main plugin system](The-main-plugin-system).

## frontendRouter

An associative array, defines which class is loaded as the frontend router.

### Sub-keys

* **classFile:** a string, defines the path to the PHP file containing the class
* **className:** a string, defines the name of the class to instantiate

## haltOnDebugError

A boolean value, if *true* all calls to *Helpers::debugError()* will halt the system. Defaults to *true* if the enviroment is set to *development*, defaults to *false* if the enviroment is set to *production*.

## jpegQuality

An integer, defines the value for the JPEG-quality of all generated JPEG-files. Defaults to *85*.

## languages

An associative array, defines the available languages of the frontend.

### Sub-keys

* **standard:** a string, defines the ID of the language which should be used as the default
* **list:** an associative array, defines the available languages. The key defines the ID of the language. The value is again an associative array with the keys **name**, **url**, **locale**, **translation**, **preferredSubstitutes** and **icon**. For examples see the configuration file in */system/custom/config/main.config.php* which is part of the Github-repository. 

## omitStandardLanguageInPageUrl

A boolean value, controls if the automatically generated URLs contain the language, even if it is the standard language. Defaults to *true*.

## pageBuilder

An associative array, defines which class is loaded as the page-builder.

### Sub-keys

* **classFile:** a string, defines the path to the PHP file containing the class
* **className:** a string, defines the name of the class to instantiate

## pageLinkRedirectionResponseCode

A string, defines the HTTP response code for menu-items which represent a link rather than a page. Defaults to "301".

## PasswordHash

An array, defining the setup for the password-hashing library. 

### Sub-keys

* **IterationCount:** an integer, defaults to *8*
* **PortableHashes:** a boolean value, defaults to *true*

## phpErrorReporting

An associative array, controls the error reporting of PHP. The values in this array are used as arguments for the appropriate PHP-functions in the bootstrap-file (*/index.php*).

### Sub-keys        

* **displayErrors:** a boolean, defaults to *true* in the *development*-enviroment, defaults to *false* in the *production*-enviroment
* **errorReportingValue:** an integer derfaults to *(E_ALL | E_STRICT)* in the *development*-enviroment, defaults to *0* in the *production*-enviroment
* **logErrors:** a boolean value, defaults to *false* in both enviroments
* **errorLogFile:** a string, defines the path to the file log errors in. Defaults to an empty string in both enviroments

## showBackendModulesMenu

A boolean value, defines if the *Modules*-submenu is shown in the menu-bar at the top of the backend window. Defaults to *false*.

## showBackendModulesTab

A boolean value, defines it the *Modules*-tab is shown at the left hand side of the backend window. Defaults to *false*.

## standardProtocolForAbsoluteUrls

A string, sets the standard protocol for automatically generated absolute URLs. Defaults to "http://".

## timezone

A string, sets the value for PHP´s *date_default_timezone_set()*-function, which is called in the bootstrap-file (*index.php*). Defaults to "Europe/Berlin".

## version

An associative array, represents the version number of the core-system. Do not overwrite in the custom config.

### Sub-keys:

* **main Major:** version number
* **sub:** Minor version number
* **features:** number of added features since the last increment of the major or minor version number
* **bugfixes:** number of fixed bugs since the last increment of the major or minor version number
