# Cell Exports
Notebook cells are either excluded or ignored during module generation (and therefore imports) according to the tags of each cell:
* Cells with a `export` tag are included in the generated module.
* Cells with a `docstring` tag are added to the top of the generated module as a docstring

This behaviour can be disabled by setting the `enabled` trait of `LiteraryTagAllowListPreprocessor` to `False`. This can be done on the command-line (e.g. when running `literary build --LiteraryTagAllowListPreprocessor.enabled=False`), or in a [configuration file](Configuration), e.g.
```json
{
    "LiteraryTagAllowListPreprocessor": {
        "enabled": false
    }
}
```