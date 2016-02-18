# Standard smarty plugins

## extract

Loads the content of a page, extracts the specified field and stores it in a template-variable.

### Parameters

* **page (mandatory):** either the numeric ID or the uniqe ID of the desired page
* **var (mandatory):** a string, the name of the new template variable
* **path (mandatory):** a string, specifies the path to the desired item within the nested associated array of the page`s data
* **language:** a string, the ID of the desired language, may be *null* if all languages should be returned. Defaults to *null*

### Example

```html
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

```html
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

```html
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

```html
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
