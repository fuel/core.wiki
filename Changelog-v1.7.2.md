This keeps track of important changes to the 1.x branch.

When you decide to upgrade to a new version, pay attention to the changes documented in this changelog, and the upgrade procedures [documented](http://docs.fuelphp.com/installation/upgrade.html).

### Important fixes, changes, notes. Read them carefully.

None.

### Backward compatibility notes

As a result of the security issue mentioned below, the auto-format of the response in the `Request_Curl` class is now disabled by default, as it is possible for a malicious site to construct a response of a specific reponse type that can lead to code execution. This means that if you use `Request_Curl`, you have to either enable this manually in your code (**ONLY** if you absolutely trust the site you connect to!), or add code to validate the response before you process it.

### Removed code (because it was deprecated in v1.7.1 or earlier)

None.

### Security related

There was one security advisory issued for 1.7.1, which also impact all previous versions from 1.1 onwards (see http://fuelphp.com/security-advisories). The issue is mitigated in 1.7.2, it is strongly advised that you upgrade as soon as possible, or alternatively follow the advice in the advisory.

### System changes

None.

### Specific classes

None.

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
* __Oil__: `oil server` now has inline help.
* __Oil__: Authentication in generated Admin controllers has been fixed.
* __Oil__: Added the `--module` argument to add module support to the code generation commands.
* __Oil__: Scaffolding templates are updated for Boostrap 3.
* __Oil__: `oil test` now supports the PHPunit argument `--testsuite`.
* __Oil__: `oil generate model` now can generate ORM temporal or nestedset models.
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
