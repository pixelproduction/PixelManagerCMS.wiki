# Standard smarty plugins

## extract

Loads the content of a page, extracts the specified field and stores it in a template-variable.

### Parameters

* **page (mandatory):** either the numeric ID or the uniqe ID of the desired page
* **var (mandatory):** a string, the name of the new template variable
* **path (mandatory):** a string, specifies the path to the desired item within the nested associated array of the page`s data
* **language:** a string, the ID of the desired language, may be *null* if all languages should be returned. Defaults to *null*

### Example

```smarty
{extract page="some-uniqe-page-id" var="foreignPageTitle" path="head > pageTitle" language=$languageId}
<!-- displays the page title of the page with the uniqe ID "some-uniqe-page-id" -->
<p>{$foreignPageTitle}</p>
```

## getDataTableAllRows

Loads all rows of a *DataTable*-descendant and stores them in a template-variable.

### Parameters

* **class (mandatory):** a string, the name of the class to instantiate (must be a descendant of *DataTable*)
* **var (mandatory):** a string, the name of the new template variable
* **page:** an integer, the ID of the current page (automatically extracted from the Smarty-instance if not set)
* **language:** a string, the ID of the desired language (automatically extracted from the Smarty-instance if not set)

### Example

```smarty
<!-- loads all rows of the class Products and displays them -->
{getDataTableAllRows var="allRows" class="Products"}
{foreach from=$allRows item="row"}
    <p><strong>{$row.name}</strong> (ID: {$row.id})</p>
{/foreach}
```

## getDataTableRow

Loads one row of a *DataTable*-descendant and stores it in a template-variable.

### Parameters

* **class (mandatory):** a string, the name of the class to instantiate (must be a descendant of *DataTable*)
* **var (mandatory):** a string, the name of the new template variable
* **row (mandatory):** an integer, the ID of the row to load
* **page:** an integer, the ID of the current page (automatically extracted from the Smarty-instance if not set)
* **language:** a string, the ID of the desired language (automatically extracted from the Smarty-instance if not set)

### Example

```smarty
<!-- loads the row with the ID 78 using the class Products -->
{getDataTableRow var="oneRow" class="Products" row="78"}
<p><strong>{$oneRow.name}</strong> (ID: {$oneRow.id})</p>
```

## getDataTableSearchResult

Loads all rows of a *DataTable*-descendant which match the provided search-string and stores them in a template-variable.

### Parameters

* **class (mandatory):** a string, the name of the class to instantiate (must be a descendant of *DataTable*)
* **var (mandatory):** a string, the name of the new template variable
* **search (mandatory):** a string, the search-query
* **columns:** an array, defines an optional array of the IDs of the columns to include in the search (if not set all columns are searched)
* **connected:** a boolean value, if *true* connected *DataTable*-descendants are searched as well. Defaults to *false*
* **page:** an integer, the ID of the current page (automatically extracted from the Smarty-instance if not set)
* **language:** a string, the ID of the desired language (automatically extracted from the Smarty-instance if not set)

### Example

```smarty
<!-- loads all rows which contain the string "Test" using the class Products -->
{getDataTableSearchResult var="result" class="Products" search="Test" connected=true}
{if $result|@count > 0}
	{foreach from=$result item="row"}
	    <p><strong>{$row.name}</strong> (ID: {$row.id})</p>
	{/foreach}
{else}
	<p>Sorry, no products found</p>
{/if}
```

## getDataTableSomeRows

Loads a selection of rows of a *DataTable*-descendant and stores them in a template-variable.

### Parameters

* **class (mandatory):** a string, the name of the class to instantiate (must be a descendant of *DataTable*)
* **var (mandatory):** a string, the name of the new template variable
* **rows (mandatory):** either a comma-seperated string or an array of integers, defines the IDs of the rows to load
* **page:** an integer, the ID of the current page (automatically extracted from the Smarty-instance if not set)
* **language:** a string, the ID of the desired language (automatically extracted from the Smarty-instance if not set)

### Example

```smarty
<!-- loads the rows with the IDs 4, 7 and 9 of the class Products and displays them -->
{getDataTableSomeRows var="someRows" class="Products" rows="4,7,9"}
{foreach from=$someRows item="row"}
    <p><strong>{$row.name}</strong> (ID: {$row.id})</p>
{/foreach}
```

## load

Loads the content of a page and stores it in a template-variable.

### Parameters

* **page (mandatory):** either the numeric ID or the uniqe ID of the desired page
* **var (mandatory):** a string, the name of the new template variable
* **language:** a string, the ID of the desired language, may be *null* if all languages should be returned. Defaults to *null*

### Example

```smarty
{load page="some-uniqe-page-id" var="foreignPageData" language=$languageId}
<!-- displays the page title of the page with the uniqe ID "some-uniqe-page-id" -->
<p>{$foreignPageData.head.pageTitle}</p>
```

## module

Loads a frontend-module and displays its output.

### Parameters

* **id (mandatory):** the ID of the frontend-module to output, as defined in the configuration.
* **additional parameters:** all parameters which are set in the template are passed to the frontend-module

### Example

```smarty
<nav class="main-navigation">
	<!-- displays the first two levels of the page-tree as a dropdown-menu -->
	{module id="navigation" page=$pageId language=$languageId level=0 depth=2 onlyactive=false}
