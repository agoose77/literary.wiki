Literary exposes two mutually exclusive extensions that can support building Python packages or bare literate notebooks.

## For bare notebooks
Literary provides tools like the `patch` decorator to improve the narrative flow of a notebook module. In order to make these features known to the user namespace, an IPython extension is provided:

```ipython
%load_ext literary.notebook
```

This should be performed in a non-exported cell. Upon loading the extension, the following things take place:

* A [`patch` decorator](Patching-Classes) is defined that provides runtime monkeypatching and build-time clean AST generation.

## For notebooks forming packages
When developing a package, it is useful to be able to perform relative imports with `from . import foo`, which is provided by the `__package__` module-scoped variable. In order to expose the package structure understood by literary to the user namespace (in addition to the literary utilities like `patch`), a second IPython extension is provided:

```ipython
%load_ext literary.module
```

This should be performed in a non-exported cell. Upon loading the extension, the following things take place:

* The `__package__` global variable is defined such that relative imports can be performed.
* The current working directory is removed from `sys.path` (unless a non-package).
* A [`patch` decorator](Patching-Classes) is defined that provides runtime monkeypatching and build-time clean AST generation, as above.