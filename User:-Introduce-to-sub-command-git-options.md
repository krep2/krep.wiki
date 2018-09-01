Both sub-command `git-p` (`git-b`) and `repo` (`repo-mirror`) shared some of the same options from [git]. It's good here to explain the usage of the options as the only references.

With the option `--help`, the options mainly belong to two option groups: *Remote options* and *Import options*. Below options are from `krep` with `v0.3`. Other options in the groups have been removed.

```bash
  Remote options:
    -r REF, --refs=REF  the reference prefix of the remote server
    --branch-refs=HEAD_REF, --head-refs=HEAD_REF
                        the reference prefix of the heads. it will override
                        the one of "refs"
    --tag-refs=TAG_REF  the reference prefix of the tags. it will override the
                        one of "refs"
    -k, --keep-name     keep current head or tag name without new refs as the
                        last part
    --remote=REMOTE, --server=REMOTE, --gerrit-server=REMOTE
                        Set gerrit url for the repository management

  Import options:
    -a, --all           Take all operations except to suppress with opposite
                        option like "--no-tags". The action is merged by the
                        sub-command
    --branches, --heads
                        push all branches to the remote. Once option "--all"
                        is set, it is enabled except "--no-branches" or "--no-
                        heads" is set explicitly
    --tags              push all tags to the remote. Once option "--all" is
                        set, it is enabled except "--no-tags" is set
                        explicitly
    --branch-pattern=HEAD_PATTERN, --head-pattern=HEAD_PATTERN
                        push the matched heads with regex patterns. The
                        replacement rules could be used to update the remote
                        head name
    --tag-pattern=TAG_PATTERN
                        push the matched tags with regex patterns. The
                        replacement rule could be used to update the remote
                        tag names
```

The options can be categorized into two purposes:

* Importing behaviours like how to import
* Importing naming like what to import

Thus, it can be easily to understand how to use the options:

- `remote`
  It's the option to indicate the remote name like ssh://cadappl@github.com and
  similar alternative, which can be customized in user `.gitconfig` file.
- `keep-name`
  It's the one to handle the pushing `head` and `tag`, which prevents to cut the
  name to leave the last segment. The original full name will be used for push.
- `refs`
  It will be treated as the prefix to insert before the pushing `head` and `tag`
  as it's useful in some case not to break local SCM policy to leave the default
  `master` branch. Generally, it's good use `aosp` as the `refs` for Andorid
   Open Source Project ([AOSP]).
- `head-refs`
  It's the option like `refs`, which would override the settings of `refs` if
  existed.
- `tag-refs`
  It's the option like `refs`, which would override the settings of `refs` if
  existed.

- `all`
  The option decides which to push. With the option, both `head`s and `tag`s
  would be push the remote.
- `heads`
  The option decides to push `head` but can be overrided by `all`.
- `tags`
  The option decides to push `tag` but can also be overrided by `all`.
- `head-pattern`
  The option supports the pattern to match the existent local heads for push.
  if dismissed, all `head`s will be pushed.
- `tag-pattern`
  The option supports the pattern to match the existent local tags for push.
  if dismissed, all `tag`s will be pushed.

[git]: https://git-scm.com
[AOSP]: https://source.android.com