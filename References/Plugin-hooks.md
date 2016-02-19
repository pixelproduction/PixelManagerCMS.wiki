# Plugin hooks

## Plugin::ACCEPT_QUERY_STRING

Is called by the standard frontend router if the requested URL does not specify a page directly. Called by *StandardFrontendRouter::route()*.

### Parameters

* **pageId:** the ID of the page in the navigation trail which is currently asked if it accepts the query and handles the request
* **languageId:** the ID of the requested language
* **queryString:** the query string
* **pageProperties:** the properties of the page referred to by *pageId*

### Data

A boolean value. Set to *true* if the plugin wants to accept the requested query.


## Plugin::AFTER_DELETE_PAGE

Called by *Pages::delete()*, after a page has been deleted.

### Parameters

* **pageId:** the ID of the deleted page
* **pageFolder:** the folder of the deleted page

### Data

*Null*

## Plugin::AFTER_DISPLAY

Called by *StandardFrontendController::run()* after the page has been displayed.


### Parameters

* **preview:** *true* if previewed from backend
* **pageId:** the ID of the requested page
* **languageId:** the ID of the requested language

### Data

*Null*

## Plugin::AFTER_IMAGE_RESIZE

Called by *ImageresizeController::ResizeImage()* after an image has been downsampled and saved.

### Parameters

* **source:** the path of the source image
* **parameters:** the parameters passed from the field-definition in the data-structure
* **preview:** *true* if previewed from backend
* **customSettings:** the settings the user made via the *Edit*-button of the image at the backend

### Data

A string, the path to the downsampled image, relative to the */user-data/tmp/images*-folder

## Plugin::AFTER_LOAD_PAGE_DATA_FIELDS

Called by *Pages::getData()* after all modifing plugins have been applied to the data-fields.

### Parameters

* **pageId:** the ID of the loaded page
* **pageFiles:** the path of the folder with the associated files of the page
* **pageFilesUrl:** the URL of the folder with the associated files of the page

### Data

An associative array with the page`s data.

## Plugin::AFTER_SAVE_PAGE_DATA_FIELDS

Called by *Pages::setData()* after the page`s data-fields have been processed for save by installed plugins.

### Parameters

* **pageId:** the ID of the saved page
* **pageFiles:** the path of the folder with the associated files of the page
* **pageFilesUrl:** the URL of the folder with the associated files of the page

### Data

An associative array with the page`s data.

## Plugin::ASSIGN_PAGE_DATA

Called by *StandardPageBuilder::getPage()* after the page`s data has been assigned to the Smarty template.

### Parameters

* **preview:** *true* if previewed from backend
* **pageId:** the ID of the requested page
* **languageId:** the ID of the requested language
* **templateId:** the ID of the currently used template
* **uniqueId:** the uniqe ID (if set) of the requested page
* **pageUrl:** the absolute URL to the requested page
* **pageFiles:** the path of the folder with the associated files of the page
* **pageFilesUrl:** the URL of the folder with the associated files of the page
* **smarty:** an instance of Smarty, with the page´s data assigned

### Data

*Null*

## Plugin::ASSIGN_PAGE_DATA_FIELD

Called by *PageContent::getArray()* for each field of a page that is loaded via the *PageContent*-class.

### Parameters

* **preview:** *true* if previewed from backend
* **pageId:** the ID of the requested page
* **languageId:** the ID of the requested language
* **templateId:** the ID of the currently used template
* **uniqueId:** the uniqe ID (if set) of the requested page
* **pageUrl:** the absolute URL to the requested page
* **pageFiles:** the path of the folder with the associated files of the page
* **pageFilesUrl:** the URL of the folder with the associated files of the page
* **smarty:** an instance of Smarty, with the page´s data assigned
* **blockId:** the ID of the data-block the field is part of
* **elementId:** the ID of the element the field is part of
* **fieldId:** the ID of the field
* **fieldType:** the type of the field
* **fieldUntranslatable:** *true* if the field is not translatable
* **fieldParameters:** the parameters passed from the field´s definition in the data-structure

