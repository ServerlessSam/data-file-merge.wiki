# Prerequisites

* See [installation](https://github.com/ServerlessSam/data-file-merge/wiki/Installation) for detailed instructions on how to set up **dfm**.
* You will also need to set the `DFM_ROOT_PATH` environment variable, otherwise it will default to `/` or `c://` based on your OS.


# As a CLI Tool
Once installed, **dfm** can be run using the following command: `dfm merge <local path to config file>`.

Optionally you can pass parameters into the merge command. Parameters can be used in path substitution logic to control what files are used in the merge. They are passed using the `-p` or `--parameters` flags and the flag's argument being of the form `key1=value1,key2=value2...`.

For example you could also use the following command: `dfm merge -p foo=bar,hello=world /files/dfm-config.json`
# As a Python Package
...