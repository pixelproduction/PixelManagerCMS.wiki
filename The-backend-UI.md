[[_TOC_]]

# Overview

After login you are presented with a menu-bar at the top and the site-structure at the left side. 

The backend is multi-tabbed. Every page and every item in the menu-bar will open in it's own tab. 

# Site structure

The structure of the website is displayed as a tree-view which works mostly like the tree-views found in all modern OSes. You can select multiple pages by holding the control- or shift-keys. Right-clicking opens the context-menu. Pages can be moved around the tree and sorted by dragging and dropping them. You can edit the content of a page with a double-click on it's title.

# Page properties

Every page has a set of properties which can be edited by selecting a page and then clicking *Properties* in the context-menu. 

The most important setting is **URL / folder name**: it sets the (partial) URL of the page as well as the name of the directory in the *user-data/pages*-folder. The name is mandatory and must be uniqe in it's branch of the tree. If the website is multi-lingual you can set a translated URL for every language via **Alias URLs**.

The **Page title**-fieldset lets you define a title in the navigation for the page (seperatly for every available language).

The field **Page type** sets the used template. You can change it after creation but keep in mind that you loose all the content of a page whenever the template is switched.
In the "Visibility"-tab you can set for each language if the page should be visible in the navigation.

The **Access control**-tab gives you the possibility to define which backend-users are allowed to edit the page.

The **Miscellaneous**-tab controls for example if the page is active (is reachable at the frontend by it's URL).

**Tip:** it is possible to set the properties of multiple pages at the same time. Just select the desired pages before clicking "Properties" in the menu. If one of the selected pages contains sub-pages you are then asked if the changes apply to the sub-pages as well.

# Page content

By double-clicking a page in the tree you can edit its content. The actual structure of the containers and fields is different for every project as it is defined by the developer who sets up the templates.

You can use the button "Save and preview" at the bottom to see how the edited page actually looks.

**Important:** The changes will not be visible to the visitors of the website at first. You need to publish the new version of the page explicitly. You can do so by right-clicking the page in the tree and selecting "Publish" in the context-menu.

# Images and Downloads

You can use the **Images**-tab to upload and manage images. When editing the page content some fields let you select images from the image-folder. When the page is saved, the images are copied from the main image-folder to the folder of the page.

The **Downloads**-tab works similar. But in contrast to images the files ARE NOT COPIED to the page's folder when the page is saved. The page only links to the file in the download-folder.

# Users and user groups

The CMS features a simple user administration. 

There are two groups of users: *Administrators* and normal *users* (simply refered to as *users*).

While administrators are never restricted in any form, users need to member of an user-group with the appropriate rights to perform any action.

Every user can be member of any number of user-groups.

Every user-group defines which actions are permitted (create, edit, publish, delete). Furthermore an user-group defines which custom backend-modules can be accessed by its users.

Only administrators can edit the users and user-groups and only they have permission to change the **Access control**-tab in the page-properties. So before an user can edit a page, an administrator has to grant him the appropriate rights. By default an user does not have any right.

**Important note:** Every user-group has an property called *Level* (wich defaults to zero). If an user is member of an user-group with a higher value for *Level* than the user-groups assigned to the page then he is granted access. This mechanism allows to define some user-groups with an higher level of access who can automatically access all pages which can be accessed by lower-level users without explicitly assigning their user-group to the pages.

# Settings

The **Settings**-tab lets you define an entry-page and and 404-error-page individually for each language. Furthermore it gives you some control over the page cache.

# Input language

At the right hand side of the menu-bar at the top you find the language selection. You can select one of the available languages as the input language. You may select a secondary input-language. If you do so all translatable fields will be split into two columns.

When switching languages you do not need to reopen anything, all tabs get informed about the new setting and update their content accordingly.

Every field can be translated individually. If no translation has been set for the selected language it is displayed grayed and a plus-sign (**+**) is available on the right hand side. By clicking the plus-sign you can define a translation. The plus-sign is then changed to a minus-sign (**-**). You can click on the minus-sign to remove the translation for the selected language.

By default every field is translatable (even images). The template-developer can define fields as untranslatable however.

At the frontend the system always tries to show as much meaningful content as possible. If there is no translation available for the field the system will substitute the content for this field from another language. Which one can be set in the configuration.