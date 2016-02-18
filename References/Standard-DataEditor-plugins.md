# Standard DataEditor plugins

## assignDataTableRows

Displays two columns of DataTable-items. The available items on the left and the currently assigned items on the right.

### Parameters

* **dataTableClassName (mandatory):** the name of the *DataTable*-descendant

## checkbox

Displays an single checkbox with a label.

### Parameters

* **checked:** a boolean value, defines if the checkbox is initially checked (if no saved value is available, if an saved value is available the saved value is used).
* **label:** a string, the label displayed to right of the checkbox (visible only at the backend)

### Example

```php
[
    'type' => 'checkbox',
    'id' => 'someCheckbox',
    'caption' => 'Some checkbox',
    'parameters' => [
        'checked' => false,
        'label' => 'Yes, I want this option to be activated'
    ]
]
```


## checkboxGroup

Displays a group of checkboxes. The parameters define if the checkboxes are displayed in a row or beneath each other.

### Parameters

* **newLine:** a boolean value, if *true* each checkbox/label-combination is displayed in a seperate row
* **checkboxes:** an array defining the checkboxes
    - **id:** the ID of the checkbox
    - **label:** the label (visible only at the backend)
    - **checked:** a boolean value, defines if the checkbox is initially checked (only if no saved value is available, if an saved value is available the saved value is used)

## datePicker

Displays an DatePicker-widget (with the optional possibility to set the time in addition to the date).

### Parameters

* **time:** a boolean value, if *true* the user can pick a time, too

## dropdown

Displays an HTML select-element.

### Parameters

* **options:** an array defining the options-tags within the select-tag
 - **label:** a string, the displayed label of the list-item
 - **value:** a string, the internal value of the list-item
* **selectedValue:** the initial value of the select-tag (only if no saved value is available, if an saved value is available the saved value is used)

## hiddenData

An invisible element to store internal data in which should be saved but not be visible to or editable by the user.

### Parameters

None

## image

Displays an image-container. The user is able to select an image from the image-library. A copy of the selected image is stored automatically in the corresponding folder of the current page (a subfolder of the */user-data/pages*-folder). It is possible to automatically generate an arbitrary number of downsampled versions of the image the user selected.

### Parameters

* **editable:** a boolean value, if *true* the user is able to control the size, coloring (colored or black and white) and detail of the image by clicking the appropriate button. If *false* the button is not visible. Defaults to *false*.
* **maxWidth:** an integer, defines the maximum width of the image in pixels, if *null* the width is unlimited. Defaults to *null*.
* **maxHeight:** an integer, defines the maximum height of the image in pixels, if *null* the height is unlimited. Defaults to *null*.
* **forceWidth:** an integer, if not *null* defines the exact width of the image in pixels regardless of the original width. Defaults to *null*.
* **forceHeight:** an integer, if not *null* defines the exact height of the image in pixels regardless of the original height. Defaults to *null*.
* **rowHtmlMaxWidth:** an integer, defining the maximum width of the image displayed at the backend in a table-row. Defaults to *150*.
* **rowHtmlMaxHeight:** an integer, defining the maximum height of the image displayed at the backend in a table-row. Defaults to *150*.
* **imageSelectorStartFolder:** a string, if not *null* sets the initially opened folder in the image-library (relative to the */user-data/images*-folder). Defaults to *null*.
* **jpegQuality:** an integer, if set it defines the quality of the generated JPEG-file (if the image selected by the user is is in fact an JPEG-file, otherwise this value is ignored). *0* means lowest quality, *100* highest quality. If not set the JPEG-quality is determined by the appropriate value in the configuration.
* **additionalSizes:** an array defining additional versions of the image.
    - **id:** a string, defines an uniqe ID. By this ID the additional image can be referred to in the templates.
    - **maxWidth:** the same as above
    - **maxHeight:** the same as above
    - **forceWidth:** the same as above
    - **forceHeight:** the same as above
    - **jpegQuality:**  the same as above

## infoText

Displays an informative text, does not store any value.

### Parameters

* **text:** A HTML-encoded text to inform the backend-user about something interesting / important.

## link

Displays an textfield to enter a URL. Optionally displays additional buttons which enables the user to select a page and / or a file for download.

### Parameters

* **showLinkButton:** a boolean value, if *true* a button to select a page within the CMS is displayed. Defaults to *true*.
* **showDownloadButton:** a boolean value, if *true* a button to select a file to download from the download-library of the CMS is displayed. Defaults to *true*.
* **showNewWindow:** a boolean value, if *true* the user can select if the URL should be opened in a new window. Defaults to *true*.

## multiLineText

Displays a textarea-element.

### Parameters

* **cols**: an integer, defines the value for the *cols*-attribute of the textarea. Defaults to *40*.
* **rows**: an integer, defines the value for the *rows*-attribute of the textarea. Defaults to *5*.

## radioGroup

Displays a group of radio-buttons. Optionally each radio-button is displayed in a seperate line.

* **newLine:**  a boolean value, if *true* each radio-button is displayed in a seperate line
* **selectedValue:**  the initial selected value of the radio-group (only if no saved value is available, if an saved value is available the saved value is used)
* **radiobuttons:**  an array defining the radio-buttons of the group
 - **label:** a string, the displayed label of the radio-button
 - **value:** a string, the internal value of the radio-button

 ## singleLineText

 Displays an single line textfield (an input-field with the *type*-attribute set to *text*).

 ### Parameters

 None

## tinyMCE

Displays an instance of the TinyMCE WYSIWYG-editor ([https://www.tinymce.com](https://www.tinymce.com)).

### Parameters

* **cssFile:** a string, defines an absolute path to a custom CSS-file (using the *content_css*-parameter of TinyMCE). Defaults to *null*.
* **styleFormats:** an array defining custom style-formats (see [https://www.tinymce.com/docs/configure/content-formatting/#style_formats](https://www.tinymce.com/docs/configure/content-formatting/#style_formats)). Defaults to *false*.
