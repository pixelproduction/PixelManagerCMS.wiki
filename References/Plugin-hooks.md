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



### Parameters



### Data



## Plugin::AFTER_SAVE_PAGE_DATA_FIELDS



### Parameters



### Data



## Plugin::ASSIGN_PAGE_DATA



### Parameters



### Data



## Plugin::ASSIGN_PAGE_DATA_FIELD



### Parameters



### Data



## Plugin::ASSIGN_PAGE_ELEMENT_DATA



### Parameters



### Data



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


