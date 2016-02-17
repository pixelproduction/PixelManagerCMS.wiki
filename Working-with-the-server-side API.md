[TOC]

# Why are there so many singletons?

Many key parts of the CMS were implemented using the [Singleton-pattern](https://en.wikipedia.org/wiki/Singleton_pattern). We used them mostly for things wich encapsulate global data (like the *Config* or *DataStructure*) or functionality which is vital for the CMS, is used in many places and does not change (like *Db*). They are easy to use because they are available in every context and do not have to be instantiated.

# The Config singleton

The *Config* is a key part of the CMS. You can use it everywhere like

```
#!php
<?php
	$value = Config::get()->key;
?>
```

Because *Config::get()* returns an instance of *RecursiveArrayObject* you can get go as deep as you want, for example:

```
#!php
<?php
	$value = Config::get()->backendLanguages->list->de->name;
	// Should print "Deutsch"
	echo $value;
?>
```

If you need the whole configuration-array as an actual array you can use *Config::getArray()*.

# The Request singleton

The *Request* singleton contains all vital information about the current HTTP-request.
One important information is for example *Request::isFrontend()* which tells you if the frontend has been requested (*true*) or the backend (*false*). *Request::isSecure()* tells you, if the connection is secure (HTTPS is used). *Request::getParam()* and *Request::postParam()* read the get-/post-variables and return the value for the requested key if it set or the default-value you can provide as a second parameter.

# The Db singleton

The CMS uses PHP´s PDO-library to connect to the database. The *Db* singleton provides a couple of functions to make life a bit easier. 

# The DataStructure singleton



# The Pages class



# The PageContent class


