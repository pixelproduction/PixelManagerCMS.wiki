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

*null*

## Plugin::AFTER_DISPLAY

Called by *StandardFrontendController::run()* after the page has been displayed.

### Parameters

* **preview:** *true* if previewed from backend
* **pageId:** the ID of the requested page
* **languageId:** the ID of the requested language

### Data

*null*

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

*null*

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

*null*

## Plugin::BEFORE_DISPLAY

Called by *StandardFrontendController::run()* before the page is displayed.

### Parameters

* **preview:** *true* if previewed from backend
* **pageId:** the ID of the requested page
* **languageId:** the ID of the requested language

### Data

*null*

## Plugin::BEFORE_LOAD_PAGE_DATA_FIELDS

Called by *Pages::getData()* before all modifing plugins have been applied to the data-fields.

### Parameters

* **pageId:** the ID of the loaded page
* **pageFiles:** the path of the folder with the associated files of the page
* **pageFilesUrl:** the URL of the folder with the associated files of the page

### Data

An associative array with the page`s data.

## Plugin::COPY_PAGE

Called by *Pages::copy()* after a page has been copied.

### Parameters

* **pageId:** the ID of the newly created page
* **sourcePageId:** the ID of the page which has been copied
* **destinationId:**  the ID of the new page´s parent page
* **position:** the position of the new page within the navigation

### Data

*null*

## Plugin::CREATE_PAGE

Called by *Pages::create()* after a new page has been created.

### Parameters

* **pageId:** the ID of the newly created page

### Data

*null*

## Plugin::DATA_EDITOR_PLUGIN_PREPARE_FOR_OUTPUT

Called by *DataEditorPluginsModifier::modifyField()* for every field of the requested page´s data.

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
* **elementIndex:** the index of the element`s array within the data-block
* **fieldId:** the ID of the field
* **fieldType:** the type of the field
* **fieldParameters:** the parameters passed from the field´s definition in the data-structure

### Data

An associative array or a scalar value (depending on the type of the field), the field`s current content.

## Plugin::DATA_EDITOR_PLUGIN_SORT_COMPARE_VALUES

Called by *SortArraysModifier::sortCompareItems()* for every comparison of two field-values while sorting an array of fields for display at the frontend.

### Parameters

* **type:** the type of the field
* **fieldDefinition:** the definition of the field (copied from the data-structure)
* *a:* the first field-value to compare
* *b:* the second field-value to compare

### Data

An integer, the result of the comparison (*-1* if a < b, *0* if a = b, *1* if a > 1). Defaults to *0*, set to appropriate return-value in the plugin.

## Plugin::DELETE_PAGE

Called by *Pages::delete()*, after before a page is deleted.

### Parameters

* **pageId:** the ID of the page to delete
* **pageFolder:** the folder of the page to delete

### Data

*null*

## Plugin::GET_BACKEND_MODULES_MENU_CAPTION

Called by *BackendmodulesController::getmenucontentAction()* for each backend-module whenever the backend loads the list of installed backend-modules for display in the dropdown-menu at the top.

### Parameters

* **moduleId:** the ID of the module as defined in the configuration
* **moduleConfig:** a copy of the modules`s item in the configuration

### Data

A string, the caption of the module.

## Plugin::GET_BACKEND_MODULES_TAB_CAPTION

Called by *BackendmodulesController::gettabcontentAction()* for each backend-module whenever the backend loads the list of installed backend-modules for display in the *Modules*-tab at the left handed side.

### Parameters

* **moduleId:** the ID of the module as defined in the configuration
* **moduleConfig:** a copy of the modules`s item in the configuration

### Data

A string, the caption of the module.

## Plugin::LOAD_PAGE_DATA_FIELD

Called by *Pages::getData()* for each data-field of the loaded page.

### Parameters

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

## Plugin::LOAD_PAGE_DATA_FIELD_PARAMETERS

Called by *PagecontentController::getAction()* whenever a user opens a page for editing at the backend. It enables the plugin to edit the *parameters*-array of a field at the backend. For example useful to dynamically generate items for select-boxes or radio-groups.

### Parameters

* **pageId:** the ID of the requested page
* **templateId:** the ID of the currently used template
* **blockId:** the ID of the data-block the field is part of
* **elementId:** the ID of the element the field is part of
* **fieldId:** the ID of the field
* **fieldType:** the type of the field

### Data

An associative array with the field`s parameters.

## Plugin::MODIFY_OUTPUT_BEFORE_DISPLAY

Called by *StandardFrontendController::run()* after the page´s HTML-code has been generated but BEFORE it is actually sent to the browser.

### Parameters

* **preview:** *true* if previewed from backend
* **pageId:** the ID of the requested page
* **languageId:** the ID of the requested language
* **isCached:** *true* if the page has been loaded from the cache

### Data

A string, the content of the page to display (usually HTML).

## Plugin::MOVE_PAGE

Called by *Pages::move()* whenever a page is moved within the page-tree.

