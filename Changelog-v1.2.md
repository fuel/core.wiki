This keeps track of important changes to the 1.x branch. Important changes that need extra attention when releasing v1.2.

### Removed code deprecated in 1.1

* All factory() methods. Are replaced by forge().
* __Controller__::render(). Is no longer used as actions need to return a Response object now.
* __Database_Connection__::transactional(). Was already a NOOP.
* __DB__::transactional(). Called Database_Connection::transactional().
* Fuel_Exception class. Replaced by FuelException.
* __Input__::get_post(). Replaced by Input::param().
* __Lang__::line(). Replaced by Lang::get().
* URI properties $uri and $segments are now protected. Use Uri::get() and Uri::get_segment() / Uri::get_segments().
* Viewmodel property $_template. Is replaced by $_view.
* __Viewmodel__::set_template(). Replaced by Viewmodel::set_view().
* Request404Exception class. Is replaced by HttpNotFoundException.
* __Agent__::is_mobile(). Replaced by Agent::is_mobiledevice().
* __Arr__::element(). Replaced by Arr::get().
* __Arr__::elements(). Replaced by Arr::get().
* __Arr__::replace_keys(). Replaced by Arr::replace_key().
* __Fieldset__::repopulate(). Undocumented parameter was removed, functionality is offered by Fieldset::populate().
* __Fieldset__::errors(). Replaced by Fieldset::error().
* __Validation__::errors(). Replaced by Validation::error().
* __Fuel__::find_file(). Replaced by Finder::search().
* __Fuel__::list_files(). Replaced by Finder::instance()->list_files().
* __Fuel__::add_path(). Was used by find_file(), no longer needed.
* __Fuel__::get_paths(). Was used by find_file(), no longer needed.
* __Fuel__::add_package(). Replaced by Package::load().
* __Fuel__::remove_package(). Replaced by Package::unload().

### Code deprecated, to be removed in 1.3

* __Fuel__::add_module(). Is replaced by Module::load().
* __Fuel__::module_exists(). Is replaced by Module::exists().
* __Theme__::asset(). Replaced by Theme::asset_path().
* __Theme__::info(). Replaced by Theme::get_info().
* __Theme__::all_info(). Replaced by Theme::load_info().
* __Pagination__: Class will be rewritten for the next version.

### System changes

* __Controller_Template__: the $auto_render setting has been removed, to prevent rendering return whatever you want to use instead.
* __Controller__: action methods, or the controllers after() method if present, now must return a Response object.
* __Controller__: before() and after() methods are now optional, as documented.

### Security related

* Security class now requires you to define the `security.output_filter` application config setting. An exception is thrown if it isn't present.
* Security::htmlentities() now defaults to use ENT_QUOTES instead of ENT_COMPAT as flag. This is configurable in the second argument for the method and the default can be overwritten in config as `security.htmlentities_flags`.

### Specific classes

* __Arr__: `Arr::to_assoc()` now throws a BadMethodCallException on bad input, `Arr::assoc_to_keyval()` now requires all parameters and first parameter must be an array or implement `Iterator`, Added `reverse_flatten` method.
* __Asset__: Separated into the static front (`Asset`) and dynamic instance (`Asset_Instance`).
* __Database__: The PDO driver now supports list_columns().
* __Date__: All fuel notices have been replaced by `UnexpectedValueException`s.
* __Date__: On windows an extra fallback has been added for the `create_from_string()` method.
* __Fieldset__: added `add_before()` and `add_after()` methods to insert a new field before/after a specific field.
* __Fieldset_Field__: added `add_description()` method and `{description}` tag to templates.
* __Fieldset_Field__: added `add_error_message()` method to create error message overwrites per field.
* __Form__: Separated into the static front (`Form`) and dynamic instance (`Form_Instance`).
* __Session__: Added session task to create and remove sessions table.
* __Controller_Hybrid__: combine`Controller_Template` and `Controller_Rest` in a single base controller.
* __Controller_Rest__: added a fallback to `"action_"` when no HTTP method action is found.
* __Inflector__: now supports Hungarian accepted characters when converting to ascii.
* __Cli__: now supports ANSICON on Windows for colored commandline output.
* __Profiler__: profiler logging methods are now NO-OP's when the profiler is not loaded.
* __Asset__: now supports multiple instances so you can load assets from different locations.
* __Theme__: now supports multiple instances.
* __Theme__: now supports installation outside the docroot (for views)
* __Theme__: now uses the `Asset` class to load theme assets
* __Input__: `method()` now supports the `X-HTTP-Method-Override` header.
* __Model_Crud__: now supports `created_at` and `updated_at` fields, like `ORM\Model` does.
* __Profiler__: now writes it's output under the page content, instead of using an overlay.

### Packages

* __Auth__: Auth login drivers no have a `validate_user` method to validate a user/password without setting up a logged-in session.
* __Auth__: SimpleAuth `SimpleUserUpdateException`s are now numbered to be able to identify the exact error after catching the exception.
* __Oil__: Use `phpunit.xml` from `APPPATH` if present when running unit tests.
* __Oil__: Reinstated `oil package` command to install packages from git repositories.
* __Oil__: You can define the environment the command has to run in using the `-env` commandline switch.
* __Oil__: Scaffolding now supports both `Model_Crud` and `Orm\Model`.
* __Oil__: Scaffolding now supports adding created-at and updated-at.
* __Oil__: Scaffolding now supports skipping the creation of a migration file using `-no-migration`.
* __Email__: Now handles SMTP timeouts properly.
* __Email__: You can now specify the return address.
* __Orm__: New model method `is_fetched()` checks if relation data is fetched without triggering a new query.
* __Orm__: Validation section of the properties has a new key `skip` to indicate the field should not be validated.




