To make the design simpler, extra options have been used for `git` sub-commands
to provide more powerful functions with more customization.

Instead to implement an `optparse` option and pass the value to the command, it
will be more simpler to use extra options, which need parse `extra-option` and
get the `Value` instance.

Two `git` sub-commands support extra-options:

#### `git commit`

- `git-commit:date`

  It supports to provide a customized commit date (`--date`) for a commit, which
  will override the existent purpose. For example, without the value,
  sub-command `pki` will detect the modified time as the commit date.

#### `git-push`

- `git-push:no-thin`

  It replaced the option `--no-thin` to customize the behaviour of `git push`
  command not to use *thin* transfer.

- `git-push:skip-validation`

  It replaced the option `--skip-validation` to customize the comamnd to work
  in some case for Gerrit, for example, too many commits in one push showed below.

```bash
To ssh://gerrit-server:29418/example
 ! [remote rejected]     master -> master (too many commits)
```