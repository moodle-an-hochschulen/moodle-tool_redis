Upgrading this plugin
=====================

This is an internal documentation for plugin developers with some notes what has to be considered when updating this plugin to a new Moodle major version.

General
-------

* Generally, this is a quite simple plugin with just one purpose.
* It does not rely on any fluctuating library functions and should remain quite stable between Moodle major versions.
* Thus, the upgrading effort is low.


Upstream changes
----------------

* This plugin inherits from the Redis cache store (`\cachestore_redis`) and from the Redis session handler (`\core\session\redis`) of Moodle core to connect to the Redis servers in exactly the same way as Moodle core does. `classes/local/store.php` reads the protected property `$redis`, `classes/local/sessionhandler.php` reads the protected properties `$host`, `$database` and `$connection` and calls `connect_to_redis()`. Check with each Moodle major version if these properties and this method still exist and still work the same way.


Automated tests
---------------

* The plugin has a good coverage with Behat tests which test all of the plugin's user stories.


Manual tests
------------

* There aren't any manual tests needed to upgrade this plugin.


Visual checks
-------------

* It might be advisable to have a look at the admin page of the plugin in the Moodle GUI as Moodle themes can always change small details in this area, especially the Bootstrap tabs, cards and accordion which are used on the page as well as the hit rate chart which is rendered with Moodle core's chart library.
