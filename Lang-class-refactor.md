**Targeted version:** 1.1   
**Core dev responsible:** Jelmer

While going through the Lang class to see if I could add support for working with multiple languages I discovered on a few problems/weird things:

* [We allow multiple languages to be set](https://github.com/fuel/core/blob/1.1%2Fdevelop/classes/lang.php#L36), I understand a fallback language (maybe even multiple fallbacks) but this just seems very messy to have more than 1 as the default.
* Language class supports groups and deep groups for getting, [but not for setting](https://github.com/fuel/core/blob/1.1%2Fdevelop/classes/lang.php#L96)

## Proposals

* No longer allow multiple *default* languages, allow 1 default (isn't documented anywhere that this is supported, in fact suggested almost everywhere that this is singular not plural)
* Make the fallback configurable (in `app/config/config.php`) and set by a `_init()` method
* Support the `.` notation for deeper groups in `Lang::set()`
* Allow loading of multiple languages by setting all values in the lines class to `Lang::$lines[$lang][....]`, where $lang is a param of any method in the class and set to the default language when not given

## Features agreed upon

* (at least 3 core devs agree)

## Decided against

* (at least 3 core devs against)

## References

* This relates to issue #416