This keeps track of important changes to the 1.x branch. Important changes that need extra attention when releasing v1.5. Besides these changes there were lots of bug fixes and core and speed improvements.

When you decide to upgrade to a new version, pay attention to the changes documented in this changelog, and the upgrade procedures [documented](http://docs.fuelphp.com/installation/upgrade.html).

### Important fixes or changes

* tbd

### Backward compability notes

* __Uri::to_assoc()__ no longer throws an exception with uneven segments, but returns ``null`` as value of the last segment

### Removed code (because it was deprecated in v1.4 or earlier)

* tbd

### Code deprecated in v1.5 (to be removed in the next release)

* tbd

### Security related

* tbd

### System changes

* tbd

### Specific classes

* __Fieldset__: New ``set_tabular_form()`` method allows creation of one-to-many forms.
* __Fieldset__: New ``get_tabular_form()`` method to check if a fieldset defines a tabular form.
* __Uri__: ``to_assoc()`` now accepts a start parameter allowing you to skip leading segments.

### Packages

* __Orm__: Supports the new tabular form fieldset in it's models.
