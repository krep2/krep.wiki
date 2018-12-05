It's a requirement sometime to immigrate a `git` repository form one place to a
new place under specific SCM policies personally or officially for companies.

It's not a hard job to immigrate one repository manually even with complicated
policies to handle the git head and tag names. But it's appreciated to have a
tool to accomplish.

`krep` is the tool to support the immigration of `git` project into [gerrit]
server with lots of options.

It includes the functionalities:

- Create the new repository if it's not existed
- Clone or synchronize the latest code form remote repository
- Push heads and/or tags to the gerrit server for immigration
  - pushed heads/tags can be filtered out with regex patterns
  - pushed heads/tags can be renamed with name prefix
  - pushed heads/tags can be renamed with regex patterns
  - pushed heads/tags can be renamed to keep the last segmentation

With the output of `krep git-p --help`, it's clearly to see the options.

```bash
$ krep git-p --help
Usage: krep git-p [options] ...

Download git project and import to the remote server.

It supports to clone the full git repository outside and import the specified
branches and tags into the remote gerrit server.

If the remote server hasn't registered the named repository, a new gerrit
repository will be requested to create with the description.

The default description has the format "Mirror of GIT_URL". If option
"--no-description" is used, no description will be added. The description
could has a customized format like "Mirror of %url", which %url would be
replaced by GIT_URL.

Options:
  --version             show program's version number and exit
  -h, --help            show this help message and exit

  Global file options:
    -w DIR, --working-dir=DIR
                        Set the working directory. default:
                        /home/ccc/v/router/source
    --pattern-file=PATTERN_FILE
                        Set the pattern file in XML format for patterns

  Global debugging options:
    -T, --dryrun        try running the command without actual execution of
                        commands
    -v, --verbose       set repeatedly to output debugging info

  Global other options:
    --force             force to execute the operations
    --offsite           not to fetch from the network and work offline
    -p PATTERN, --pattern=PATTERN
                        Set the patterns for the command
    --extra-option=EXTRA_OPTION
                        extra options in internal group with prefix. The
                        format is like "inject-option":
                        
                        Gerrit options for create-project:
                          gerrit-cp:branch          initial branch name
                          gerrit-cp:empty-commit    to create initial empty commit
                          gerrit-cp:description     description of project
                          gerrit-cp:owner           owner(s) of the project
                          gerrit-cp:parent          parent project

  File options:
    --hook-dir=HOOK_DIR
                        Indicates the directory with the preinstalled hooks

  Remote options:
    -r REF, --refs=REF  the reference prefix of the remote server
    --branch-refs=HEAD_REF, --head-refs=HEAD_REF
                        the reference prefix of the heads. it will override
                        the one of "refs"
    --tag-refs=TAG_REF  the reference prefix of the tags. it will override the
                        one of "refs"
    -k, --keep-name     keep current head or tag name without new refs as the
                        last part
    --disable-gerrit    Disable gerrit server, default is to enable gerrit
    --remote=REMOTE, --server=REMOTE, --gerrit-server=REMOTE
                        Set gerrit url for the repository management
    --repo-create       Create the repository by default: False
    --description=DESCRIPTION, --repo-description=DESCRIPTION
                        Set the repository description in gerrit when creating
                        the new repository. If not set, the default string
                        will be used. "--no-description" could suppress the
                        description
    --git=GIT_URL, --git-url=GIT_URL
                        Set the git repository url to download and import
    --rev=REVISION, --revision=REVISION, --branch=REVISION
                        Set the initial revisions to download

  Import options:
    --skip-validation   Skip the validation with lots of commits. More info
                        can refer to gerrit document for user upload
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
    -n NAME, --name=NAME, --project-name=NAME
                        Set the project name or local url. If it's not set,
                        the name will be generated from the git name.
    --bare              Clone the bare repository
    -m LOCATION, --mirror=LOCATION
                        Set the git repository mirror location
```

Linux git repository could be the best example to import. The strict policy for
the new immigrated repository in `git://some-git-server` could be:

- Name `kernel` instead of linux to demostrate the rename
- Add `official` as the prefix of heads not to use default `master` branch
- Keep the name of tags without rename
- Push both git heads and tags to the server

Then the command line could be:

```bash
$ krep git-p -n kernel --remote git://some-git-server --head-refs official --all \
  --git git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git
```

During pushing, especially with fetching again after a long time, Gerrit (2.15.4
or higher) will [throw errors because of lots of commits](https://gerrit-review.googlesource.com/Documentation/error-too-many-commits.html).
At the time, the extra option `git-push:skip-validation` need be appended to the
command line:

```bash
$ krep git-p -n kernel --remote git://some-git-server --head-refs official --all \
  --git git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git \
  --extra-option "git-push:skip-validation"
```

[gerrit]: https://www.gerritcodereview.com