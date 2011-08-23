Important changes that need extra attention when releasing:

* New `handle()` method for uncaught exceptions
* Deprication of `Request::show_404()`, replaced with `throw new Request404Exception` that has a handle method to show the 404
* Support for special `_404_` route now in `public/index.php` thus no longer part of the core but still supported as a 'official default'
* `Input::post(null)` doesn't work to get full post array anymore, just `Input::post()` without params - same for all other Input methods
* `Validation::errors()` is depricated and replaced by singular form `Validation::error()` to be more in line with other class methods
* `File::read_dir()` (and related methods on Area and Directory handler) now return dirnames with directory separator suffix
* `Uri::detect()` moved to `Input::uri()` as it is part of the input and thus should be part of the input class
* Moved the Environment setting from the `app/config/config.php` file to the `app/bootstrap.php` file.
* Error reporting in `public/index.php` now defaults to `-1` instead of just `E_ALL`, this is more future proof to report all errors and will now make `E_STRICT` errors show that previously only appeared in logs
* All `factory()` methods have been renamed to `forge()`.  This name better states the method's function.  The `factory()` methods are still there for backwards compatibility, but are deprecated and will log warning messages when used.
* The `$this->response` Response object is now deprecated.  Your action methods should return either a string, View object, ViewModel object or a Response object.