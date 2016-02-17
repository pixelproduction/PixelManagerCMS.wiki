[TOC]

# Page templates

The Smarty template-files for displaying the pages at the frontend reside in the directory *system/custom/frontend/templates/pages*. It's important to know that the core-system does not define any frontend templates. The CMS is designed around the idea that each project has it's own custom design.

Which template-file is used to display a specific page depends on which template was selected in the page's properties at the backend. The backend users can switch templates at any time (although the page's content will be lost while doing it).

If the project has more than one page-templates it may be reasonable to use Smarty's template-inheritance feature, [as documented on the Smarty website](http://www.smarty.net/docs/en/advanced.features.template.inheritance.tpl).

Using this feature it is possible to have one main (*parent*) template for the base layout and a number of *child*-templates which contain only the parts of the HTML-code distinctive to them while inheriting everything else from the parent template.

For example we could create a base layout:

```
#!html
system/custom/frontend/templates/layout.tpl
<!DOCTYPE HTML>
<html>
    <head>
        <title>{block name='pageTitle'}{/block}</title>
    </head>
    <body>
        <header>
            <img src="{$publicUrl}logo.png" alt="A cool logo">
            <nav>
                <ul>
                    <!-- [...] -->
                </ul>
            </nav>
        </header>
        {block name="content"}{/block}
    </bod>
</html>
```

Then we would create a template-file for a page with three columns like this:

```
#!html
system/custom/frontend/templates/pages/3-columns.tpl
{block name="pageTitle"}{$head.title}{/block}
{block name="content" append}
    <section class="news-column">
        {$news}
    </section>
    <section class="main-column">
        {$main}
    </section>
    <section class="sidebar-column">
        {$sidebar}
    </section>
{/block}
```

And a second template-file for a page containing only a single column:

```
#!html
system/custom/frontend/templates/pages/single-column.tpl
{block name="pageTitle"}{$head.title}{/block}
{block name="content" append}
    <section class="single-column">
        {$content}
    </section>
{/block}
```

Looking at the examples above you can see that the two page-templates only define the HTML-code which makes them distinctive. The HTML skeleton and the <header>-tag containing the logo and the navigation are inherited from the parent template.

# Element templates

Every element has it's own Smarty template-file. They are loaded separately into their own instance of Smarty. The output of all the elements in a container inside a page is concatenated and assigned to the page's template. The ID of the content-block is used as the name of the variable.

**Important:** Because the elements templates and the page's template are loaded into seperate instances of Smarty it's unfortunately impossible to access the page's variables from the elements templates and vice versa.

# Standard template variables

The CMS assigns a set of predefined variables to each instance of Smarty which contain vital information about the page and the context.     

- **$baseUrl**: The base url of the project, without protocol and server (in most cases just "/").
- **$languageId**: The ID of the current language.
- **$languages**: An array with the available languages defined in the configuration.
- **$pageFiles**: The absolute path to the page's files.
- **$pageFilesUrl**: The absolute URL to the page's files.
- **$pageId**: The ID of the current page.
- **$pageUrl**: The absolute URL of the current page.
- **$publicUrl**: The absolute URL of the public-folder (*system/custom/frontend/public*), where all the files of the site's design are located.
- **$templateId**: The ID of the currently used page-template.
- **$uniqueId**: The unique ID of the current page (only if set at the backend via the page's properties, defaults to an empty string)