This is not to say there'll necessarily be a 1.2 but this keeps track of important changes to the 1.x branch. Important changes that need extra attention when releasing v1.2.

### System changes

* __Controller_Template__: the $auto_render setting has been removed, to prevent rendering return whatever you want to use instead.

### Security related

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
* __Controller_Hybrid__: combine __Controller_Template__ and __Controller_Rest__ in a single base controller.
* __Controller_Rest__: added a fallback to `"action_"` when no HTTP method action is found.

### Packages

(empty)