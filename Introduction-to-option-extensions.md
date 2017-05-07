Python provides several ways to accept the command line options like `optparse`
and `argparse`. it can almost handle all options except that was supported by
`krep`:

- `no` prefix for an option to indicate the negative value
- Overrided options from the configuration files
- Injected options from the options of `batch` sub-command

Some demonstrations could be:

```bash
# Inject the offiste for the sub-command repo-mirror
krep batch -f all.xml -p aosp --inject "--offsite"
```

```bash
# Suppress the tag pushing
krep batch -f all.xml -p git-repo --inject "--all" --inject "--no-tags"
```

Because of all the new changes, a new implemented `options.py` was added to
inherit from `optparse.OptionParser` and `optparse.Values`.

The extensions of `optparse.OptionParser` includes:

- Add an implicited option into a "Pseduo options" group if an opposite option
  is provided and it's not an existed option registered by any of the
  sub-command
- Suppress the option and set the default value if provided for the sub-command
  as a sub-class of other sub-command to remove some of the options. With it,
  the sub-command can be more simple to adjust the option as a new sub-command.
  For example, The difference of `repo_mirror_subcmd` and `repo_subcmd`

And the extenions of `optparse.Values` have:

- Secure the value and convert to the right types (according to the option type
  if provided) for `ensure_value`
- Combine two option values with/without the override
- Generate the different option values comparing with others

With the extensions, more powerful functions could be implementated by `krep`.