Literary is now *bootstrapped* using a stable release. This means that Literary itself is developed using Literary :exploding_head:. Unfortunately, there is no convenient mechanism for editable installs that retains the bootstrapped Literary installation, so we need to manually set `sys.path` in order to make the notebooks available to the importer.

```shell
export PYTHONPATH="$(realpath ./src):$PYTHONPATH"
```

This is required for the bootstrap-provided literary import hook to work; it tests the notebook's working directory against `sys.path`. We must populate `sys.path` manually, rather than relying on the `pip install -e .` mechanism to provision it for us.