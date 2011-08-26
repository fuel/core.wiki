**Targeted version:** 1.1   
**Core dev responsible:** Jelmer

While going through the Lang class to see if I could add support for working with multiple languages I discovered on a few problems/weird things:

* [We allow multiple languages to be set](https://github.com/fuel/core/blob/1.1%2Fdevelop/classes/lang.php#L36), I understand a fallback language (maybe even multiple fallbacks) but this just seems very messy to have more than 1 as the default.
* Language class supports groups and deep groups for getting, [but not for setting](https://github.com/fuel/core/blob/1.1%2Fdevelop/classes/lang.php#L96)

## Proposals

* No longer allow multiple *default* languages, allow 1 default (isn't documented anywhere that this is supported, in fact suggested almost everywhere that this is singular not plural)
* Make the fallback configurable (in `app/config/config.php`) and set by a `_init()` method
* Support the `.` notation for deeper groups in `Lang::set()`
* Allow loading of multiple languages by setting the language during loading

## References

* This relates to issue [#416](https://github.com/fuel/core/issues/416)
* Commit: [348d6e76abaf39b1e50d](https://github.com/fuel/core/commit/348d6e76abaf39b1e50d5535ff20b2eae9fd469e) (lang param for `Lang::load()` and init method for fallback)
* Commit: [49d0bbbbb750e4f8431b](https://github.com/fuel/core/commit/49d0bbbbb750e4f8431b564be9cc943a50ae4af8) (`Arr::get()` and `Arr::set()`)
* Commit: [e462e4f902e662d2b7f1](https://github.com/fuel/core/commit/e462e4f902e662d2b7f148149ac8d2ded87691ab) (depricated `Lang::line()` in favor of `Lang::get()`)