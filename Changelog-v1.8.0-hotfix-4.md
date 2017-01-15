#### Security related

### System changes

### Specific classes

### Packages

* `Auth`: [BUG-FIX] Fixed PHP notice error when a user object doesn't have a group attached. 
* `Auth`: [FEATURE] Added group validation to the Auth_User model definition. 
* `Auth`: [BUG-FIX] Fixed not being able to overload "table_columns" in your app's Auth configuration. 

* `Email`: [BUG-FIX] The "return-path" is now correctly set in the SMTP driver.
* `Email`: [BUG-FIX] Make sure the SMTP connection is correctly terminated after errors. 
* `Email`: [BUG-FIX] Added validation for file attachments.
* `Email`: [BUG-FIX] The "QUIT" command response is made optional, some SMTP servers don't respond but disconnect immediately.

* `Oil`: [FEATURE] You can now add a CRLF to console writes to produce multi-line output.
* `Oil`: [BUG-FIX] Fixed dumping objects to the console when they have circular references.

* `Orm`: [FEATURE] Added support for "HAVING" in the ORM query builder.
* `Orm`: [FEATURE] The soft-delete ORM model now has support for "before_purge" and "after_purge" events.
* `Orm`: [BUG-FIX] The restore of soft-deleted singular relations has been fixed.
* `Orm`: [FEATURE] You can now use `DB::expr()` as an `order_by()` clause.
* `Orm`: [BUG-FIX] The `related_class()` now returns the correct information when using short relation notation.
* `Orm`: [BUG-FIX] The `diff()` now uses the same comparison logic for "int" and "bool" as `is_changed()`.
* `Orm`: [FEATURE] New `get_pk_assoc()` method returns an assoc array with the primary keys and their values.

* `Parser`: [FEATURE] Added support for Twig v2.x.
* `Parser`: [BUG FIX] The extension class for Smarty has been added to the default configuration.
* `Parser`: [BUG FIX] You can now overload an already defined extension in your app's parser config file.
* `Parser`: [FEATURE] You can now access the `Security` methods `js_fetch_token` and `js_set_token` from Twig templates.
* `Parser`: [BUG FIX] The default extension for haml files has been changed to '.haml', extensions have to be unique.

