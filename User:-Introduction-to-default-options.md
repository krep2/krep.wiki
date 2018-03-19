Run the command with a `help` option (to get the latest options), the output looks like
below, which are effective to all sub-commands:

```bash
$ krep --help
Usage: krep [OPTIONS] subcmd ...

Execute the specified sub-commands, which can be listed with the command
"krep help"

Options:
  --version             show program's version number and exit
  -h, --help            show this help message and exit

  Global file options:
    -w WORKING_DIR, --working-dir=WORKING_DIR
                        Set the working directory, or current directory would
                        be used. default: $PWD
    --relative-dir=RELATIVE_DIR
                        Set the relative directory following working_dir if
                        specified

  Global debugging options:
    -T, --tryrun        try running the command without actual changes to the
                        local repository and the remote server
    -v, --verbose       set repeatedly to output debug info

  Global other options:
    --force             force to execute the operations
    --inject-option=INJECT_OPTION
                        extra options passed to running sub-command with the
                        format group:option[=value]
```

Once sub-comand is invoked with the option `--help`, the output will mix up the global
options and the one provided or enabled by the sub-command.