### No technical knowledge?

For those who have no technical knowledge, Contact [pHAlkaline](https://phalkaline.net), for all the necessary services to put this software at your service.

Free support at http://groups.google.com/group/phkondo

### Requirements
  * HTTP Server with mod_rewrite or similar.
  * PHP 7
  * PHP ext-openssl.
  * MariaDB / MySQL 5.1 or higher.
  * All built-in drivers require PDO. You should make sure you have the correct PDO extensions installed.
  * NOT MANDATORY, pHKondo requires [wkhtmltopdf](https://wkhtmltopdf.org/) for PDF generation. 

If you are unsure whether your server meets these requirements, please check with your host or webmaster before proceeding with the installation.

## Create Database

Create a new MySQL database (`utf8` charset and `utf8_general_ci` collation)

## Downloaded .zip from pHKondo

Extract zip file to your [phkondo_directory]

Set [phkondo_directory]/app/tmp directory to writable

Open http://[pHKondoURL]/install 

or go to manual install -> https://github.com/pHAlkaline/phkondo/wiki/Install#manualy

## Using Composer

You can install pHKondo using [Composer](https://getcomposer.org/)

Run:

`php composer.phar create-project phalkaline/phkondo [phkondo_directory]`

If Composer is installed globally, run:

`composer create-project -s stable phalkaline/phkondo [phkondo_directory]` for stable version 

`composer create-project -s dev phalkaline/phkondo [phkondo_directory]` for latest dev version

Set [phkondo_directory]/app/tmp directory to writable

Open http://[pHKondoURL]/install or Goto -> https://github.com/pHAlkaline/phkondo/wiki/Install#manualy

## With Git and Composer 

Run:

`git clone https://github.com/pHAlkaline/phkondo.git [phkondo directory]`

`cd [phkondo directory] `

`git tag -l`  to see Tagged versions list 

`git checkout tags/[tag_name]` where [tag_name] is your selected stable version, or skip, if you want to keep master ( latest but unstable version )

`composer update`

Set [phkondo_directory]/app/tmp directory to writable

Open http://[pHKondoURL]/install or Goto -> https://github.com/pHAlkaline/phkondo/wiki/Install#manualy

## Downloaded .zip from GitHub 

Extract zip file to your [phkondo_directory]

### with composer

`cd [phkondo directory]`

`composer update`

Set [phkondo_directory]/app/tmp directory to writable

Open http://[pHKondoURL]/install or Goto -> https://github.com/pHAlkaline/phkondo/wiki/Install#manualy


## Manualy
  
Copy `[phkondo_directory]/app/Config/core_phapp.php.default` and save as `core_phapp.php` 

Copy `[phkondo_directory]/app/Config/bootstrap_phapp.php.default` and save as `bootstrap_phapp.php` 

Copy `[phkondo_directory]/app/Config/email.php.default` and save as `email.php`

Copy `[phkondo_directory]/app/Config/email_notifications.php.default` and save as `email_notifications.php`

Copy `[phkondo_directory]/app/Config/database.php.default` and save as `database.php`

Goto -> https://github.com/pHAlkaline/phkondo/wiki/Install#set-database

## Set Database
Create a new MySQL database (`utf8` charset and `utf8_general_ci` collation) if not already ..

### Config database access
Edit `[phkondo_directory]/app/Config/database.php`, change the details for your database connection at $default and save. 

### Create database tables
#### With SQL Files
in your SQL Editor/PHPMyAdmin run these two SQL dump files in given order:

`[phkondo_directory]/app/Config/Schema/phkondo.sql`

`[phkondo_directory]/app/Plugin/Feedback/Config/Schema/feedback.sql`

### Load tables data
in your SQL Editor/PHPMyAdmin run this SQL dump file:

`[phkondo_directory]/app/Config/Schema/phkondodata.sql`

other translated files available. 

`[phkondo_directory]/app/Config/Schema/phkondodata_eng.sql` English

`[phkondo_directory]/app/Config/Schema/phkondodata_por.sql` Portuguese and others....
 
demonstation condo data can be loaded with 

`[phkondo_directory]/app/Config/Schema/phkondo-democondo.sql` .. others also available


### Translations
For database data translation edit `[phkondo_directory]/app/Config/Schema/phkondodata.sql` before install

Goto ( IMPORTANT STEP ) -> https://github.com/pHAlkaline/phkondo/wiki/Install#secure


## Secure

Edit `[phkondo_directory]/app/Config/core_phapp.php` file , search for Security.salt and change some random characters.

Do the same with Security.cipherSeed but use only numbers

[example here](http://www.luizz.it/479/cakephp-security-salt-e-security-cipherseed/) except our file is core_phapp.php

search for Access.open and change value to true

Save core_phapp.php

Open http://[pHKondoURL]/users

If errors or a blank screen appears goto [Troubleshooting And Debug section](https://github.com/pHAlkaline/phkondo/wiki/Troubleshooting)

Everything ok? 

edit each user and set new passwords, or add new users.

After done edit `[phkondo_directory]/app/Config/core_phapp.php` file , search for Access.open and change the value back to false

Save core_phapp.php 

edit `[phkondo_directory]/app/Config/email.php` for email.

edit `[phkondo_directory]/app/Config/email_notifications.php` for email notifications.

edit `[phkondo_directory]/app/Config/bootstrap_phapp.php` for pHKondo settings.

## Run 

Open **http://[pHKondoURL]/** Or Open **http://[pHKondoURL]/install**

## PDF Files 

To output PDF files pHKondo requires wkhtmltopdf engine at your system https://wkhtmltopdf.org/ 

edit `[phkondo_directory]/app/Config/bootstrap_phapp.php` file,

You will find settings for CakePdf, look for CakePdf.binary and set full path to your wkhtmltopdf engine ex: 'binary' => '/usr/bin/wkhtmltopdf', 

look for CakePdf.phkondo.active and set 'active'=> true


Have fun!!