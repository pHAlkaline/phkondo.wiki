### No technical knowledge?

For those who have no technical knowledge, Contact [pHAlkaline](http://phalkaline.eu), for all the necessary knowledge to put this software at your service.

Free support at http://groups.google.com/group/phkondo

### Requirements
  * HTTP Server with mod_rewrite or similar.
  * PHP 5.6 or higher.
  * PHP ext-openssl.
  * MySQL 5.1 or higher.
  * All built-in drivers require PDO. You should make sure you have the correct PDO extensions installed.

If you are unsure whether your server meets these requirements, please check with your host or webmaster before proceeding with the installation.

## Downloaded .zip from pHKondo

Extract zip file to your [phkondo_directory]

Set [phkondo_directory]/app/tmp directory to writable
 
Copy `[phkondo_directory]/app/Config/core_phapp.php.default` and save as `core_phapp.php` 

Copy `[phkondo_directory]/app/Config/bootstrap_phapp.php.default` and save as `bootstrap_phapp.php` 

Copy `[phkondo_directory]/app/Config/database.php.default` and save as `database.php`

Goto -> https://github.com/pHAlkaline/phkondo/wiki/Install#set-database

## Downloaded .zip from GitHub 

Extract zip file to your [phkondo_directory]

if you have Composer instaled 

`cd [phkondo directory]`

`composer update`

Set [phkondo_directory]/app/tmp directory to writable

Copy `[phkondo_directory]/app/Config/core_phapp.php.default` and save as `core_phapp.php` 

Copy `[phkondo_directory]/app/Config/bootstrap_phapp.php.default` and save as `bootstrap_phapp.php`

Copy `[phkondo_directory]/app/Config/database.php.default` and save as `database.php` 

Goto -> https://github.com/pHAlkaline/phkondo/wiki/Install#set-database

else continue ..

It may be necessary to create `vendor/cakephp`
Download https://github.com/cakephp/cakephp/archive/2.10.22.zip and extract it at `[phkondo_directory]/vendor/cakephp/` 

Rename cakephp-2-10.22 to cakephp to became `[phkondo_directory]/vendor/cakephp/cakephp`  not `[phkondo_directory]/vendor/cakephp/cakephp-2.10.22` 
( it must exist 2 cakephp directories, one inside other .. dont worry )

`cd [phkondo directory]/app/Plugin `

`git clone --single-branch --branch 2.2.9 git://github.com/cakephp/debug_kit.git DebugKit`

`git clone https://github.com/ceeram/clear_cache.git ClearCache`

`git clone https://github.com/pHAlkaline/cakephp-feedback-plugin.git Feedback`

Set [phkondo_directory]/app/tmp directory to writable 

Copy `[phkondo_directory]/app/Config/core_phapp.php.default` and save as `core_phapp.php` 

Copy `[phkondo_directory]/app/Config/bootstrap_phapp.php.default` and save as `bootstrap_phapp.php`

Copy `[phkondo_directory]/app/Config/database.php.default` and save as `database.php` 

Goto -> https://github.com/pHAlkaline/phkondo/wiki/Install#set-database

## With Composer

You can install pHKondo using [Composer](https://getcomposer.org/)

Download Composer or update:
 
`composer self-update`

Run:

`php composer.phar create-project phalkaline/phkondo [phkondo_directory]`

If Composer is installed globally, run:

`composer create-project -s stable phalkaline/phkondo [phkondo_directory]` for stable version 

`composer create-project -s dev phalkaline/phkondo [phkondo_directory]` for latest dev version

Set [phkondo_directory]/app/tmp directory to writable

Copy `[phkondo_directory]/app/Config/core_phapp.php.default` and save as `core_phapp.php`

Copy `[phkondo_directory]/app/Config/bootstrap_phapp.php.default` and save as `bootstrap_phapp.php` 

Copy `[phkondo_directory]/app/Config/database.php.default` and save as `database.php`

Goto -> https://github.com/pHAlkaline/phkondo/wiki/Install#set-database

## With Git and Composer 

Run:

`git clone https://github.com/pHAlkaline/phkondo.git`

`cd [phkondo directory] `

`composer update`

Set [phkondo_directory]/app/tmp directory to writable

Copy `[phkondo_directory]/app/Config/bootstrap_phapp.php.default` and save as `bootstrap_phapp.php` 

Goto -> https://github.com/pHAlkaline/phkondo/wiki/Install#set-database

## With Git

Run:

`git clone https://github.com/pHAlkaline/phkondo.git`

`cd [phkondo directory] `

`git clone -b 2.10.22 https://github.com/cakephp/cakephp.git vendor/cakephp/cakephp`

`cd [phkondo directory]/app/Plugin `

`git clone --single-branch --branch 2.2.9 https://github.com/cakephp/debug_kit.git DebugKit`

`git clone https://github.com/ceeram/clear_cache.git ClearCache`

`git clone https://github.com/pHAlkaline/cakephp-feedback-plugin.git Feedback`

Set [phkondo_directory]/app/tmp directory to writable

Copy `[phkondo_directory]/app/Config/core_phapp.php.default` and save as `core_phapp.php`

Copy `[phkondo_directory]/app/Config/bootstrap_phapp.php.default` and save as `bootstrap_phapp.php` 

Goto -> https://github.com/pHAlkaline/phkondo/wiki/Install#set-database



## Set Database
Create a new MySQL database (`utf8` charset and `utf8_general_ci` collation)

### Config database access
Edit `[phkondo_directory]/app/Config/database.php`, change the details for your database connection at $default and save. 

### Create database tables
#### With command line ( Shell Commands )
go to [phkondo_directory]/app directory and run these commands in given order:

`console/cake Migrations.migration run all`

`console/cake Migrations.migration run all -p Feedback`

#### With SQL Files
in your SQL Editor/PHPMyAdmin run these two SQL dump files in given order:

`[phkondo_directory]/app/Config/Schema/phkondo.sql`

`[phkondo_directory]/app/Plugin/Feedback/Config/Schema/feedback.sql`

### Load tables data
in your SQL Editor/PHPMyAdmin run this SQL dump file:

`[phkondo_directory]/app/Config/Schema/phkondodata.sql`

### Translations
For database data translation edit `[phkondo_directory]/app/Config/Schema/phkondodata.sql` before install

Goto ( IMPORTANT STEP ) -> https://github.com/pHAlkaline/phkondo/wiki/Install#secure


## Secure

Edit `[phkondo_directory]/app/Config/core_phapp.php` file , search for Security.salt and change some random characters.

Do the same with Security.cipherSeed but use only numbers

[example here](https://cakephp.thomasv.nl/) except our file is core_phapp.php

Save core_phapp.php

Edit `[phkondo_directory]/app/Config/bootstrap_phapp.php` file , search for Access.open and change value to true

Save bootstrap_phapp.php

Open http://[pHKondoURL]/users

If errors or a blank screen appears goto [Troubleshooting And Debug section](https://github.com/pHAlkaline/phkondo/wiki/Troubleshooting)

Everything ok? 

edit each user and set new passwords, or add new users.

After done edit `[phkondo_directory]/app/Config/bootstrap_phapp.php` file , search for Access.open and change the value back to false

bootstrap_phapp.php also contains some other pHKondo settings, use it!!

Save bootstrap_phapp.php 


## Run 

Open http://[pHKondoURL]/



Have fun!!