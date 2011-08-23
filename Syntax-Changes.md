**Targeted version:** 1.1  
**Core dev responsible:** Dan Horrigan

## Proposal

I propose that we make the syntax a lot nicer.  Not by adding magic, but by simply making the way we name things a little different, and modifying how we call things a bit.  Here are a few proposed ideas...add to them as you wish.

* Replace `factory()` with `forge()`.  It has a nicer look and feel to it, and says what the method actually does a bit better.  For backwards compatibility we can simply make `factory()` call `forge()` and deprecate `factory()`.  Example code: `View::forge('welcome/index');`.  Doesn't that just look nicer too?
* Change `execute()` to `go()` in the Request class.  Example code: `Request::forge('contact/form')->go();`.  So pretty.
* Get rid of `Input::post()`, `Input::put()`, `Input::delete()` and `Input::get_post()` and just have `Input::var()`.  This method will use the request method to determine which to return, and will fall back to $_GET (if it exists).  1 function to rule them all.
* The old execute()/factory()/Input methods will be depricated and remain available till the next version.

Those are just a few, but basically, make the all the syntax simpler and easier to use.  Look at [Laravel](http://laravel.com/) for inspiration.  It is as beautiful as I have seen PHP in a long while.

## Features agreed upon

* (at least 3 core devs agree)

## Decided against

* (at least 3 core devs against)