A `literary` notebook is just a Jupyter (python) notebook. The `literary` package itself is only required to assemble a collection of notebooks into an importable pure-Python package, and to maintain that abstraction whilst working with notebooks themselves.

## Tags
Notebook cells are either excluded or ignored during module generation (and imports) according to the tags of each cell:
* Cells with a `export` tag are included in the generated module.
* Cells with a `docstring` tag are added to the top of the generated module as a docstring

## Importing notebooks
To faciliate (relative) importing of notebooks, literary provides an import hook. This is made available automatically when running the following magic:
```ipython
%run -m literary.notebook
```
This cell should *not* be exported, as it only implements the features that allow Jupyter notebooks to behave as modules.

This magic executes the `literary.notebook.__main__` module, and imports the symbols available there, which includes a `patch` decorator (see the [patch decorator](#patch-decorator) section).

## Patch Decorator

`literary` provides a `patch` function which can monkey-patch existing classes with new methods, which is useful to break up a large class into annotate-able sections, e.g.

```python
class SomeClass:
    def do_this(self):
        pass

    def do_that(self):
        pass

    def do_the_other_thing(self):
        pass
```
becomes 
```python
class SomeClass:
    def do_this(self):
        pass
```
```python
@patch(SomeClass)
def do_that(self):
    pass
```
```python
@patch(SomeClass)
def do_the_other_thing(self):
    pass
```

At build-time (and import time), these patch decorators disappear (through AST rewriting), and there is no import to `literary`; `literary` is a *build-time only dependency*.