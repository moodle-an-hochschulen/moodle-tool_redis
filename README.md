moodle-tool_redis
=================

[![Moodle Support](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmoodle-an-hochschulen%2Fmoodle-tool_redis%2FMOODLE_503_STABLE%2Fversion.php&search=supported%5Cs%2A%3D%5Cs%2A%28%3F%3A%5C%5B%7Carray%5Cs%2A%5C%28%29%5Cs%2A%28%5Cd%290%3F%28%5Cd%2B%29&replace=%241.%242&label=Moodle&color=orange)](#requirements)
[![Moodle Plugin CI](https://github.com/moodle-an-hochschulen/moodle-tool_redis/actions/workflows/moodle-plugin-ci.yml/badge.svg?branch=MOODLE_503_STABLE)](https://github.com/moodle-an-hochschulen/moodle-tool_redis/actions?query=workflow%3A%22Moodle+Plugin+CI%22+branch%3AMOODLE_503_STABLE)
[![Moodle Marketplace](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fmarketplace.moodle.com%2Fplugins%2Ftool_redis&search=Installations%3A%5Cs%2A%28%5Cd%2B%29&replace=%241%20sites&label=Moodle%20Marketplace&color=orange)](https://marketplace.moodle.com/plugins/tool_redis)
[![CAMP](https://camp-registry.org/badge/tool_redis.svg)](https://camp-registry.org/plugin/tool_redis.html)
[![MDL Shield](https://img.shields.io/endpoint?url=https%3A%2F%2Fmdlshield.com%2Fapi%2Fbadge%2Ftool_redis)](https://mdlshield.com/plugins/tool_redis)
[![License GPL-3.0](https://img.shields.io/github/license/moodle-an-hochschulen/moodle-tool_redis?color=lightgrey)](https://github.com/moodle-an-hochschulen/moodle-tool_redis/blob/main/COPYING.txt)
[![GitHub contributors](https://img.shields.io/github/contributors/moodle-an-hochschulen/moodle-tool_redis)](https://github.com/moodle-an-hochschulen/moodle-tool_redis/graphs/contributors)

Moodle plugin which adds a Redis management GUI to Moodle site administration.


Requirements
------------

This plugin requires Moodle 5.3+


Motivation for this plugin
--------------------------

For performance reasons, Moodle should always be run with a Caching backend. Redis is such a caching backend which Moodle can connect to. Unfortunately, Redis is kind of a black box and doesn't provide a management interface by default.

This plugin adds a compact Redis management page to Moodle site administration. It shows the most important statistics of each Redis server which Moodle uses as cache store or as session store (hit rate, memory, uptime, connections, persistence and the number of keys per database), the full INFO response of the server for the details and allows Moodle administrators to flush a Redis database directly from within Moodle.


Installation
------------

Install the plugin like any other plugin to folder
/admin/tool/redis

See http://docs.moodle.org/en/Installing_plugins for details on installing Moodle plugins


Usage & Settings
----------------

After installing the plugin, it is active and fully working.

To use the plugin, please visit:
Site administration -> Server -> Redis management.

The Redis management page shows one tab per Redis cache store instance which is configured in Site administration -> Plugins -> Caching -> Configuration.

If Redis is configured as session handler in config.php ($CFG->session_handler_class = '\core\session\redis' together with the $CFG->session_redis_* settings), the page shows an additional tab for the Redis session store.

For each Redis server, the page shows the hit rate, the memory usage, the uptime, the connection statistics, the persistence status and the number of keys per database. If a Redis server holds more than one database, the page tells you which of the databases is used by the Moodle cache store or by the Moodle session handler.

Each database can be flushed with the corresponding button after a confirmation. The details section at the bottom of the page shows the full INFO response of the Redis server.

If there isn't any Redis cache store instance configured yet and Redis is not configured as session handler either, the Redis management page redirects you to the cache store configuration.


Capabilities
------------

This plugin does not add any additional capabilities.


Scheduled Tasks
---------------

This plugin does not add any additional scheduled tasks.


Message providers
-----------------

This plugin does not add any additional message providers.


Checks API
----------

This plugin does not add any additional checks to the System status page.


CLI tools
---------

This plugin does not provide any additional CLI tools.


Expert settings for config.php
------------------------------

There aren't any expert settings without GUI setting which could be defined in config.php only.


How this plugin works
---------------------

This plugin works in a really simple way. It adds an admin tool page to Moodle's site administration tree and restricts access to this admin tool page to Moodle administrators (and other users having the moodle/site:config capability).

The plugin connects to the Redis servers in exactly the same way as the Redis cache store and the Redis session handler from Moodle core do. It re-uses the connection code of these two core components, so all connection options of the cache store configuration and of the session handler configuration (host and port, Unix socket, TLS encryption, password, cluster mode, connection and read timeouts) are supported without any additional configuration. For a Redis cluster, the page shows one tab per master node of the cluster.

The statistics are gathered with a single INFO command per Redis server. Flushing a database is done with the FLUSHDB command. Flushing the whole Redis instance (i.e. all of its databases, including data which is not Moodle cache data, like sessions) is not possible with this plugin.


Backup & Restore
----------------

This plugin does not store any data which is relevant for / included in backup & restore.


Security considerations
-----------------------

The flush operation of the Redis management page is protected against cross-site request forgery with Moodle's sesskey and is only possible for users having the moodle/site:config capability. Please note that flushing a Redis database deletes all keys in this database, not only the keys of the Moodle cache store. If you flush the database which holds the Moodle sessions, all users (including yourself) are logged out.


Theme support
-------------

This plugin is developed and tested on Moodle Core's Boost theme.
It should also work with Boost child themes, including Moodle Core's Classic theme. However, we can't support any other theme than Boost.


Plugin repositories
-------------------

This plugin is published and regularly updated in the Moodle plugins repository:
https://marketplace.moodle.com/plugins/tool_redis

The latest development version can be found on Github:
https://github.com/moodle-an-hochschulen/moodle-tool_redis


Deployment recommendations
--------------------------

Please use only the tagged releases of this plugin on your productive Moodle sites. In the Git repository, each official release has a corresponding tag.

The branches of the Git repository, namely main and the MOODLE_xxx_STABLE branches, contain the ongoing development of this plugin. We do our best to keep them in a working and production-ready state, but a commit on these branches may not have passed all automated tests yet or a backported change may contain glitches which have not been spotted yet and which need further fixing. In very rare cases, the history of a branch may even be rewritten by a force-push, which may break your deployment if you simply pull a branch.

If you deploy a tagged release instead, you can be sure that all automated tests have passed and that you deploy exactly the releases which we consider stable.


Bug and problem reports / Support requests
------------------------------------------

This plugin is carefully developed and thoroughly tested, but bugs and problems can always appear.

Please report bugs and problems on Github:
https://github.com/moodle-an-hochschulen/moodle-tool_redis/issues

We will do our best to solve your problems, but please note that due to limited resources we can't always provide per-case support.


Security issues
---------------

Security issues are handled in a separate process and must not be reported as public issues. Please see the file SECURITY.md of this plugin for details.


Feature proposals
-----------------

Due to limited resources, the functionality of this plugin is primarily implemented for our own local needs and published as-is to the community. We are aware that members of the community will have other needs and would love to see them solved by this plugin.

Please issue feature proposals on Github:
https://github.com/moodle-an-hochschulen/moodle-tool_redis/issues

Please create pull requests on Github:
https://github.com/moodle-an-hochschulen/moodle-tool_redis/pulls

We are always interested to read about your feature proposals or even get a pull request from you, but please accept that we can handle your issues only as feature _proposals_ and not as feature _requests_.


Moodle release support
----------------------

Due to limited resources, this plugin is only maintained for the most recent major release of Moodle as well as the most recent LTS release of Moodle. Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.

Apart from these maintained releases, previous versions of this plugin which work in legacy major releases of Moodle are still available as-is without any further updates. The only exception are security fixes, which are backported to more Moodle releases. Please see the file SECURITY.md of this plugin for details.

There may be several weeks after a new major release of Moodle has been published until we can do a compatibility check and fix problems if necessary. If you encounter problems with a new major release of Moodle - or can confirm that this plugin still works with a new major release - please let us know on Github.

If you are running a legacy version of Moodle, but want or need to run the latest version of this plugin, you can get the latest version of the plugin, remove the line starting with $plugin->requires from version.php and use this latest plugin version then on your legacy Moodle. However, please note that you will run this setup completely at your own risk. We can't support this approach in any way and there is an undeniable risk for erratic behavior.


PHP support
-----------

This plugin is developed and primarily tested on the latest PHP version which is supported by the underlying Moodle core release.
In addition, it is automatically tested by Moodle Plugin CI on the older PHP versions which are supported by this Moodle core release.

If you are interested in the details, please have a look at the PHP versions which are tested for each Moodle core release:
https://github.com/moodle-an-hochschulen/moodle-workflows/blob/main/.github/workflows/moodle-plugin-ci.matrix/matrix.json


Upgrading from previous versions
--------------------------------

This plugin should be updatable in a straightforward way, updating from one arbitrary release to another subsequent arbitrary release.

We try to avoid breaking changes as possible. But if they cannot be avoided, they are mentioned in the CHANGES.md files. Thus, please read that file thoroughly when updating the plugin.


Translating this plugin
-----------------------

This Moodle plugin is shipped with an english language pack only. All translations into other languages must be managed through AMOS (https://lang.moodle.org) by what they will become part of Moodle's official language pack.

As the plugin creator, we manage the translation into german for our own local needs on AMOS. Please contribute your translation into all other languages in AMOS where they will be reviewed by the official language pack maintainers for Moodle.


Browser support
---------------

This plugin is mainly developed and tested on Firefox and automatically tested on Chrome.
However, it is expected to work with all browsers which are supported by Moodle core.

If spot any glitch in a particular browser, please raise a ticket on Github with screenshots and steps to reproduce.


Dark mode support
-----------------

This plugin is primarily developed on Moodle Core's light mode.
However, we do spot checks in dark mode as well and try to make sure that the Moodle user experience in dark mode is not impeded by this plugin.

If spot any glitch in dark mode which is caused by this plugin, please raise a ticket on Github with screenshots and steps to reproduce.


Right-to-left support
---------------------

This plugin has not been tested with Moodle's support for right-to-left (RTL) languages.
If you want to use this plugin with a RTL language and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Moodle Workplace™ support
-------------------------

This plugin has not been tested on [Moodle Workplace™](https://moodle.com/products/workplace).
If you want to use this plugin on Moodle Workplace™ and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Maintainers
-----------

The plugin is maintained by\
Moodle an Hochschulen e.V.


Copyright
---------

The copyright of this plugin is held by\
Moodle an Hochschulen e.V.

Individual copyrights of individual developers are tracked in PHPDoc comments and Git commits.


Initial copyright
-----------------

This plugin was initially built, maintained and published by\
Ulm University\
Communication and Information Centre (kiz)\
Alexander Bias

It was contributed to the Moodle an Hochschulen e.V. plugin catalogue in 2022.


Credits
-------

Until version v5.3-r1, this plugin was a simple wrapper for the Valkey Stats management GUI by Helmut K. C. Tessarek (https://github.com/tessus/valkey-stats). The current implementation does not use any third-party code anymore, but its feature set is still inspired by Valkey Stats.


Use of AI coding tools
----------------------

We would like to state that AI coding tools are used in the development and maintenance of this plugin. Their work is not necessarily marked as such, neither in the code nor in the Git commit messages or in the authorship of the Git commits.

However, all code changes, including code which was created or modified by AI coding tools, are reviewed by a human plugin maintainer.


License
-------

This plugin is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This plugin is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

The full text of the license is shipped with this plugin in the file COPYING.txt and is also available on https://www.gnu.org/licenses/gpl-3.0.html.
