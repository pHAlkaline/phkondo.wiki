### Database

edit `[phkondo_directory]/app/Config/database.php` file for database settings.

### Email

edit `[phkondo_directory]/app/Config/email.php` file for email settings.

edit `[phkondo_directory]/app/Config/email_notifications.php` file for email notification settings.


### Other Settings

Edit `[phkondo_directory]/app/Config/bootstrap_app.ini` file for some settings like language, date format, file uploads, pdf engine settings, site maintenance and other.

**Language**

Your default language is defined at

`Application.languageDefault = por`

Use 'eng' for English , 'por' for Portuguese, 'deu' for german , 'spa' for spanish ….

**Time Zone**

Your selected timezone is defined at

`;Server TimeZone, Europe/Lisbon`

`Config.server_timezone = Europe/Lisbon`

`;User TimeZone, Europe/Lisbon`

`Config.timezone = Europe/Lisbon`

This setting is used on dates and time fields and database records.
If your server is set with a different time zone, you can use this setting to inform pHKondo to use your local timezone.
list of time zones supported http://php.net/manual/en/timezones.php

**Date Format**

pHKondo has many fields that are “Dates” , configure 'dateFormat' and 'dateFormatSimple' to change the data format for pHKondo. 

`; system and pHKondo dateFormats`

`Application.databaseDateFormat = Y-m-d`

`Application.dateFormat = d-m-Y H:i:s`

`Application.dateFormatSimple = d-m-Y`

`Application.calendarDateFormat = dd-mm-yyyy` 


more about date format http://php.net/manual/en/function.date.php

**PDF Files**

pHKondo uses CakePdf lib which will use a PDF engine to convert HTML to PDF.

Engines included in the plugin:
* DomPdf (^0.8)
* Mpdf (^8.0.4)
* Tcpdf (^6.3)
* WkHtmlToPdf **RECOMMENDED ENGINE**

Community maintained engines:
* [PDFreactor](https://github.com/jmischer/cake-pdfreactor)


*Requirements*

* One of the following render engines: DomPdf, Mpdf, Tcpdf or wkhtmltopdf
* pdftk (optional) See: http://www.pdflabs.com/tools/pdftk-the-pdf-toolkit

_**pHKondo uses WkHtmlToPdf engine , its required to install at your system [wkhtmltopdf]( https://wkhtmltopdf.org/ ), you are free to use other engines, but we do not support this.**_

Settings at `[phkondo_directory]/app/Config/bootstrap_app.ini` file.

look for lines starting with CakePdf 

important settings are CakePdf.phkondo.active must be true , and CakePdf.binary with full path to your wkhtmltopdf file.

**Maintenance**

pHKondo has a maintenance mode, just set. 

`MaintenanceManager.start = 01-01-2000 00:00:00`

 change '01-01-2000 00:00:00' to the start date

`MaintenanceManager.duration = 2`

and '2' with duration in hours

`MaintenanceManager.site_offline_url=true`

true or false , with true - Offline will destroy user sessions

When your server reaches 10-04-2015 19:20 the pHKondo app will go to Maintenance mode for 2 hours and automatically logout all users. 
This is useful when you are updating your pHKondo. 
