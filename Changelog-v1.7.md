This keeps track of important changes to the 1.x branch.

When you decide to upgrade to a new version, pay attention to the changes documented in this changelog, and the upgrade procedures [documented](http://docs.fuelphp.com/installation/upgrade.html).

### Important fixes, changes, notes. Read them carefully.

No changes.

### Backward compability notes

tbd

### Removed code (because it was deprecated in v1.6 or earlier)

tbd

### Code deprecated in v1.7 (to be removed in the next release)

tbd

### Security related

There were two security advisories issued for 1.6.1, which also impact all previous versions (see http://fuelphp.com/security-advisories). These issues are addressed in 1.7, it is strongly advised that you upgrade as soon as possible.

### System changes

* Composer now runs an "oil refine install" when you run the installation.
* A web.config file is now included to support rewriting for those using PHP/IIS on Windows.
* Twitter Bootstrap has been upgraded to 3.0. Check for dependencies with your current code if you upgrade, oil will now generates 3.0 compliant view files.
* FuelPHP\Upload has been switched to version 2.0. If you upgrade, don't forget to change your composer.json.
* Exception handling in the index.php now resets the main Request, to avoid subsequent Requests to be seen as HMVC calls.
* index.php now only updates the output with profiling data if the placeholders are present in the output. 

### Specific classes

* __Date__ has a new emulation function for strptime(), for better Windows support.
* __Migrate__ now prints a warning if one or more migration steps were skipped.
* __Mongo_Db__ now uses the MongoClient class, instead of the deprecated Mongo class.
* __Request__ now writes the request type to the log, together with the requested URI.
* __Request__ now checks if all required action arguments are present, and throws HttpNotFoundException if not.
* __Cache_Storage_Memcached__ now creates and reuses a single connection to the Memcached server.
* __Cache_Storage_Redis__ now creates and reuses a single connection to the Redis server.
* __Viewmodel::forge()__ now allows you to pass a custom view name or View object.
* new __Theme::viewmodel()__ method allows you to create theme aware Viewmodel objects.

### Packages

tbd