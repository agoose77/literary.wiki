To install the runtime features, there are two options:
* `literary.notebook`
* `literary.module`

There are two main use cases for using the Literary IPython extension — development of a literate package, and importing of a literate package. When developing a package, the current working directory does not need to be on the module search path and the current package is given by `__package__`. Meanwhile, outside of a package, the reverse is true: `__package__` is not defined, and `sys.path` includes the current directory.

## Modules
The IPython extension needs to be loaded with 
```ipython
%load_ext literary.module
```
This should be performed in a non-exported cell. Upon loading the extension, the following things take place:

* A special `PathFinder` entry is added (well, replaced) on `sys.path_hooks` that knows how to load Jupyter Notebooks as Python modules. 
* The `__package__` global variable is defined such that relative imports can be performed.
* The current working directory is removed from `sys.path`.
* A [`patch` decorator](Patching-Classes) is defined that provides runtime monkeypatching and build-time clean AST generation.

## Standalone Notebooks
```ipython
%load_ext literary.notebook
```
This should be performed in a non-exported cell. Upon loading the extension, the following things take place:

* A special `PathFinder` entry is added (well, replaced) on `sys.path_hooks` that knows how to load Jupyter Notebooks as Python modules. 
* A [`patch` decorator](Patching-Classes) is defined that provides runtime monkey-patching and build-time clean AST generation.