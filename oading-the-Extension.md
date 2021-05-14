Literary is really two separate responsibilities:
1. A customisable backend to convert Jupyter Notebooks into Python scripts
1. An import hook to facilitate transparent importing of Notebooks
There are also additional features such as the [patch decorator](Patching-Classes) which provide support for useful workflows.

The import hook installs a special `PathFinder` on `sys.path_hooks` that knows how to load Jupyter Notebooks as Python modules. 

To install these features, the `literary.notebook` IPython extension needs to be loaded with `%load_ext literary.notebook`. This should be performed in a non-exported cell.