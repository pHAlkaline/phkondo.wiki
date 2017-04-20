### Translate 

The i18n features of pHKondo use po files as their translation source.
This makes them easily to integrate with tools like poedit and other common translation tools.
One of the best ways for applications to reach a larger audience is to cater for multiple languages.
This can often prove to be a daunting task, but the internationalization and localization features in pHKondo make it much easier.

First, it’s important to understand some terminology.

Internationalization refers to the ability of an application to be localized.
The term localization refers to the adaptation of an application to meet specific language (or culture) requirements (i.e., a “locale”).
Internationalization and localization are often abbreviated as i18n and l10n respectively; 18 and 10 are the number of characters between the first and last character.

pHKondo will look for your po files in the following locations:

`[phkondo_directory]/app/Locale/<locale>/LC_MESSAGES/<domain>.po`
`[phkondo_directory]/app/Plugin/<pluginame>/Locale/<locale>/LC_MESSAGES/<domain>.po`

The default domain is ‘default’, therefore your locale folder would look something like this: 

`[phkondo_directory]/app/Locale/eng/LC_MESSAGES/default.po` (English)
`[phkondo_directory]/app/Locale/fra/LC_MESSAGES/default.po` (French)
`[phkondo_directory]/app/Locale/por/LC_MESSAGES/default.po` (Portuguese)

So if you need to translate pHKondo just create these po files files for your language.

To create or edit your po files it’s recommended that you do not use your favorite editor.
To create a po file for the first time for your language you should copy the entire folder to the correct location and change the the contents on default.po, cake.po and validation.po files.

Example → create Spanish this way: 

copy `[phkondo_directory]/app/Locale/eng/` contents to `[phkondo_directory]/app/Locale/spa/`.

copy `[phkondo_directory]/app/Plugin/<pluginame>/Locale/eng/` contents to `[phkondo_directory]/app/Plugin/<pluginame>/Locale/spa/`.

Edit `LC_MESSAGES/*.po` files,
 
translating only msgstr fields to your language

msgid “July” , msgid stays the same.

msgstr “Julio” , msgstr is translation of msgid ( English ) to your language ( Spanish ).
 
After translation please send us your translation so that we can include on next pHKondo versions.


Unless you’re familiar with po file format, it’s quite easy to create an invalid po file or to save it as the wrong charset (if you’re editing manually, use UTF-8 to avoid problems). 

There are free tools such as PoEdit which make editing and updating your po files an easy task; especially for updating an existing po files.

For database translation edit `[phkondo_directory]/app/Config/Schema/phkondodata_eng.sql` translate values and save with your locale three-character code.

For quick user guide edit `[phkondo_directory]/Quick-User-Guide-pHKondo-eng` translate and save with your locale three-character code.

The three-character locale codes ( eng , por , spa, ita ) conform to the ISO 639-2 standard.

https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes

How To add your new translation:

Goto app/Config/bootstrap_phapp.php file and add your language at Language.list settings array 

    /**  
    * Languages available
    */
    Configure::write('Config.language', 'eng');
    Configure::write('Language.list', array(
        'eng' => 'English',
        'ita' => 'Italiano',
        'por' => 'Português',
        'spa' => 'Español',
        'xxx' => 'YOUR LANGUAGE'
    ));

"spa","por","ita" , "xxx" must be the same name as the directory inside phkondo/app directory. 