n98-magerun
===========

* autocomplete
* ccc
* help
* install
* list
* mysql-client
* open-browser
* script
* shell
* uninstall

**admin:**

* admin:notifications
* admin:user:change-password
* admin:user:create
* admin:user:delete
* admin:user:list

**cache:**

* cache:clean
* cache:disable
* cache:enable
* cache:flush
* cache:list

**cms:**

* cms:banner:toggle
* cms:page:publish

**config:**

* config:dump
* config:get
* config:search
* config:set

**customer:**

* customer:change-password
* customer:create
* customer:create:dummy
* customer:info
* customer:list

**db:**

* db:console
* db:drop
* db:create
* db:dump
* db:import
* db:info
* db:query

**design:**

* design:demo-notice

**dev:**

* dev:class:lookup
* dev:console
* dev:ide:phpstorm:meta
* dev:log
* dev:log:db
* dev:log:size
* dev:module:create
* dev:module:list
* dev:module:observer:list
* dev:module:rewrite:conflicts
* dev:module:rewrite:list
* dev:profiler
* dev:report:count
* dev:setup:script:attribute
* dev:symlinks
* dev:template-hints
* dev:template-hints-blocks
* dev:theme:duplicates
* dev:theme:list
* dev:translate:admin
* dev:translate:shop

**extension:**

* extension:download
* extension:install
* extension:list
* extension:search
* extension:upgrade

**index:**

* index:list
* index:reindex
* index:reindex:all

**local-config:**

* local-config:generate

**sys:**

* sys:check
* sys:cron:history
* sys:cron:list
* sys:cron:run
* sys:info
* sys:maintenance
* sys:modules:list
* sys:setup:compare-versions
* sys:setup:run
* sys:store:config:base-url:list
* sys:store:list
* sys:url:list
* sys:website:list

autocomplete
------------

* Description: <none>
* Usage: `autocomplete [command_name]`
* Aliases: <none>

The <info>console:autocomplete</info> will provide autocompletion facilities for shells.
For the moment, it just conveniently lists all commands in a shell friendly format.

  <info>php app/console console:autocomplete</info>

### Arguments:

**command_name:**

* Name: command_name
* Is required: no
* Is array: no
* Description: A command name to generate autocomplete options for
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

help
----

* Description: Displays help for a command
* Usage: `help [--xml] [--format="..."] [--raw] [command_name]`
* Aliases: <none>

The <info>help</info> command displays help for a given command:

  <info>php /home/cmuench/Workspaces/PHP/opensource/n98-magerun/bin/n98-magerun help list</info>

You can also output the help in other formats by using the <comment>--format</comment> option:

  <info>php /home/cmuench/Workspaces/PHP/opensource/n98-magerun/bin/n98-magerun help --format=xml list</info>

To display the list of available commands, please use the <info>list</info> command.

### Arguments:

**command_name:**

* Name: command_name
* Is required: no
* Is array: no
* Description: The command name
* Default: `'help'`

### Options:

**xml:**

* Name: `--xml`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: To output help as XML
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: To output help in other formats
* Default: `NULL`

**raw:**

* Name: `--raw`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: To output raw command help
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

install
-------

* Description: Install magento
* Usage: `install [--magentoVersion[="..."]] [--magentoVersionByName[="..."]] [--installationFolder[="..."]] [--dbHost[="..."]] [--dbUser[="..."]] [--dbPass[="..."]] [--dbName[="..."]] [--dbPort[="..."]] [--dbPrefix[="..."]] [--installSampleData[="..."]] [--useDefaultConfigParams[="..."]] [--baseUrl[="..."]] [--replaceHtaccessFile[="..."]] [--noDownload] [--only-download] [--forceUseDb[="..."]]`
* Aliases: <none>

### Options:

**magentoVersion:**

* Name: `--magentoVersion`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Magento version
* Default: `NULL`

**magentoVersionByName:**

* Name: `--magentoVersionByName`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Magento version name instead of order number
* Default: `NULL`

**installationFolder:**

* Name: `--installationFolder`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Installation folder
* Default: `NULL`

**dbHost:**

* Name: `--dbHost`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Database host
* Default: `NULL`

**dbUser:**

* Name: `--dbUser`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Database user
* Default: `NULL`

**dbPass:**

* Name: `--dbPass`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Database password
* Default: `NULL`