</nav>
```

## pageUrl

Generates the absolute URL of a given page for the given language and inserts it.

### Parameters

* **page (mandatory):** either the numeric ID or the uniqe ID of the desired page
* **language:** a string, the ID of the desired language (automatically extracted from the Smarty-instance if not set)

### Example

```smarty
<a href="{pageUrl page='home' language=$languageId}">A link to the homepage</a>
```

## translate

Displays the translated value for a given text if available. If no translation can be found the given text itself is displayed. The target language is always the current language the frontend uses.

### Parameters

* **text (mandatory):** the text to translate

### Example

```smarty
<p>{translate text="Translate me..."}</p>
```

## versionize

Inserts an URL to a file in the */system/custom/frontend/public*-folder which contains the timestamp of the last change of the file. So whenever the file is changed on the server the Browser-cache (and all proxy-caches) will not deliver an outdated version of the file.

### Parameters

* **file (mandatory):** a string, the path to the file (relative to the folder */system/custom/frontend/public*)

### Example

```smarty
<link rel="stylesheet" href="{versionize file='css/main.css'}">
```

## date (modifier)

Converts the given unix-timestamp into a human-readable format (internally it is just a call to PHP´s *date()*-function)

### Parameters

* **[first parameter]** the first parameter given is interpreted as the format-string. It defaults to "d.m.Y"

### Example

```smarty
<!-- should output a date like 20.5.2015 -->
<p>{$pickADate|date:'d.m.Y.'}</p>
```

## sortDataTableRows (modifier)

Sorts an array (which is expected to originate from a call to function of a *DataTable*-descendant) by the given column in the given order.

### Parameters

* **[first parameter]** the first parameter given is interpreted as the ID of the column to sort the array by
* **[second parameter]** the second parameter given is interpreted as the sort-order (either *asc* for ascending order or *desc* for descending order)

### Example

```smarty
<!-- loads all rows of the class Products, sorts them descending by name and displays them -->
{getDataTableAllRows var="allRows" class="Products"}
{$sorted = $allRows|@sortDataTableRows:'name':'desc'}
{foreach from=$sorted item="row"}
    <p><strong>{$row.name}</strong> (ID: {$row.id})</p>
{/foreach}
```

## strftime (modifier)

Converts the given unix-timestamp into a human-readable format (internally it is just a call to PHP´s *strftime()*-function)

### Parameters

* **[first parameter]** the first parameter given is interpreted as the format-string. It defaults to "%d.%m.%Y"

### Example

```smarty
<!-- should output a date like 20.5.2015 -->
<p>{$pickADate|strftime:'%d.%m.%Y'}</p>
```
