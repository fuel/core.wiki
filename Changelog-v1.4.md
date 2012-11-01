This keeps track of important changes to the 1.x branch. Important changes that need extra attention when releasing v1.4. Besides these changes there were lots of bug fixes and core and speed improvements.

### Removed code (because it was deprecated in v1.3)

* tbd

### Code deprecated in v1.4 (to be removed in the next release)

* tbd

### Backward compability

This release features a new Pagination class that isn't completely backward compatible with the API from previous versions. We have put a lot of effort in emulating the old behaviour of the class, but as PHP doesn't support magic getters/setters for static properties, you'll have to replace those in your code manually when you upgrade to v1.4. The required changes can be found in the [documentation](http://docs.fuelphp.com/classes/pagination.html).

### Security related

* tbd

### System changes

* __Pagination__: Class completely rewritten, now with instance and template support.

### Specific classes

* tbd

### Packages

* __Auth__: tbd
* __Email__: tbd
* __Oil__: tbd
* __Oil__: tbd
* __Orm__: tbd
* __Parse__: tbd