## Automatic Build
The [`literary-build-hatch`](https://github.com/agoose77/literary-build-hatch) package provides a Hatch plugin for building literary projects before a `bdist_wheel` build. This backend also supports editable installs.

## Manual Build
To prevent the end user from needing `literary`, a manual `literary build` step can be performed. This will use the [configuration file](https://github.com/agoose77/literary/wiki/Configuration) to determine where to place the generated Python module. It is recommended that this be `lib/<PACKAGE_NAME>` in the root of the project.

Then, conventional packaging tools can be used, e.g.

### Poetry
Example `pyproject.toml`:
```toml
[tool.poetry]
# ...
packages = [
  { include = "<PACKAGE_NAME>", from = "lib" },
]
```

### Setuptools
Example `setup.cfg`:
```ini
[options]
packages = find:
package_dir =
    =lib

[options.packages.find]
where = lib
```