### Parameters

* **pageId:** the ID of the moved page
* **destinationId:** the ID of the moved page´s new parent
* **position:** the new position within the navigation

### Data

*null*

## Plugin::PAGETREE_BEGIN_BATCH_COPY_PAGE

Called by *PagetreeController::dragdropAction()* before one or more pages are copied.

### Parameters

*None*

### Data

*null*

## Plugin::PAGETREE_BEGIN_BATCH_DELETE_PAGE

Called by *PagetreeController::deleteAction()* before one or more pages get deleted.

### Parameters

*None*

### Data

*null*

## Plugin::PAGETREE_BEGIN_BATCH_EDIT_PAGE_PROPERTIES

Called by *PagetreeController::editAction()* before the properties of one or more pages are changed.

### Parameters

*None*

### Data

*null*

## Plugin::PAGETREE_BEGIN_BATCH_MOVE_PAGE

Called by *PagetreeController::dragdropAction()* before one or more pages are moved.

### Parameters

*None*

### Data

*null*

## Plugin::PAGETREE_BEGIN_BATCH_PUBLISH_PAGE

Called by *PagetreeController::publishAction()* before one or more pages are published.

### Parameters

*None*

### Data

*null*

## Plugin::PAGETREE_COLLECT_PAGE_ANCHORS

Called by *PagetreeController::getAction()* after the page-tree has been loaded. It makes it possible to edit the output of the page-tree.

### Parameters

*None*

### Data

A nested array containing the page-tree.

## Plugin::PAGETREE_EDIT_PAGE_PROPERTIES

Called by *PagetreeController::editAction()* for each page whose properties have been changed.

### Parameters

* **pageId:** the ID of the page whose properties have been changed

### Data

*null*

## Plugin::PAGETREE_END_BATCH_COPY_PAGE

Called by *PagetreeController::dragdropAction()* after one or more pages have been copied.

### Parameters

*None*

### Data

*null*

## Plugin::PAGETREE_END_BATCH_DELETE_PAGE

Called by *PagetreeController::deleteAction()* after one or more pages have been deleted.

### Parameters

*None*

### Data

*null*

## Plugin::PAGETREE_END_BATCH_EDIT_PAGE_PROPERTIES

Called by *PagetreeController::editAction()* after the properties of one or more pages have been changed.

### Parameters

*None*

### Data

*null*

## Plugin::PAGETREE_END_BATCH_MOVE_PAGE

Called by *PagetreeController::dragdropAction()* after one or more pages have been moved.

### Parameters

*None*

### Data

*null*

## Plugin::PAGETREE_END_BATCH_PUBLISH_PAGE

Called by *PagetreeController::publishAction()* after one or more pages have been published.

### Parameters

*None*

### Data

*null*

## Plugin::PAGETREE_SET_PAGE_TITLE

Called by *PagetreeController::settitleAction()* after a new navigation-caption has been set for a page at the backend.

### Parameters

* pageId:** the ID of the page which title has been set
* languageId:** the ID of the language the title has been set in
* newTitle:** the new title

### Data

*null*

## Plugin::PUBLISH_PAGE

Called by *Pages::publish()* after a page has been published.

### Parameters

* **pageId:** the ID of the published page

### Data

*null*

## Plugin::RENAME_PAGE

Called by *Pages::rename()* after the URL / folder-name of a page has been edited.

### Parameters

* **pageId:** the ID of the page which has been renamed
* **newName:** the new name / URL of the page

### Data

*null*

## Plugin::SAVE_PAGE_DATA_FIELD

Called by *Pages::setData()* for each data-field of the saved page.

### Parameters

* **pageId:** the ID of the page to save
* **pageFiles:** the path of the folder with the associated files of the page
* **pageFilesUrl:** the URL of the folder with the associated files of the page
* **blockId:** the ID of the data-block the field is part of
* **elementId:** the ID of the element the field is part of
* **fieldId:** the ID of the field
* **fieldType:** the type of the field
* **fieldUntranslatable:** *true* if the field is not translatable
* **fieldParameters:** the parameters passed from the field´s definition in the data-structure

### Data

An associative array or a scalar value (depending on the type of the field), the field`s current content.

## Plugin::SEND_HEADER

Called by *StandardFrontendController::run()* after the HTTP-header has been send, but before the page has been displayed. So it is possible to modify the HTTP-header at this point.

### Parameters

* **preview:** *true* if previewed from backend
* **pageId:** the ID of the requested page
* **languageId:** the ID of the requested language

### Data

*null*

## Plugin::SET_PAGE_PROPERTIES

Called by *Pages::setProperties()* just before the changed properties of a page are saved in the database.

### Parameters

* **pageId:** the ID of the page whose properties are changed
* **newProperties:** an associative array with the new properties

### Data

*null*

## Plugin::STARTUP

Called by *StandardFrontendController::run()* before anything else happens. This is the earliest point at which a plugin is able to anything.

### Parameters

*None*

### Data

*null*