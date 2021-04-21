Literary provides a `patch` function which can monkey-patch existing classes with new methods, which is useful to break up a large class into annotate-able sections, e.g.

> Here is a class. It has a `do_that()` method, and a `do_the_other_thing()` method!
> ```python
> class SomeClass:
>     def do_this(self):
>         pass
>
>     def do_that(self):
>         pass
>
>     def do_the_other_thing(self):
>         pass
> ```

becomes 

> Here is a class:
> ```python
> class SomeClass:
>     def do_this(self):
>         pass
> ```
>
> It has a `do_that()` method
> ```python
> @patch(SomeClass)
> def do_that(self):
>     pass
> ```
>
> and a `do_the_other_thing()` method!
> ```python
> @patch(SomeClass)
> def do_the_other_thing(self):
>     pass
> ```

At build-time (and import time), these patch decorators disappear (through AST rewriting), and there is no import to `literary`; `literary` is a *build-time only dependency*.