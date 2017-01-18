### Troubleshooting And Debug

We can help install and configure pHKondo to your needs. Please contact about installation services.

pHKondo is based on CakePHP 2 witch requires some configuration on your server for mod_rewrite

http://book.cakephp.org/2.0/en/installation/url-rewriting.html

Self-Help Troubleshooting.

If you are looking for PHP Errors and Warnings, you can enable the “Debug” flags located in app/Config/core_phapp.php.

edit `app/Config/core_phapp.php` at line - `Configure::write('debug', 0)`.

Production Mode:

`Configure::write('debug', 0)` : No error messages, errors, or warnings shown. Flash messages redirect.

Development Mode:

`Configure::write('debug', 1)` : Errors and warnings shown, model caches refreshed, flash messages halted.

`Configure::write('debug', 2)` : As in 1, but also with full debug messages and SQL output.

Then errors should be displayed either in your web browser or in your server's error.log file. 


**Support, Questions, Suggestions, New Developments, Help use the Community Forum at http://groups.google.com/group/phkondo