**dbName:**

* Name: `--dbName`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Database name
* Default: `NULL`

**dbPort:**

* Name: `--dbPort`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Database port
* Default: 3306

**dbPrefix:**

* Name: `--dbPrefix`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Table prefix
* Default: `NULL`

**installSampleData:**

* Name: `--installSampleData`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Install sample data
* Default: `NULL`

**useDefaultConfigParams:**

* Name: `--useDefaultConfigParams`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Use default installation parameters defined in the yaml file
* Default: `NULL`

**baseUrl:**

* Name: `--baseUrl`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Installation base url
* Default: `NULL`

**replaceHtaccessFile:**

* Name: `--replaceHtaccessFile`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Generate htaccess file (for non vhost environment)
* Default: `NULL`

**noDownload:**

* Name: `--noDownload`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: If set skips download step. Used when installationFolder is already a Magento installation that has to be installed on the given database.
* Default: `NULL`

**only-download:**

* Name: `--only-download`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Downloads (and extracts) source code.
* Default: `NULL`

**forceUseDb:**

* Name: `--forceUseDb`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: If --noDownload passed, force to use given database if it already exists.
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

list
----

* Description: Lists commands
* Usage: `list [--xml] [--raw] [--format="..."] [namespace]`
* Aliases: <none>

The <info>list</info> command lists all commands:

  <info>php /home/cmuench/Workspaces/PHP/opensource/n98-magerun/bin/n98-magerun list</info>

You can also display the commands for a specific namespace:

  <info>php /home/cmuench/Workspaces/PHP/opensource/n98-magerun/bin/n98-magerun list test</info>

You can also output the information in other formats by using the <comment>--format</comment> option:

  <info>php /home/cmuench/Workspaces/PHP/opensource/n98-magerun/bin/n98-magerun list --format=xml</info>

It's also possible to get raw list of commands (useful for embedding command runner):

  <info>php /home/cmuench/Workspaces/PHP/opensource/n98-magerun/bin/n98-magerun list --raw</info>

### Arguments:

**namespace:**

* Name: namespace
* Is required: no
* Is array: no
* Description: The namespace name
* Default: `NULL`

### Options:

**xml:**

* Name: `--xml`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: To output list as XML
* Default: `false`

**raw:**

* Name: `--raw`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: To output raw command list
* Default: `false`

**format:**

* Name: `--format`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: To output list in other formats
* Default: `NULL`

open-browser
------------

* Description: Open current project in browser <comment>(experimental)</comment>
* Usage: `open-browser [store]`
* Aliases: <none>

### Arguments:

**store:**

* Name: store
* Is required: no
* Is array: no
* Description: Store code or ID
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

script
------

* Description: Runs multiple n98-magerun commands
* Usage: `script [filename]`
* Aliases: <none>

### Arguments:

**filename:**

* Name: filename
* Is required: no
* Is array: no
* Description: Script file
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

shell
-----

* Description: Runs n98-magerun as shell
* Usage: `shell`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

uninstall
---------

