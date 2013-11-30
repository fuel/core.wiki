This keeps track of important changes to the 1.x branch.

When you decide to upgrade to a new version, pay attention to the changes documented in this changelog, and the upgrade procedures [documented](http://docs.fuelphp.com/installation/upgrade.html).

### Important fixes, changes, notes. Read them carefully.

* The index.php has been updated to make sure the Response body is rendered, and rendered only once. When upgrading to 1.7.1, **don't forget** to apply these changes!
* When using the REST controller and returning an array as a response, the controller now checks if the response format is compatible. If not, it will return an error messsage and set a 406 HTTP status when in production mode. In other modes, it will return a warning and a JSON encoded dump of the array.

### Backward compatibility notes

None.

### Removed code (because it was deprecated in v1.7 or earlier)

None.

### Security related

There were one security advisory issued for 1.7, which also impact all previous versions (see http://fuelphp.com/security-advisories). These issues are addressed in 1.7.1, it is strongly advised that you upgrade as soon as possible.

### System changes

A new **Sanitization** interface has been introduced to the core. Objects can implement this interface, and when you pass such an object to a View, the object will not be cleaned, but the individual properties will be cleaned by the object itself when the properties are requested by the view. 

ORM and Model_Crud models now implement the sanitization interface by default, and when enabled, they will return a cleaned copy of the property, instead of the property itself. This means you can now pass ORM model objects to Views, without the ORM object being destroyed.

### Specific classes

* __Cache_Storage_Redis__: Support for non-default Redis DB configs has been fixed.
* __Arr__: `get()` now allows you to get array values using a key that contains a dot.
* __Arr__: `search()` now has a new parameter to enforce a strict search.
* __Asset__: `css()` now accepts the 'type' attribute.
* __DB__: Now allows a DB connection to be set, to make sure SQL is compiled using the correct driver.
* __DB__: You can now `disconnect()` and `connect()`, allowing you to reconnect when the connection has dropped.
* __DBUtil__: `set_connection()` now accepts `null` to reset the connection instance set previously.
* __DBUtil__: `add_foreign_key()` now has support for custom DB connections.
* __DBUtil__: `create_index` now allows you to create a PRIMARY KEY index.
* __DBUtil__: `drop_index` now allows you to drop a PRIMARY KEY index.
* __File__: `download()` will now be executed after cookies have been written.
* __Form__: `select()` now accepts zero or null as selected value.
* __Format__: `from_xml()` now has support for XML namespaces.
* __Format__: `to_json()` now accepts JSON encoding options, with configured default options.
* __Fuel__: Make sure the locale is set before processing 'always_load'.
* __Image__: `create_hex_color()` now correctly processes the alpha value.
* __Image__: `convert_number()` can now deal properly with numbers using a decimal comma.
* __Image__: Imagemagick driver now correctly stores the image size in its cache.
* __Input__: `uri()` now always returns the URI with a leading slash.
* __Input__: You can now control double decoding of urlencoded forms.
* __Lang__: No longer uses a fixed path delimiter, causing issues on Windows.
* __Lang__: When multiple languages are defined, the files are now loaded in the correct order.
* __Migrate__: Now displays the correct migration version when migrating down.
* __Migrate__: Now checks for existence of packages and modules before attempting to migrate them.
* __Model_Crud__: Now implements lazy sanitation when an object is passed to a View.
* __Theme__: You can now call `render()` more than once.
* __Uri__: When $_GET is reassembled, it will now be security cleaned.

### Packages

* __Auth__: Problems with direct updates of permission join tables (PK=FK) have been fixed.
* __Auth__: The `multiple-logins` config setting is now ignored unless there actually are multiple login drivers.
* __Email__: A background color (#aabbcc) in an img tag is no longer seen as an attachment.
* __Parser__: `auth_has_access` has been added as a Twig function.
* __Oil__: Improved error reporting when it is unable to parse the given field definition.
* __Oil__: When running a module task, the module path is now added at the front of the finder path list.
* __Oil__: Duplicate migration filename detection has been fixed.
* __Oil__: Refine will no longer dump the callstack when an exception occurs in production mode.
* __Oil__: Generating a drop table migration has been fixed.
* __Orm__: Models now implement lazy sanitation when an object is passed to a View.
* __Orm__: Missing config for Temporal models has been fixed.
* __Orm__: Model_Temporal `find_revision()` no longer throws an exception when no revision could be found.
* __Orm__: The `UpdatedAt` observer now has the option to mark the object as updated if a related object was changed.
* __Orm__: The `Slug` observer now has the option to define a custom separator.