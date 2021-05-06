## Improved Markdown
The [jupyterlab-markup](https://github.com/agoose77/jupyterlab-markup) extension improves upon the existing Markdown rendering in JupyterLab. This gives rich diagrams, footnotes, and other useful features.

## Code Formatting
The [jupyterlab-code_formatter](https://github.com/ryantam626/jupyterlab_code_formatter) extension adds support for code formatting using black and isort.

## JupyterLab Language Server
The [jupyterlab-lsp](https://github.com/krassowski/jupyterlab-lsp) extension adds support for the language-server protocol in JupyterLab, permitting intelligent refactoring.

## Cell Toolbar
Literary is best used with the [JupyterLab cell-toolbar extension](https://pypi.org/project/jlab-enhanced-cell-toolbar/). This can be configured to show the tags used by Literary, e.g.:
```json
{
    "defaultTags": [
        "export",
        "docstring"
    ],
    "helperButtons": [
    ],
    "leftMenu": [
    ],
    "rightMenu": [
    ]
}
```

Here, all non cell-tags features have been disabled in order to minimise the visual footprint of the extension:

![JupyterLab cell toolbar example](https://github.com/agoose77/literary/blob/master/assets/cell-toolbar.png)