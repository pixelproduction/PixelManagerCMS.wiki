# Standard frontend modules

## breadcrumb

Displays a breadrumb-navigation. Returns an unordered list (UL-tag) with the elements of the breadcrumb as items (LI-tags).

### Parameters

* **page (mandatory):** the ID of the page the breadcrumb should be relative to (usually the ID of current page: *$pageId*)
* **language (mandatory):** the ID of the desired language (usually the ID of the current language: *$languageId*)
* **divider:** an optional string, which is used as a divider between the elements. Defaults to an empty string.

### Example

```smarty
<div class="breadcrumb">
	{module id="breadrumb" page=$pageId language=$languageId}
</div>
```
## category

Displays the caption of one of the parent pages of the specified page.

### Parameters

* **level (mandatory):** an integer, when the pages are nested, *level* defines which parent-page should be used (starting with *0* for the top-level parent). Defaults to *0*.
* **page (mandatory):** an integer, the ID of the page (usually the ID of current page: *$pageId*)
* **language:** a string, the ID of the desired language (usually the ID of the current language: *$languageId*)

### Example

```smarty
<span class="category">
	{module id="category" page=$pageId language=$languageId level=0}
</span>
```

## navigation

Displays the page-tree as an unordered list (UL-tag). 

### Parameters

* **level:** an integer, sets the level of the navigation (*0* means top-level, *1* means the second level etc.). Defaults to *0*.
* **depth:** an integer, sets the depth of the navigation, *0* means unrestricted depth, *1* means only the top-level, *2* means the first two levels, etc. Defaults to *0*.
* **page (mandatory):** an integer, the ID of the page the navigation should be relative to (usually the ID of current page: *$pageId*)
* **language (mandatory):** a string, the ID of the desired language (usually the ID of the current language: *$languageId*)
* **onlyactive:** a boolean value, if *true* subfolders are only displayed if they are part of the navigation-trail. Set to *false* for dropdown-menus. Defaults to *true*.
* **showparents:** a boolean value, if *true* the parent-pages are repeated within sub-menus as the first item. Useful for dropdown-menus. Defaults to *false*.
* **root-unique-id:** a string, if set it defines the page with the specified *unique ID* as the root element of the navigation
* **root-page-id:** an integer, if set it defines the page with the specified ID as the root element of the navigation

### Example

```smarty
<nav class="main-navigation">
	<!-- displays the first two levels of the page-tree as a dropdown-menu -->
	{module id="navigation" page=$pageId language=$languageId level=0 depth=2 onlyactive=false}
</nav>
```