### Data

An associative array or a scalar value (depending on the type of the field), the field`s current content.

## Plugin::ASSIGN_PAGE_ELEMENT_DATA

Called by *StandardPageBuilder::getElement* after the content of an element has been loaded and assigned to the element´s template.

### Parameters

* **preview:** *true* if previewed from backend
* **pageId:** the ID of the requested page
* **languageId:** the ID of the requested language
* **templateId:** the ID of the currently used template
* **uniqueId:** the uniqe ID (if set) of the requested page
* **elementId:** the ID of the element
* **pageUrl:** the absolute URL to the requested page
* **pageFiles:** the path of the folder with the associated files of the page
* **pageFilesUrl:** the URL of the folder with the associated files of the page
* **smarty:** an instance of Smarty, with the element´s data assigned

### Data

*Null*

## Plugin::BEFORE_DISPLAY



### Parameters



### Data



## Plugin::BEFORE_LOAD_PAGE_DATA_FIELDS



### Parameters



### Data



## Plugin::BEFORE_SAVE_PAGE_DATA_FIELDS



### Parameters



### Data



## Plugin::COPY_PAGE



### Parameters



### Data



## Plugin::CREATE_PAGE



### Parameters



### Data



## Plugin::DATA_EDITOR_PLUGIN_PREPARE_FOR_OUTPUT



### Parameters



### Data



## Plugin::DATA_EDITOR_PLUGIN_SORT_COMPARE_VALUES



### Parameters



### Data



## Plugin::DELETE_PAGE



### Parameters



### Data



## Plugin::GET_BACKEND_MODULES_MENU_CAPTION



### Parameters



### Data



## Plugin::GET_BACKEND_MODULES_TAB_CAPTION



### Parameters



### Data



## Plugin::LOAD_PAGE_DATA_FIELD



### Parameters



### Data



## Plugin::LOAD_PAGE_DATA_FIELD_PARAMETERS



### Parameters



### Data



## Plugin::MODIFY_OUTPUT_BEFORE_DISPLAY



### Parameters



### Data



## Plugin::MOVE_PAGE



### Parameters



### Data



## Plugin::PAGETREE_BEGIN_BATCH_COPY_PAGE



### Parameters



### Data



## Plugin::PAGETREE_BEGIN_BATCH_DELETE_PAGE



### Parameters



### Data



## Plugin::PAGETREE_BEGIN_BATCH_EDIT_PAGE_PROPERTIES



### Parameters



### Data



## Plugin::PAGETREE_BEGIN_BATCH_MOVE_PAGE



### Parameters



### Data



## Plugin::PAGETREE_BEGIN_BATCH_PUBLISH_PAGE



### Parameters



### Data



## Plugin::PAGETREE_COLLECT_PAGE_ANCHORS



### Parameters



### Data



## Plugin::PAGETREE_EDIT_PAGE_PROPERTIES



### Parameters



### Data



## Plugin::PAGETREE_END_BATCH_COPY_PAGE



### Parameters



### Data



## Plugin::PAGETREE_END_BATCH_DELETE_PAGE



### Parameters



### Data



## Plugin::PAGETREE_END_BATCH_EDIT_PAGE_PROPERTIES



### Parameters



### Data



## Plugin::PAGETREE_END_BATCH_MOVE_PAGE



### Parameters



### Data



## Plugin::PAGETREE_END_BATCH_PUBLISH_PAGE



### Parameters



### Data



## Plugin::PAGETREE_SET_PAGE_TITLE



### Parameters



### Data



## Plugin::PUBLISH_PAGE



### Parameters



### Data



## Plugin::RENAME_PAGE



### Parameters



### Data



## Plugin::SAVE_PAGE_DATA_FIELD



### Parameters



### Data



## Plugin::SEND_HEADER



### Parameters



### Data



## Plugin::SET_PAGE_PROPERTIES



### Parameters



### Data



## Plugin::STARTUP



### Parameters



### Data


