This keeps track of important changes to the 1.x branch. Important changes that need extra attention when uprading to v1.6.1. Besides these changes there were lots of bug fixes and core and speed improvements.

When you decide to upgrade to a new version, pay attention to the changes documented in this changelog, and the upgrade procedures [documented](http://docs.fuelphp.com/installation/upgrade.html).

### Important fixes, changes, notes. Read them carefully.

t.b.d.

### Backward compability notes

This is a hotfix release, that contains bugfixes only.

### Removed code (because it was deprecated in v1.5 or earlier)

This is a hotfix release, that contains bugfixes only.

### Code deprecated in v1.6 (to be removed in the next release)

This is a hotfix release, that contains bugfixes only.

### Security related

t.b.d.

### System changes

* Fixed broken CSS code in the welcome controller views.
* Improvement to the query analysis information displayed in the profiler (MySQL only).
* The included __Markdown__ library has been upgraded to v1.2.6.
* Lots of path processing improvement to have the framework work better on Windows.
* Finder now ignores the cache if there are permission issues on the cache file.

### Specific classes

* __Agent__: Don't try to fetch browser information if no user agent is present in the server data.
* __Arr__: New `previous_by_key()` method to fetch the previous key or value from an array using the current key.
* __Arr__: New `previous_by_value()` method to fetch the previous key or value from an array using the current value.
* __Arr__: New `next_by_key()` method to fetch the next key or value from an array using the current key.
* __Arr__: New `next_by_value()` method to fetch the next key or value from an array using the current value.
* __Controller_Rest__: Fixed using a controller method to determine the authentication status.
* __Controller_Rest__: Fixed warning when the format passed in the URL is not a valid format.
* __Crypt__: Now uses the file permissions defined in the file.php configuration file when generating the crypt configuration file.
* __Input__: New `headers` method allows you to fetch HTTP headers.
* __Inflector__: Method `friendly_title()` now correctly deals with apostrophes by replacing them with a separator.
* __Request_Curl__: Added support for the 'HEAD' method to the cURL driver.
* __Response__: New `redirect_back()` method to redirect back to the previous page in your application.
* __Session_Redis__ : Fixed recovering from expired sessions when using the Redis driver.

### Packages

* __Auth__: Fixed typo in the Simpleauth migation file, causing a missing 'group' column
* __Auth__: Ormauth's `create_user()` method now supports updating profile fields (which are mapped to EAV attributes) for compatibility with Simpleauth.
* __Auth__: Now includes an __OpAuth__ interface to integrate OAuth authentication with Simpleauth or Ormauth.
* __Auth__: When running migrations for Ormauth, groups and roles created now mimic the functionality of Simpleauth.
* __Oil__: Command processor updated to work from Windows' powershell.
* __Oil__: The `refine()` method of the Command processor now accepts arguments so you can call it from code with the same arguments as from the commandline.
* __Orm__: You can now create new EAV attributes by simply assigning a value to a new property (note: this disables Custom data for models with EAV support!).
* __Orm__: You can now use unset() to delete an EAV attribute.
* __Orm__: Several bugfixes in Model_Soft and Model_Temporal.
* __Parser__: You can now call Markdown::parse() from within a Twig template.