# Standard DataEditor plugins

## assignDataTableRows

Displays two columns of DataTable-items. The available items on the left and the currently assigned items on the right.

### Parameters

* **dataTableClassName (mandatory):** the name of the *DataTable*-descendant


### Example

```php
[
    'type' => 'assignDataTableRows',
    'id' => 'assignedProducts',
    'caption' => 'Assigned products',
    'parameters' => [
        'dataTableClassName' => 'products',
    ]
]
```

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

* **newLine:** a boolean value, if *true* each checkbox/label-combination is displayed in a seperate row. Defaults to *true*.
* **checkboxes:** an array defining the checkboxes
    - **id:** the ID of the checkbox
    - **label:** the label (visible only at the backend)
    - **checked:** a boolean value, defines if the checkbox is initially checked (only if no saved value is available, if an saved value is available the saved value is used)

### Example

```php
[
    'type' => 'checkboxGroup',
    'id' => 'aGroupOfCheckboxes',
    'caption' => 'A group of checkboxes',
    'parameters' => [
        'newLine' => false,
        'checkboxes' => [
            [
                'id' => 'test1',
                'label' => 'Checkbox 1',
                'checked' => false
            ],
            [
                'id' => 'test2',
                'label' => 'Checkbox 2',
                'checked' => true
            ],
            [
                'id' => 'test3',
                'label' => 'Checkbox 3',
                'checked' => false
            ]
        ]
    ]
]

```

In this example the saved values can be accessed in the template as follows:

```smarty
{if $aGroupOfCheckboxes.test1 == true}
    <p>Checkbox 1 is checked</p>
{/if}
{if $aGroupOfCheckboxes.test2 == true}
    <p>Checkbox 2 is checked</p>
{/if}
{if $aGroupOfCheckboxes.test3 == true}
    <p>Checkbox 3 is checked</p>
{/if}
```

## datePicker

Displays an DatePicker-widget (with the optional possibility to set the time in addition to the date).

### Parameters

* **time:** a boolean value, if *true* the user can pick a time, too

### Example

```php
[
    'type' => 'datePicker',
    'id' => 'pickADate',
    'caption' => 'Pick a date',
    'parameters' => [
        'time' => true,
    ]
]
```

In templates the value of the DatePicker-widget is returned as a unix timestamp, which can be used as a parameter for the time-related functions of PHP. To make things easier the CMS offers a Smarty plugin to format unix timestamps. See the following example:

```smarty
<!-- should output a date like 20.5.2015 -->
<p>{$pickADate|date:'d.m.Y.'}</p>
```

## dropdown

Displays an HTML select-element.

### Parameters

* **options:** an array defining the options-tags within the select-tag
 - **label:** a string, the displayed label of the list-item
 - **value:** a string, the internal value of the list-item
* **selectedValue:** the initial value of the select-tag (only if no saved value is available, if an saved value is available the saved value is used)

### Example

```php
[
    'type' => 'dropdown',
    'id' => 'aSelectBox',
    'caption' => 'A select box',
    'parameters' => [
        'selectedValue' => '1',
        'options' => [
            [
                'label' => 'Option 1',
                'value' => '1'
            ],
            [
                'label' => 'Option 2',
                'value' => '2'
            ],
            [
                'label' => 'Option 3',
                'value' => '3'
            ]
        ]
    ]
]

```

## hiddenData

An invisible element to store internal data in which should be saved but not be visible to or editable by the user.

### Parameters

None

### Example

```php
[
    'type' => 'hiddenData',
    'id' => 'invisibleData',
    'caption' => 'Invisible data',
    'parameters' => []
]
```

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

### Example

```php
[
    'type' => 'image',
    'id' => 'image',
    'caption' => 'An image',
    'parameters' => [
        'forceWidth' => 200,
        'forceHeight' => 150,
        'jpegQuality' => 100,
        'additionalSizes' => [
            [
                'id' => 'popup'
                'maxWidth' => 1024,
                'maxHeight' => 768,
                'jpegQuality' => 75
            ],
            [
                'id' => 'original'
            ]
        ]
    ]
]
```

The example above creates 3 different versions of a selected image. One forced to a size of 200x150 pixels, one downsampled to a maximum size of 1024x768 pixels and one version which is just a copy of the original image. See the example below to see how an image can be used in a template:

