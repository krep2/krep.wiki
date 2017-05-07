Run the command with a `help` option (to get the latest options), the output looks like
below, which are effective to all sub-commands:

```bash
$ krep --help
Usage: krep [OPTIONS] subcmd ...

Execute the specified sub-commands, which can be listed with the command
"krep help"

Options:
  -h, --help            show this help message and exit

  Global file options:
    -w WORKING_DIR, --working-dir=WORKING_DIR
                        Set the working directory, or current directory would
                        be used. default: CURRENT DIRECTORY

  Global debugging options:
    -T, --tryrun        try running the command without actual changes to the
                        local repository and the remote server
    -v, --verbose       set repeatedly to output debug info

  Global other options:
    --force             force to execute the operations
    --inject-option=INJECT_OPTION
                        inject implicit sub-command options
```

Three global options are now integrated for general debugging and running purposes,
which need the newly implemented sub-command to handle.