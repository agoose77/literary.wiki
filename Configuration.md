`literary` provides a command-line interface `literary <COMMAND>` to run the various tools required to build and test a Python package. Although it is a design goal to allow users to make their own choice of package development tools and test frameworks, there are some necessary constraints. `literary` uses the `pyproject.toml` file as a default configuration source of any literary project.

Invoking `literary` commands without any arguments will use the values in in the `tool.literary` section of a `pyproject.toml`.

This does not require developers to build with a `pyproject.toml` tool, only that they have such a file in order to configure literary. Developers that do not wish to create such a file will need to provide defaults to the `literary` subcommands

It is suggested that a `pyproject.toml` file is used for configuration, such as
```toml
[tool.literary]
# relative path to the notebook directory
source-path = "alpaca_classifier"
# relative path to the generated Python package
package-path = "lib/alpaca_classifier"
```