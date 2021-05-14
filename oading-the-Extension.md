Literary is really two separate responsibilities:
1. A customisable backend to convert Jupyter Notebooks into Python scripts
1. An IPython extension to improve runtime support for working with Jupyter Notebooks

To install these features, the `literary.notebook` IPython extension needs to be loaded with `%load_ext literary.notebook`. This should be performed in a non-exported cell. Upon loading the extension, the following things take place:

* A special `PathFinder` entry is added (well, replaced) on `sys.path_hooks` that knows how to load Jupyter Notebooks as Python modules. 
* The `__package__` global variable is defined such that relative imports can be performed.
* A [`patch` decorator](Patching-Classes) is defined that provides runtime monkeypatching and build-time clean AST generation.