```smarty
{if $image.url != ''}
    <p>
        Small version: <img src="{$image.url}" width="{$image.width}" height="{$image.height}">
    </p>
    <p>
        Bigger version: <img src="{$image.additionalSizes.popup.url}" width="{$image.additionalSizes.popup.width}" height="{$image.additionalSizes.popup.height}">
    </p>
    <p>
        Original size: <img src="{$image.additionalSizes.original.url}" width="{$image.additionalSizes.original.width}" height="{$image.additionalSizes.original.height}">
    </p>
{/if}

```

## infoText

Displays an informative text, does not store any value.

### Parameters

* **text:** A HTML-encoded text to inform the backend-user about something interesting / important.

### Example

```php
[
    'type' => 'infoText',
    'id' => 'information',
    'caption' => 'Information',
    'parameters' => [
        'text' => '<strong>Important:</strong> Please note that ...',
    ]
]
```

## link

Displays an text-field to enter an URL. Optionally displays additional buttons which enables the user to select a page and / or a file to download.

### Parameters

* **showLinkButton:** a boolean value, if *true* a button to select a page within the CMS is displayed. Defaults to *true*.
* **showDownloadButton:** a boolean value, if *true* a button to select a file to download from the download-library of the CMS is displayed. Defaults to *true*.
* **showNewWindow:** a boolean value, if *true* the user can select if the URL should be opened in a new window. Defaults to *true*.

### Example

```php
[
    'type' => 'link',
    'id' => 'aLink',
    'caption' => 'A link',
    'parameters' => [
        'showLinkButton' => true,
        'showDownloadButton' => true,
        'showNewWindow' => true
    ]
]
```

See the example below to see how a link can be displayed in a template:

```smarty
{if $aLink.url != ''}
    <a href="{$aLink.url}"{if $aLink.target != ''} target="{$aLink.target}"{/if}>A linked text</a>
{/if}
```

## multiLineText

Displays a textarea-element.

### Parameters

* **cols**: an integer, defines the value for the *cols*-attribute of the textarea. Defaults to *40*.
* **rows**: an integer, defines the value for the *rows*-attribute of the textarea. Defaults to *5*.

### Example

```php
[
    'type' => 'multiLineText',
    'id' => 'description',
    'caption' => 'A description',
    'parameters' => [
        'rows' => 3
    ]
]
```

## radioGroup

Displays a group of radio-buttons. Optionally each radio-button is displayed in a seperate line.

* **newLine:**  a boolean value, if *true* each radio-button is displayed in a seperate line
* **selectedValue:** the initial selected value of the radio-group (only if no saved value is available, if an saved value is available the saved value is used)
* **radiobuttons:** an array defining the radio-buttons of the group
    - **label:** a string, the displayed label of the radio-button
    - **value:** a string, the internal value of the radio-button

### Example

```php
[
    'type' => 'radioGroup',
    'id' => 'aRadioGroup',
    'caption' => 'A group of radio-buttons',
    'parameters' => [
        'newLine' => true,
        'selectedValue' => '1',
        'radiobuttons' => [
            [
                'id' => 'test1',
                'label' => 'Radio 1',
                'value' => '1'
            ],
            [
                'id' => 'test2',
                'label' => 'Radio 2',
                'value' => '2'
            ],
            [
                'id' => 'test3',
                'label' => 'Radio 3',
                'value' => '3'
            ]
        ]
    ]
]
```

## singleLineText

Displays an single line textfield (an input-field with the *type*-attribute set to *text*).

### Parameters

None

### Example

```php
[
    'type' => 'singleLineText',
    'id' => 'name',
    'caption' => 'Name',
    'parameters' => []
]
```

## tinyMCE

Displays an instance of the TinyMCE WYSIWYG-editor ([https://www.tinymce.com](https://www.tinymce.com)).

### Parameters

* **cssFile:** a string, defines an absolute path to a custom CSS-file (using the *content_css*-parameter of TinyMCE). Defaults to *null*.
* **styleFormats:** an array defining custom style-formats (see [https://www.tinymce.com/docs/configure/content-formatting/#style_formats](https://www.tinymce.com/docs/configure/content-formatting/#style_formats)). Defaults to *false*.

### Example

```php
[
    'type' => 'tinyMCE',
    'id' => 'name',
    'caption' => 'Name',
    'parameters' => [
        'cssFile' => APPLICATION_ROOT . 'system/custom/frontend/public/css/tiny_mce.css'
    ]
]
```
