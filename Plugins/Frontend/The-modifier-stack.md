# The modifier-stack

The modifier-stack is a core mechanism to prepare the raw data stored in the JSON-files for display at the frontend.

Usually there is no need to intervene at such a low level in the CMS. But in some cases it may be an interesting point for intervention. So here's how it works...

The configuration defines an array called **dataModifiers**, which usually looks like this:

```
#!php
system/core/config/main.config.php
<?php return array(
    // [...]
    'dataModifiers' => array(
        'mergeLanguages'    => array('position' => 100, 'classFile' => APPLICATION_ROOT . 'system/core/frontend/data-modifiers/MergeLanguagesModifier.php', 'className' => 'MergeLanguagesModifier'),
        'sortArrays'        => array('position' => 200, 'classFile' => APPLICATION_ROOT . 'system/core/frontend/data-modifiers/SortArraysModifier.php', 'className' => 'SortArraysModifier'),
        'dataEditorPlugins' => array('position' => 300, 'classFile' => APPLICATION_ROOT . 'system/core/frontend/data-modifiers/DataEditorPluginsModifier.php', 'className' => 'DataEditorPluginsModifier'),
    )
    // [...]
); ?>
```

The keys **classFile** and **className** work just like their conterparts in the configuration-arrays for the plugins and modules. The important difference is the key **position**. The functionality to sort the modifiers is built into the system because it is a crucial function of the modifier-stack to let the modifiers work on the same data one after another. So the order of execution is most important.

Every modifier is a sub-class of **DataModifier** (located in *system/core/library/DataModifier.php*). This class provides a number of methods to walk and modify the nested associative array representing the requested page's data.

Each modifier is designed to do one single task. So it is easy to exchange one of them to a custom one.

The core-system by default executes three modifiers in the following order:

1. **MergeLanguagesModifier**: reduces the multi-lingual data to the requested language.
2. **SortArraysModifier**: Sorts all automatically sorted arrays
3. **DataEditorPluginsModifier**: Applys the frontend's DataEditor-plugins to all fields using a hook with the ID Plugins::DATA_EDITOR_PLUGIN_PREPARE_FOR_OUTPUT