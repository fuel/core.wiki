This keeps track of important changes to the 1.x branch.

When you decide to upgrade to a new version, pay attention to the changes documented in this changelog, and the upgrade procedures [documented](http://docs.fuelphp.com/installation/upgrade.html).

### Important fixes, changes, notes. Read them carefully.

No changes.

### Backward compability notes

__Orm__: You can no longer use property assignment to create a custom property on a model object if that model implements an EAV container. It will set an EAV value instead.

### Removed code (because it was deprecated in v1.6 or earlier)

__Orm__: calling `find()` with no parameters or with a single parameter that is `null` will return `null` as a result. It will no longer throw an exception.

### Code deprecated in v1.7 (to be removed in the next release)

No changes.

### Security related

No changes.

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
* __Cache__: `delete_all` in the File driver now properly recurses all folders.
* __Controller__: Now has a `response_status` property to set the HTTP status for automatically created responses.
* __Controller_Rest__: Fixed using a controller method to determine the authentication status.
* __Controller_Rest__: Fixed warning when the format passed in the URL is not a valid format.
* __Crypt__: Now uses the file permissions defined in the file.php configuration file when generating the crypt configuration file.
* __Format__: "to" methods now deal with a passed null value correctly.
* __Html__: Now enforces HTML5 by default.
* __Input__: New `headers` method allows you to fetch HTTP headers.
* __Input__: New `allow_x_headers` configuration key controls if using X-headers are acceptable.
* __Inflector__: Method `friendly_title()` now correctly deals with apostrophes by replacing them with a separator.
* __Request_Curl__: Added support for the 'HEAD' method to the cURL driver.
* __Response__: New `redirect_back()` method to redirect back to the previous page in your application.
* __Session__: Now supports passing the session id as a string in get/post variables.
* __Session__: Now supports passing the session id in the "Session-Id" HTTP header.
* __Session__: Now allows you to disable creating a session cookie if you want to pass it manually.
* __Session_Redis__ : Fixed recovering from expired sessions when using the Redis driver.
* __Theme__: Now allows you to store module theme views inside the module folder.
* __Theme__: New `partial_count` and `has_partials` methods.
* __Upload__: Implemented missing save() argument behavior, for backward compatibility.
* __Viewmodel__: New `get_view()` method returns the associated View object.

### Packages

* __Auth__: Now includes secure "remember_me" functionality.
* __Auth__: Fixed typo in the Simpleauth migation file, causing a missing 'group' column
* __Auth__: Ormauth's `create_user()` method now supports updating profile fields (which are mapped to EAV attributes) for compatibility with Simpleauth.
* __Auth__: Now includes an [OpAuth](http://opauth.org/) interface to integrate OAuth authentication with Simpleauth or Ormauth.
* __Auth__: When running migrations for Ormauth, groups and roles created now mimic the functionality of Simpleauth.
* __Email__: Support added for pipelining, sending multiple emails out over a single connection. Currently only supported by the SMTP driver.
* __Oil__: Command processor updated to work from Windows' powershell.
* __Oil__: The `refine()` method of the Command processor now accepts arguments so you can call it from code with the same arguments as from the commandline.
* __Oil__: New "--csrf" switch adds the CSRF token to generated forms.
* __Oil__: CSS in generated forms has been updated to the new Bootstrap version.
* __Oil__: Generated Admin code now has support for Ormauth.
* __Orm__: You can now create new EAV attributes by simply assigning a value to a new property (note: this disables Custom data for models with EAV support!).
* __Orm__: You can now use `unset()` to delete an EAV attribute.
* __Orm__: Several bugfixes in Model_Soft and Model_Temporal.
* __Orm__: New "Nestedset" Model to work with nested sets (hierarchical structures).
* __Orm__: No longer signals an insert failure if you don't use auto-increment PK's.
* __Orm__: Observer_Slug now works correctly with Model_Temporal.
* __Orm__: Added `count()`, `min()` and `max()` support to Model_Soft and Model_Temporal.
* __Orm__: Complex `find_this_and_that_or_other()` calls now work correctly. 
* __Parser__: You can now call `Markdown::parse()` from within a Twig template.
* __Parser__: You can now call `Session::get_flash()` and `Session::set_flash()` from within a Twig template.