* Description: Uninstall magento (drops database and empties current folder
* Usage: `uninstall [-f|--force]`
* Aliases: <none>

### Options:

**force:**

* Name: `--force`
* Shortcut: `-f`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

admin:notifications
-------------------

* Description: Toggles admin notifications
* Usage: `admin:notifications [--on] [--off]`
* Aliases: <none>

### Options:

**on:**

* Name: `--on`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch on
* Default: `false`

**off:**

* Name: `--off`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch off
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

admin:user:change-password
--------------------------

* Description: Changes the password of a adminhtml user.
* Usage: `admin:user:change-password [username] [password]`
* Aliases: <none>

### Arguments:

**username:**

* Name: username
* Is required: no
* Is array: no
* Description: Username
* Default: `NULL`

**password:**

* Name: password
* Is required: no
* Is array: no
* Description: Password
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

admin:user:create
-----------------

* Description: Create admin user.
* Usage: `admin:user:create [username] [email] [password] [firstname] [lastname]`
* Aliases: <none>

### Arguments:

**username:**

* Name: username
* Is required: no
* Is array: no
* Description: Username
* Default: `NULL`

**email:**

* Name: email
* Is required: no
* Is array: no
* Description: Email
* Default: `NULL`

**password:**

* Name: password
* Is required: no
* Is array: no
* Description: Password
* Default: `NULL`

**firstname:**

* Name: firstname
* Is required: no
* Is array: no
* Description: Firstname
* Default: `NULL`

**lastname:**

* Name: lastname
* Is required: no
* Is array: no
* Description: Lastname
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

admin:user:delete
-----------------

* Description: Delete admin user.
* Usage: `admin:user:delete [-f|--force] [id]`
* Aliases: <none>

//@todo nice format 

Arguments:
 id                    Username or Email

Options:
 --force (-f)          Force
 --help (-h)           Display this help message
 --quiet (-q)          Do not output any message
 --verbose (-v|vv|vvv) Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
 --version (-V)        Display this application version
 --ansi                Force ANSI output
 --no-ansi             Disable ANSI output
 --no-interaction (-n) Do not ask any interactive question
 --root-dir            Force magento root dir. No auto detection
 --skip-config         Do not load any custom config.
 --skip-root-check     Do not check if n98-magerun runs as root


admin:user:list
---------------

* Description: List admin users.
* Usage: `admin:user:list`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

cache:clean
-----------

* Description: Clean magento cache
* Usage: `cache:clean [type]`
* Aliases: `ccc`

### Arguments:

**type:**

* Name: type
* Is required: no
* Is array: no
* Description: Cache type code like "config"
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

cache:disable
-------------

* Description: Disables magento caches
* Usage: `cache:disable`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

cache:enable
------------

* Description: Enables magento caches
* Usage: `cache:enable`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

cache:flush
-----------

* Description: Flush magento cache storage
* Usage: `cache:flush`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

cache:list
----------

* Description: Lists all magento caches
* Usage: `cache:list`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

cms:banner:toggle
-----------------

* Description: Toggle a banner (Enterprise only)
* Usage: `cms:banner:toggle banner_id`
* Aliases: <none>

### Arguments:

**banner_id:**

* Name: banner_id
* Is required: yes
* Is array: no
* Description: Banner ID
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

cms:page:publish
----------------

* Description: Publish a CMS page revision (Enterprise only)
* Usage: `cms:page:publish page_id revision_id`
* Aliases: <none>

### Arguments:

**page_id:**

* Name: page_id
* Is required: yes
* Is array: no
* Description: Even if the Revision ID is unique, we require the page id for security reasons
* Default: `NULL`

**revision_id:**

* Name: revision_id
* Is required: yes
* Is array: no
* Description: Revision ID (the ID, not the sequential number)
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

config:dump
-----------

* Description: Dump merged xml config
* Usage: `config:dump [xpath]`
* Aliases: <none>

### Arguments:

**xpath:**

* Name: xpath
* Is required: no
* Is array: no
* Description: XPath to filter XML output
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

config:get
----------

* Description: Get a core config item
* Usage: `config:get [--scope-id="..."] [--decrypt] [--update-script] [path]`
* Aliases: <none>

If <info>path</info> is not set, all available config items will be listed.
The <info>path</info> may contain wildcards (*).
If <info>path</info> ends with a trailing slash, all child items will be listed. E.g.

    config:get web/ 
is the same as
    config:get web/*

### Arguments:

**path:**

* Name: path
* Is required: no
* Is array: no
* Description: The config path
* Default: `NULL`

### Options:

**scope-id:**

* Name: `--scope-id`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: The config value's scope ID
* Default: `NULL`

**decrypt:**

* Name: `--decrypt`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Decrypt the config value using local.xml's crypt key
* Default: `false`

**update-script:**

* Name: `--update-script`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Output as update script lines
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

config:search
-------------

* Description: Search system configuration descriptions.
* Usage: `config:search text`
* Aliases: <none>

                Searches the merged system.xml configuration tree <labels/> and <comments/> for the indicated text.

### Arguments:

**text:**

* Name: text
* Is required: yes
* Is array: no
* Description: The text to search for
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

config:set
----------

* Description: Set a core config item
* Usage: `config:set [--scope[="..."]] [--scope-id[="..."]] [--encrypt] path value`
* Aliases: <none>

### Arguments:

**path:**

* Name: path
* Is required: yes
* Is array: no
* Description: The config path
* Default: `NULL`

**value:**

* Name: value
* Is required: yes
* Is array: no
* Description: The config value
* Default: `NULL`

### Options:

**scope:**

* Name: `--scope`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: The config value's scope (default, websites, stores)
* Default: `'default'`

**scope-id:**

* Name: `--scope-id`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: The config value's scope ID
* Default: `'0'`

**encrypt:**

* Name: `--encrypt`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: The config value should be encrypted using local.xml's crypt key
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

customer:change-password
------------------------

* Description: Changes the password of a customer.
* Usage: `customer:change-password [email] [password] [website]`
* Aliases: <none>

### Arguments:

**email:**

* Name: email
* Is required: no
* Is array: no
* Description: Email
* Default: `NULL`

**password:**

* Name: password
* Is required: no
* Is array: no
* Description: Password
* Default: `NULL`

**website:**

* Name: website
* Is required: no
* Is array: no
* Description: Website of the customer
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

customer:create
---------------

* Description: Creates a customer.
* Usage: `customer:create [email] [password] [firstname] [lastname] [website]`
* Aliases: <none>

### Arguments:

**email:**

* Name: email
* Is required: no
* Is array: no
* Description: Email
* Default: `NULL`

**password:**

* Name: password
* Is required: no
* Is array: no
* Description: Password
* Default: `NULL`

**firstname:**

* Name: firstname
* Is required: no
* Is array: no
* Description: Firstname
* Default: `NULL`

**lastname:**

* Name: lastname
* Is required: no
* Is array: no
* Description: Lastname
* Default: `NULL`

**website:**

* Name: website
* Is required: no
* Is array: no
* Description: Website
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

customer:create:dummy
---------------------

* Description: Creates a dummy customers.
* Usage: `customer:create:dummy count locale [website]`
* Aliases: <none>

Supported Locales:

- cs_CZ
- ru_RU
- bg_BG
- en_US
- it_IT
- sr_RS
- sr_Cyrl_RS
- sr_Latn_RS
- pl_PL
- en_GB
- de_DE
- sk_SK
- fr_FR
- es_AR
- de_AT

### Arguments:

**count:**

* Name: count
* Is required: yes
* Is array: no
* Description: Count
* Default: `NULL`

**locale:**

* Name: locale
* Is required: yes
* Is array: no
* Description: Locale
* Default: `NULL`

**website:**

* Name: website
* Is required: no
* Is array: no
* Description: Website
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

customer:info
-------------

* Description: Show infos about a customer
* Usage: `customer:info [email] [website]`
* Aliases: <none>

### Arguments:

**email:**

* Name: email
* Is required: no
* Is array: no
* Description: Email
* Default: `NULL`

**website:**

* Name: website
* Is required: no
* Is array: no
* Description: Website of the customer
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

customer:list
-------------

* Description: Lists customers
* Usage: `customer:list [search]`
* Aliases: <none>

### Arguments:

**search:**

* Name: search
* Is required: no
* Is array: no
* Description: Search query
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

db:console
----------

* Description: Opens mysql client by database config from local.xml
* Usage: `db:console`
* Aliases: `mysql-client`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

db:drop
-------

* Description: Drop current database
* Usage: `db:drop [-f|--force]`
* Aliases: <none>

### Options:

**force:**

* Name: `--force`
* Shortcut: `-f`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

db:dump
-------

* Description: Dumps database with mysqldump cli client according to informations from local.xml
* Usage: `db:dump [-t|--add-time[="..."]] [-c|--compression="..."] [--only-command] [--print-only-filename] [--no-single-transaction] [--human-readable] [--stdout] [-s|--strip[="..."]] [-f|--force] [filename]`
* Aliases: <none>

### Arguments:

**filename:**

* Name: filename
* Is required: no
* Is array: no
* Description: Dump filename
* Default: `NULL`

### Options:

**add-time:**

* Name: `--add-time`
* Shortcut: `-t`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Adds time to filename (only if filename was not provided)
* Default: `NULL`

**compression:**

* Name: `--compression`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Compress the dump file using one of the supported algorithms
* Default: `NULL`

**only-command:**

* Name: `--only-command`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Print only mysqldump command. Do not execute
* Default: `false`

**print-only-filename:**

* Name: `--print-only-filename`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Execute and prints not output except the dump filename
* Default: `false`

**no-single-transaction:**

* Name: `--no-single-transaction`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not use single-transaction (not recommended, this is blocking)
* Default: `false`

**human-readable:**

* Name: `--human-readable`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Use a single insert with column names per row. Useful to track database differences, but significantly slows down a later import
* Default: `false`

**stdout:**

* Name: `--stdout`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Dump to stdout
* Default: `false`

**strip:**

* Name: `--strip`
* Shortcut: `-s`
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Tables to strip (dump only structure of those tables)
* Default: `NULL`

**force:**

* Name: `--force`
* Shortcut: `-f`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not prompt if all options are defined
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

db:import
---------

* Description: Imports database with mysql cli client according to database defined in local.xml
* Usage: `db:import [-c|--compression="..."] [--only-command] [filename]`
* Aliases: <none>

### Arguments:

**filename:**

* Name: filename
* Is required: no
* Is array: no
* Description: Dump filename
* Default: `NULL`

### Options:

**compression:**

* Name: `--compression`
* Shortcut: `-c`
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: The compression of the specified file
* Default: `NULL`

**only-command:**

* Name: `--only-command`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Print only mysql command. Do not execute
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

db:info
-------

* Description: Dumps database informations
* Usage: `db:info`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

db:query
--------

* Description: Executes an SQL query on the database defined in local.xml
* Usage: `db:query [--only-command] [query]`
* Aliases: <none>

### Arguments:

**query:**

* Name: query
* Is required: no
* Is array: no
* Description: SQL query
* Default: `NULL`

### Options:

**only-command:**

* Name: `--only-command`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Print only mysql command. Do not execute
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

design:demo-notice
------------------

* Description: Toggles demo store notice for a store view
* Usage: `design:demo-notice [--on] [--off] [--global] [store]`
* Aliases: <none>

### Arguments:

**store:**

* Name: store
* Is required: no
* Is array: no
* Description: Store code or ID
* Default: `NULL`

### Options:

**on:**

* Name: `--on`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch on
* Default: `false`

**off:**

* Name: `--off`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch off
* Default: `false`

**global:**

* Name: `--global`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Set value on default scope
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:class:lookup
----------------

* Description: Resolves a grouped class name
* Usage: `dev:class:lookup type name`
* Aliases: <none>

### Arguments:

**type:**

* Name: type
* Is required: yes
* Is array: no
* Description: The type of the class (helper|block|model)
* Default: `NULL`

**name:**

* Name: name
* Is required: yes
* Is array: no
* Description: The grouped class name
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:console
-----------

* Description: Opens PHP interactive shell with initialized Mage::app() <comment>(Experimental)</comment>
* Usage: `dev:console`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:ide:phpstorm:meta
---------------------

* Description: Generates meta data file for PhpStorm auto completion
* Usage: `dev:ide:phpstorm:meta [--stdout]`
* Aliases: <none>

### Options:

**stdout:**

* Name: `--stdout`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Print to stdout instead of file .phpstorm.meta.php
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:log
-------

* Description: Toggle development log (system.log, exception.log)
* Usage: `dev:log [--on] [--off] [--global] [store]`
* Aliases: <none>

### Arguments:

**store:**

* Name: store
* Is required: no
* Is array: no
* Description: Store code or ID
* Default: `NULL`

### Options:

**on:**

* Name: `--on`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch on
* Default: `false`

**off:**

* Name: `--off`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch off
* Default: `false`

**global:**

* Name: `--global`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Set value on default scope
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:log:db
----------

* Description: Turn on/off database query logging
* Usage: `dev:log:db [--on] [--off]`
* Aliases: <none>

### Options:

**on:**

* Name: `--on`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force logging
* Default: `false`

**off:**

* Name: `--off`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable logging
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:log:size
------------

* Description: Get size of log file
* Usage: `dev:log:size [log_filename]`
* Aliases: <none>

### Arguments:

**log_filename:**

* Name: log_filename
* Is required: no
* Is array: no
* Description: Name of log file.
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:module:create
-----------------

* Description: Create and register a new magento module.
* Usage: `dev:module:create [--add-blocks] [--add-helpers] [--add-models] [--add-setup] [--add-all] [--modman] [--add-readme] [--add-composer] [--author-name[="..."]] [--author-email[="..."]] [--description[="..."]] vendorNamespace moduleName [codePool]`
* Aliases: <none>

### Arguments:

**vendorNamespace:**

* Name: vendorNamespace
* Is required: yes
* Is array: no
* Description: Namespace (your company prefix)
* Default: `NULL`

**moduleName:**

* Name: moduleName
* Is required: yes
* Is array: no
* Description: Name of your module.
* Default: `NULL`

**codePool:**

* Name: codePool
* Is required: no
* Is array: no
* Description: Codepool (local,community)
* Default: `'local'`

### Options:

**add-blocks:**

* Name: `--add-blocks`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Adds blocks
* Default: `false`

**add-helpers:**

* Name: `--add-helpers`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Adds helpers
* Default: `false`

**add-models:**

* Name: `--add-models`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Adds models
* Default: `false`

**add-setup:**

* Name: `--add-setup`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Adds SQL setup
* Default: `false`

**add-all:**

* Name: `--add-all`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Adds blocks, helpers and models
* Default: `false`

**modman:**

* Name: `--modman`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Create all files in folder with a modman file.
* Default: `false`

**add-readme:**

* Name: `--add-readme`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Adds a readme.md file to generated module
* Default: `false`

**add-composer:**

* Name: `--add-composer`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Adds a composer.json file to generated module
* Default: `false`

**author-name:**

* Name: `--author-name`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Author for readme.md or composer.json
* Default: `NULL`

**author-email:**

* Name: `--author-email`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Author for readme.md or composer.json
* Default: `NULL`

**description:**

* Name: `--description`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Description for readme.md or composer.json
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:module:list
---------------

* Description: List all installed modules
* Usage: `dev:module:list`
* Aliases: `sys:modules:list`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:module:observer:list
------------------------

* Description: Lists all registered observers
* Usage: `dev:module:observer:list [type]`
* Aliases: <none>

### Arguments:

**type:**

* Name: type
* Is required: no
* Is array: no
* Description: Observer type (global, admin, frontend)
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:module:rewrite:conflicts
----------------------------

* Description: Lists all magento rewrite conflicts
* Usage: `dev:module:rewrite:conflicts [--log-junit="..."]`
* Aliases: <none>

### Options:

**log-junit:**

* Name: `--log-junit`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Log conflicts in JUnit XML format to defined file.
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:module:rewrite:list
-----------------------

* Description: Lists all magento rewrites
* Usage: `dev:module:rewrite:list`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:profiler
------------

* Description: Toggles profiler for debugging
* Usage: `dev:profiler [--on] [--off] [--global] [store]`
* Aliases: <none>

### Arguments:

**store:**

* Name: store
* Is required: no
* Is array: no
* Description: Store code or ID
* Default: `NULL`

### Options:

**on:**

* Name: `--on`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch on
* Default: `false`

**off:**

* Name: `--off`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch off
* Default: `false`

**global:**

* Name: `--global`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Set value on default scope
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:report:count
----------------

* Description: Get count of report files
* Usage: `dev:report:count`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:setup:script:attribute
--------------------------

* Description: Creates attribute script for a given attribute code
* Usage: `dev:setup:script:attribute entityType attributeCode`
* Aliases: <none>

### Arguments:

**entityType:**

* Name: entityType
* Is required: yes
* Is array: no
* Description: Entity Type Code like catalog_product
* Default: `NULL`

**attributeCode:**

* Name: attributeCode
* Is required: yes
* Is array: no
* Description: Attribute Code
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:symlinks
------------

* Description: Toggle allow symlinks setting
* Usage: `dev:symlinks [--on] [--off] [--global] [store]`
* Aliases: <none>

### Arguments:

**store:**

* Name: store
* Is required: no
* Is array: no
* Description: Store code or ID
* Default: `NULL`

### Options:

**on:**

* Name: `--on`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch on
* Default: `false`

**off:**

* Name: `--off`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch off
* Default: `false`

**global:**

* Name: `--global`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Set value on default scope
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:template-hints
------------------

* Description: Toggles template hints
* Usage: `dev:template-hints [--on] [--off] [store]`
* Aliases: <none>

### Arguments:

**store:**

* Name: store
* Is required: no
* Is array: no
* Description: Store code or ID
* Default: `NULL`

### Options:

**on:**

* Name: `--on`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch on
* Default: `false`

**off:**

* Name: `--off`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch off
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:template-hints-blocks
-------------------------

* Description: Toggles template hints block names
* Usage: `dev:template-hints-blocks [--on] [--off] [store]`
* Aliases: <none>

### Arguments:

**store:**

* Name: store
* Is required: no
* Is array: no
* Description: Store code or ID
* Default: `NULL`

### Options:

**on:**

* Name: `--on`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch on
* Default: `false`

**off:**

* Name: `--off`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch off
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:theme:duplicates
--------------------

* Description: Find duplicate files in your theme
* Usage: `dev:theme:duplicates [--log-junit="..."] theme [originalTheme]`
* Aliases: <none>

### Arguments:

**theme:**

* Name: theme
* Is required: yes
* Is array: no
* Description: Your theme
* Default: `NULL`

**originalTheme:**

* Name: originalTheme
* Is required: no
* Is array: no
* Description: Original theme to comapre. Default is "base/default"
* Default: `'base/default'`

### Options:

**log-junit:**

* Name: `--log-junit`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Log duplicates in JUnit XML format to defined file.
* Default: `NULL`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:theme:list
--------------

* Description: Lists all available themes
* Usage: `dev:theme:list`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:translate:admin
-------------------

* Description: Toggle inline translation tool for admin
* Usage: `dev:translate:admin [--on] [--off]`
* Aliases: <none>

### Options:

**on:**

* Name: `--on`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch on
* Default: `false`

**off:**

* Name: `--off`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch off
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

dev:translate:shop
------------------

* Description: Toggle inline translation tool for shop
* Usage: `dev:translate:shop [--on] [--off] [store]`
* Aliases: <none>

### Arguments:

**store:**

* Name: store
* Is required: no
* Is array: no
* Description: Store code or ID
* Default: `NULL`

### Options:

**on:**

* Name: `--on`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch on
* Default: `false`

**off:**

* Name: `--off`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Switch off
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

extension:download
------------------

* Description: Download magento-connect package
* Usage: `extension:download package`
* Aliases: <none>

### Arguments:

**package:**

* Name: package
* Is required: yes
* Is array: no
* Description: Packge to download
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

extension:install
-----------------

* Description: Install magento-connect package
* Usage: `extension:install package`
* Aliases: <none>

### Arguments:

**package:**

* Name: package
* Is required: yes
* Is array: no
* Description: Packge to install
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

extension:list
--------------

* Description: List magento connection extensions
* Usage: `extension:list [search]`
* Aliases: `extension:search`

### Arguments:

**search:**

* Name: search
* Is required: no
* Is array: no
* Description: Search string
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

extension:upgrade
-----------------

* Description: Upgrade magento-connect package
* Usage: `extension:upgrade package`
* Aliases: <none>

### Arguments:

**package:**

* Name: package
* Is required: yes
* Is array: no
* Description: Package to upgrade
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

index:list
----------

* Description: Lists all magento indexes
* Usage: `index:list`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

index:reindex
-------------

* Description: Reindex a magento index by code
* Usage: `index:reindex [index_code]`
* Aliases: <none>

### Arguments:

**index_code:**

* Name: index_code
* Is required: no
* Is array: no
* Description: Code of indexer.
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

index:reindex:all
-----------------

* Description: Reindex all magento indexes
* Usage: `index:reindex:all`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

local-config:generate
---------------------

* Description: Generates local.xml config
* Usage: `local-config:generate [db-host] [db-user] [db-pass] [db-name] [session-save] [admin-frontname]`
* Aliases: <none>

### Arguments:

**db-host:**

* Name: db-host
* Is required: no
* Is array: no
* Description: Database host
* Default: `NULL`

**db-user:**

* Name: db-user
* Is required: no
* Is array: no
* Description: Database user
* Default: `NULL`

**db-pass:**

* Name: db-pass
* Is required: no
* Is array: no
* Description: Database password
* Default: `NULL`

**db-name:**

* Name: db-name
* Is required: no
* Is array: no
* Description: Database name
* Default: `NULL`

**session-save:**

* Name: session-save
* Is required: no
* Is array: no
* Description: Session storage adapter
* Default: `NULL`

**admin-frontname:**

* Name: admin-frontname
* Is required: no
* Is array: no
* Description: Admin front name
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

n98:db:truncate-tables
----------------------

* Description: Deletes data of some defined tables like "log" etc. 
* Usage: `n98:db:truncate-tables`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

n98:doc:generate
----------------

* Description: Adds missing documentations
* Usage: `n98:doc:generate [--prefix[="..."]]`
* Aliases: <none>

### Options:

**prefix:**

* Name: `--prefix`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: yes
* Description: Vendor prefix
* Default: `array ()`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

n98:qa:check-documentation
--------------------------

* Description: Check if project contains a documentation
* Usage: `n98:qa:check-documentation [--log-junit="..."] [--prefix[="..."]]`
* Aliases: <none>

### Options:

**log-junit:**

* Name: `--log-junit`
* Shortcut: <none>
* Accept value: yes
* Is value required: yes
* Is multiple: no
* Description: Log duplicates in JUnit XML format to defined file.
* Default: `NULL`

**prefix:**

* Name: `--prefix`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: yes
* Description: Vendor prefix
* Default: `array ()`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:check
---------

* Description: Checks Magento System
* Usage: `sys:check`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:cron:history
----------------

* Description: Lists last executed jobs
* Usage: `sys:cron:history`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:cron:list
-------------

* Description: Lists all cronjobs
* Usage: `sys:cron:list`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:cron:run
------------

* Description: Runs a cronjob by job code
* Usage: `sys:cron:run [job]`
* Aliases: <none>

### Arguments:

**job:**

* Name: job
* Is required: no
* Is array: no
* Description: Job code
* Default: `NULL`

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:info
--------

* Description: Prints infos about the current magento system.
* Usage: `sys:info`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:maintenance
---------------

* Description: Toggles maintenance mode.
* Usage: `sys:maintenance [--on] [--off]`
* Aliases: <none>

### Options:

**on:**

* Name: `--on`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force maintenance mode
* Default: `false`

**off:**

* Name: `--off`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable maintenance mode
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:setup:compare-versions
--------------------------

* Description: Compare module version with core_resource table.
* Usage: `sys:setup:compare-versions [--ignore-data]`
* Aliases: <none>

### Options:

**ignore-data:**

* Name: `--ignore-data`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Ignore data updates
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:setup:run
-------------

* Description: Runs all new setup scripts.
* Usage: `sys:setup:run`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:store:config:base-url:list
------------------------------

* Description: Lists all base urls
* Usage: `sys:store:config:base-url:list`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:store:list
--------------

* Description: Lists all installed store-views
* Usage: `sys:store:list`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:url:list
------------

* Description: Get all urls.
* Usage: `sys:url:list [--add-categories] [--add-products] [--add-cmspages] [--add-all] [stores] [linetemplate]`
* Aliases: <none>

### Arguments:

**stores:**

* Name: stores
* Is required: no
* Is array: no
* Description: Stores (comma-separated list of store ids)
* Default: `NULL`

**linetemplate:**

* Name: linetemplate
* Is required: no
* Is array: no
* Description: Line template
* Default: `'{url}'`

### Options:

**add-categories:**

* Name: `--add-categories`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Adds categories
* Default: `false`

**add-products:**

* Name: `--add-products`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Adds products
* Default: `false`

**add-cmspages:**

* Name: `--add-cmspages`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Adds cms pages
* Default: `false`

**add-all:**

* Name: `--add-all`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Adds categories, products and cms pages
* Default: `false`

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`

sys:website:list
----------------

* Description: Lists all websites
* Usage: `sys:website:list`
* Aliases: <none>

### Options:

**help:**

* Name: `--help`
* Shortcut: `-h`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this help message.
* Default: `false`

**quiet:**

* Name: `--quiet`
* Shortcut: `-q`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not output any message.
* Default: `false`

**verbose:**

* Name: `--verbose`
* Shortcut: `-v|-vv|-vvv`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
* Default: `false`

**version:**

* Name: `--version`
* Shortcut: `-V`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Display this application version.
* Default: `false`

**ansi:**

* Name: `--ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Force ANSI output.
* Default: `false`

**no-ansi:**

* Name: `--no-ansi`
* Shortcut: <none>
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Disable ANSI output.
* Default: `false`

**no-interaction:**

* Name: `--no-interaction`
* Shortcut: `-n`
* Accept value: no
* Is value required: no
* Is multiple: no
* Description: Do not ask any interactive question.
* Default: `false`

**root-dir:**

* Name: `--root-dir`
* Shortcut: <none>
* Accept value: yes
* Is value required: no
* Is multiple: no
* Description: Force magento root dir. No auto detection
* Default: `NULL`
