There are two main use cases for using the Literary IPython extension — development of a literate package, and importing of a literate package. When developing a package, the current working directory does not need to be on the module search path and the current package is given by `__package__`. Meanwhile, outside of a package, the reverse is true: `__package__` is not defined, and `sys.path` includes the current directory.

Under IPython, an extension can be loaded to provide these features:
```ipython
%load_ext literary.module
```

This should be performed in a non-exported cell. Upon loading the extension, the following things take place:

* The `__package__` global variable is defined such that relative imports can be performed.
* The current working directory is removed from `sys.path` (unless a non-package)
* A [`patch` decorator](Patching-Classes) is defined that provides runtime monkeypatching and build-time clean AST generation.