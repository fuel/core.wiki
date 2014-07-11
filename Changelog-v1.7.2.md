This keeps track of important changes to the 1.x branch.

When you decide to upgrade to a new version, pay attention to the changes documented in this changelog, and the upgrade procedures [documented](http://docs.fuelphp.com/installation/upgrade.html).

### Important fixes, changes, notes. Read them carefully.

##### Viewmodel

As of 1.7.2, the Viewmodel class is deprecated, and replaced by the Presenter class. Functionality has remained largely the same, and a Viewmodel alias is present to maintain backward compatibility.

It has proven difficult to explain what a Viewmodel is and does, and why you should use it. Also having a classes/view and a views folder was very confusing for a lot of people. It is also a step closer to Fuel v2, there this class is also called Presenter.

### Backward compatibility notes

##### Request_Curl

As a result of the security issue mentioned below, the auto-format of the response in the `Request_Curl` class is now disabled by default, as it is possible for a malicious site to construct a response of a specific reponse type that can lead to code execution. This means that if you use `Request_Curl`, you have to either enable this manually in your code (**ONLY** if you absolutely trust the site you connect to!), or add code to validate the response before you process it.

##### Validation

The validation rule `required` rule no longer treats an input value `false` as a value, so passing this value will now trigger a validation error.

##### Database

The PDO driver now returns the error code of the underlying database driver back as the error code in the `Database_Exception`, instead of the PDO error code. This allows you to act on specific platform errors.

It also means you loose access to the original generic PDO error code, which you can work around by retrieving the current PDO database connection (through the `connection()` method on the database object) and call PDO's `errorCode()` method to retrieve the original generic PDO error code.

### Removed code (because it was deprecated in v1.7.1 or earlier)

None.

### Security related

##### Request_Curl

There was one security advisory issued for 1.7.1, which also impact all previous versions from 1.1 onwards (see http://fuelphp.com/security-advisories). The issue is mitigated in 1.7.2, it is strongly advised that you upgrade as soon as possible, or alternatively follow the advice in the advisory.

##### Database

A potentional vulnerability was discovered in the way column name quoting was done. This has been fixed. This means that coding SQL functions manually was something you could get away with earlier now require you to use DB::expr() to encapsulate the function.
````php
// old code, no longer works
$result = DB::select("LOWER \"field\")")->from($table)->execute();

// has to be replaced by
$result = DB::select(DB::Expr("LOWER \"field\")"))->from($table)->execute();
````

##### Errors

Error messages are now escaped, to prevent a possible XSS through the generated error. Note that it is best practice not to display error messages in a production environment, so the possible risk for XSS is deemed to be very low.

### System changes

* A possible XSS vulnerabity in the Profiler output has been fixed.
* The `import()` function can now also import third-party classes in APPPATH/vendor.
* When using multiple DB connections, the profiler now shows the connection used for the query.
* The Profiler now html encodes the output to avoid incorrect handling of the ampersand.
* The internal Markdown class has been removed, and replaced by the Composer library.
* Some methods were still defined as `private`. This has been changed to `protected` to allow extension.
* Fully namespaced controllers are now supported. Now you can use class names like Controller\Foo\Bar, Controller_Foo_Bar, or Controller\Foo_Bar.
* The Database layer now has support for nested transactions, either through native SQL support, or via SAVEPOINTS.
* The __Agent__ class has been switched back to the original browscap.org URL's.
* Saving a __Lang__ or __Config__ file will now flush the APC and/or Opcode cache.
* Double quotes inside an HTML tag attribute value are now escaped.
* Debug logging has been added to the Session classes to aid in debugging session loss.
* GZIP compression is now automatically disabled if the client indicates it doesn't support it.
* Unit tests have been adapted where needed to support PHPUnit 4.
* The `html_tag` helper function now generates compliant HTML.
* Several pieces of file handling code has been modified to handle Windows file paths better.
* The Autoloader now thows an exception if the class file can be found, but it doesn't contain the class expected.
* The Autoloader now supports loading Traits.
* The shutdown handler now logs any error if it fails to shutdown properly.
* The included PHPSecLib version has been upgraded to the July 1st version of the php5 branch.
* Unit testing now has support for AspectMock.
* An entry to the phpunit xml has been added to run tests in modules.

### Specific classes

* __Agent__: Now correctly uses the defined browser agent instead of the system one.
* __Arr__: New `keyval_to_assoc()` method converts key-value pairs into an associative array.
* __Arr__: When passing an object as key to `get()`, it is now cast to string.
* __Asset__: Has a new config option "always_resolve", which will do local asset resolving even for absolute URL's.
* __Cache__: A check is added to avoid possible deadlocks with using files for caching.
* __Cache__: Now has a driver for Xcache (http://xcache.lighttpd.net).
* __Cli__: Backtrace output has been rewritten to make it more readable on the commandline. 
* __Cli__: Now has the option to disable output colouring.
* __Cli__: New methods `stdout` and `stderr` allow you to redirect them to file.
* __Config__: When saving a config file, the configured permission mask is now applied.
* __Controller_Hybrid__: Now correctly handles returned array responses.
* __Controller_Rest__: When no data is returned, "204 NO CONTENT" status is set.
* __Controller_Rest__: Better support for Digest authentication.
* __Controller_Rest__: The option to specify the return format in the URL now actually works.
* __Database__: The PDO driver will now add the `charset` to the DSN if not specified.
* __Database__: The MySQL drivers no longer use the "AUTOCOMMIT" value, which interferes with table locking.
* __Database__: `Insert` now has the options to define multiple value sets, to insert multiple rows at once.
* __Database__: Quoted strings can now passed to methods without requiring `DB::expr()`.
* __DBUtil__: Default values are now correctly quoted, instead of escaped.
* __DBUtil__: Make sure the `COMMENT` keyword appears before `AFTER` and `BEFORE`.
* __DBUtil__: Now allows you to set a specific DB connection to operate on.
* __Fieldset__: `field()` without parameter will now correctly return all defined fieldset fields.
* __Fieldset__: Now has a `delete()` method to remove an existing field from the fieldset.
* __Fieldset_Field__: `set_fieldset()` now allows you to move a Field to a different fieldset.
* __File__: `download()` now has the option to delete the file after download is completed.
* __File__: New `file_exists()` method that will honour the defined Area.
* __File__: Fixed possible infinite recursion in `delete_dir()`.
* __File__: `Download` now supports the option to select "inline" or "attachment" disposition.
* __Form__: If no action is specified to `open()`, the current URI will be used.
* __Format__: CSV conversion methods now have separate config for import and export of CSV data.
* __Format__: Improved CSV parsing, to support non-standards formats created by Microsoft applications.
* __Format__: CSV files without headers can now be imported.
* __Format__: `to_csv()` now allows you to define custom headers.
* __Format__: Incorrect handling of empty XML tags has been fixed.
* __FTP__: Fixed directory recursion in `delete_dir()`.
* __Inflector__: The separator of `friendly_title()` is now configurable.
* __Input__: Added better support for NGINX.
* __Lang__: If multiple languages are defined, the lang files are now loaded in the correct order.
* __Log__: New `log_filename` config key allows you to override the generated log file name.
* __Model_Crud__: Can now correctly handle properties with a `null` value.
* __Mongo_Db__: `like()` method now correctly uses it's wildcard parameters.
* __Mongo_Db__: New method `list_collections()`.
* __Pagination__: Logic has been completely rewritten to fix all bugs.
* __Pagination__: You can now define an offset to shift the active page in the navigation block left or right.
* __Session__: `set_flash()` now correctly resets the state when setting an existing expired flash value.
* __Session__: Deleting a session cookie now takes the configured path and domain into account.
* __Session__: Now has emulation of $_SESSION, to support external code using this to access session data.
* __Str__: The `truncate` method now correctly handles multibyte strings.
* __Uri__: An empty URI string is valid input for `Uri::create()`.
* __Uri__: Uri suffixing has been rewritten to accept new long TLD names.
* __Validation__: `valid_string` now allows you to test for "slash" and "backslash".
* __Validation__: New `valid_collection` rule allows you to check against a predefined list of values.
* __Validation__: The `required` rule no longer treats `false` as a value.
* __Viewmodel__: Now has the option to unset a variable set on it.

### Packages

* __Auth__: The included ORM User model now supports both Ormauth and Simpleauth.
* __Auth__: Ormgroup's member() method now correctly checks for group membership.
* __Auth__: Calculating effective user permissions in Ormauth has been fixed.
* __Auth__: `Opauth`: if no nickname is returned by the provider, try to find a match on email address.
* __Auth__: Ormauth now supports database selection and DB's replication features.
* __Email__: Recepient names are now quoted to support comma's in the name.
* __Email__: New `Mailgun` driver to support sending email through Mailgun's email service.
* __Email__: SMTP driver now only authenicates ones per connection, to facilitate bulk email.
* __Email__: Added the option to strip or leave HTML comments in the HTML message body.
* __Email__: New `Mandrill` driver to support sending email through Mandrill's email service.
* __Email__: SMTP driver now supports STARTTLS for secure email. Used for example by Google mail.
* __Email__: Now has a config option to automatically correct relative protocol URI's in HTML bodies.
* __Oil__: `oil server` now has inline help.
* __Oil__: Authentication in generated Admin controllers has been fixed.
* __Oil__: Added the `--module` argument to add module support to the code generation commands.
* __Oil__: Scaffolding templates are updated for Boostrap 3.
* __Oil__: `oil test` now supports the PHPunit argument `--testsuite`.
* __Oil__: `oil test` now supports the PHPunit argument `--debug`.
* __Oil__: `oil generate model` now can generate ORM temporal or nestedset models.
* __Oil__: the `--with-viewmodel` switch has been renamed to `--with-presenter`.
* __Oil__: when `refine` calls an unknown command, it now lists the ones defined in the Task.
* __Oil__: Generated view code now works properly cross platform and cross OS.
* __Orm__: `to_array` now also also exports EAV value pairs.
* __Orm__: The `before_save` observer is now called before the object is checked for changes.
* __Orm__: New `enable_event` and `disable_event` methods for enabling/disabling observer events.
* __Orm__: Fixed `Soft_Delete::purge`, now it actually deletes the purged records.
* __Orm__: You can now pass custom data when forging an ORM object.
* __Orm__: Observer_Slug now has a configurable separator.
* __Orm__: Observer_Slug now allows you to generate duplicate slugs, or to assign slugs manually.
* __Orm__: Fixed validation of new objects, now all fields are correctly validated.
* __Orm__: There is now support for `DB::expr()` in ORM `select()`.
* __Orm__: There is now support for `select('*')`.
* __Orm__: You can now add custom sanitation code to a model (used when a model object is passed to a View).
* __Parser__: Twig driver now support `Input::post`, `Session::get` and `Auth::check`.
* __Parser__: Smarty driver how has the same Fuel interface plugins as Twig.
* __Parser__: Now supports the "Lex" parser (http://github.com/pyrocms/lex).
