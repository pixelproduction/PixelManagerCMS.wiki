# Installation

## Files

* Upload all files to the root of your webspace (installing in subfolder is just as fine by the way)
* make the subfolder */user-data* and all it's files and subfolders writeable for PHP (in some cases the the permissions need to be set to 0777, in most cases 0775 should be sufficient)

## Database

* set up a new MySQL-database
* import the contents of the file *database-setup.sql* into the new database

## Change the config-file

* open the file */system/custom/config/main.config.php*
* change the settings for the database to match the settings of your newly created database (the *database*-key)
* if you installed the CMS into a subfolder you need to change the value for *baseUrl* accordingly

## Change the .htaccess-file if necessary

* if you installed the CMS into a subfolder you need to change the value for *RewriteBase* accordingly
* if you get an server-error (error codes 5xx) try to deactivate the line *SetEnv APPLICATION_ENV development*, some web-hosts do not support this directive.

## Have fun :-)

### Frontend

When everything worked as expected you should be able to see a simple "Hello world"-page when you open your website's domain in your browser.

### Backend

Open [www.yourdomain.com]/admin in your browser. You should see a login-page. By default the admin has the user-credentials *demo* / *demo*. 

## Important: Change the user-credentials

Change the user-credentials immediately! To do so, klick "Administrator" to the upper right hand after logging in. There you can set a new password and save it by klicking the green "Save"-button at the bottom. 
