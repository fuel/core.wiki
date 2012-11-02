This keeps track of important changes to the 1.x branch. Important changes that need extra attention when releasing v1.4. Besides these changes there were lots of bug fixes and core and speed improvements.

### Important fixes or changes

* fixed DB class error about missing __PDO::MYSQL_ATTR_COMPRESS__ constant
* you are now __REQUIRED__ to set a correct php timezone. The FuelPHP default value of 'UTC' has been removed, as it would cause date conversion errors that are difficult to find. Most notable, you will have issues with session and cookie expiration.

### Backward compability notes

This release features a new Pagination class that isn't completely backward compatible with the API from previous versions. We have put a lot of effort in emulating the old behaviour of the class, but as PHP doesn't support magic getters/setters for static properties, you'll have to replace those in your code manually when you upgrade to v1.4. The required changes can be found in the [documentation](http://docs.fuelphp.com/classes/pagination.html).

### Removed code (because it was deprecated in v1.3)

* Removed "auto_encode_view_data" config key, deprecated in v1.2

### Code deprecated in v1.4 (to be removed in the next release)

* __Orm\Model__: Using the find() method without parameters is deprecated. Use query() instead.

### Security related

* tbd

### System changes

* __Config__ and __Lang__ loading with forced reload now bypasses the file cache and always reload.
* __Controller_Hybrid__: Is now fully hybrid, with support for get/post methods, and no longer restricted to ajax calls when returning json.
* __Fieldset__, __Form__ and __Validation__ now have full support for input tags using array notation.
* __Input__ and __Route__ now support a new configuration key 'routing.strip_extension' to control wether or not the extension must be stripped from the URI.
* __Lang__: fixed double loading of language files when the active and fallback language are the same.
* __Pagination__: Class completely rewritten, now with instance and template support.
* __Uri__: Has improved extension processing, and now handles dots in URI parameters correctly.
* The active language is now a per-request setting instead of a global setting. Changing it in an HMVC request will no longer affect the language setting of the parent request.

### Specific classes

* __Asset__: DOCROOT can now be specified as the asset root path (by using "").
* __Controller_Rest__: Now allows you to specify a basenode when returning XML.
* __DB__: select() now has an option to reset previous selects.
* __DB__: Added error_info() to return information about the last error that occurred.
* __DB__: join() can now be used without conditions for a full join.
* __DB__: group_by() now supports passing an array of columns.
* __Fieldset__: New enable()/disable() methods to control which fields will be build.
* __Fieldset__: New get_name() method allows retrieval of the fieldset object name.
* __Fieldset__: set_config() and get_config() now support dot-notation for accessing config values.
* __Finder__: Fixed PHP notices after removing a finder search path.
* __Format__: Added JSONP support.
* __FTP__: Now supports a timeout on the connect.
* __Image__: Fixed forcing an image extension when using ImageMagick.
* __Input__: Fixed skipping IP validation when reserved_IP ranges were excluded.
* __Lang__: Now supports multiple languages concurrently. Loaded files for a given language code will no longer be overwritten when you switch the active language.
* __Lang__: load() method now also returns the loaded group on subsequent calls.
* __Migrate__: Fixed PHP notice when a non-existent package was specified.
* __Migrate__: An up or down migration can now be rejected by returning ``false``.
* __Migrate__: Added support for processing out-of-sequence migrations.
* __Redis__: Bow has a forge() method to create multiple instances.
* __Redis__: Added support for Redis authentication.
* __Response__: If the body contains an array it will be converted to a string representation before outputting it.
* __Router__: Re-introduced support for routing using URI extensions.
* __Session__: Fixed passing a session cookie via POST to allow access to the session by flash objects.
* __Session__: Added support for dot_notation to get_flash().
* __Str__: Now has an is_xml() method.
* __Theme__: Is now module aware, and can prefix view paths with the current module name.
* __Upload__: process() now throws an exception if $_FILES does not exist (due to missing form enctype)
* __View__: get() now returns all variables set when no variable name is given.
* __Viewmodel__: get() now returns all variables set when no variable name is given.

### Packages

* __Auth__: tbd
* __Email__: tbd
* __Oil__: tbd
* __Oil__: tbd
* __Orm__: tbd
* __Parse__: tbd