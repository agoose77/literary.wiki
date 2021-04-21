`literary` provides a command-line interface `literary <COMMAND>` to run the various tools required to build and test a Python package. Although it is a design goal to allow users to make their own choice of package development tools and test frameworks, there are some necessary constraints. `literary` uses the traitlets configuration system as a default configuration source of any literary project.

Invoking `literary` commands without any arguments will use defaults given by traitlets. These can be overridden in a custom `literary_config.[py,json]` file, e.g.
```json
{
    "LiteraryBuildApp": {
        "source": "alpaca_classifier",
        "package": "lib/alpaca_classifier"
    },
    "LiteraryTestApp": {
        "source": ["alpaca_classifier"]
    }
}
```
This file must be placed in the Jupyter search path, or the project root directory. Any other traitlets configuration can be set in this file; it is sourced whenever a command-line program or the import hook is run.