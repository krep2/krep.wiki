`krep` is the tool to import git repositories or source code in directories or
packages into [git] or [gerrit] servers easily.

The tool is split with three branches not to mix the functions. Branch
[base](https://github.com/cadappl/krep/blob/base/README.md) keeps the
elemental framework to dynamically load plug-ins developed with Python. Branch
[cm](https://github.com/cadappl/krep/blob/cm/README.md) adds the functions to
operate with [git], [git-repo], and [gerrit]. Branch
[krep](https://github.com/cadappl/krep/blob/krep/README.md) provides full
functions from upstreams and extra sub-commands.

It has the main functions:

- Exported `topic`
- Loadable `sub-command`

There're some extra components with the so-called `topic`s to assist the
sub-commands. More details can be explored to run the sub-commands with
`--help`.

It also provides the main features:

- configration
- hook
- logging
- option
  - [Introduction to default options](https://github.com/cadappl/krep/wiki/User:-Introduction-to-default-options)
    - [Injection options](https://github.com/cadappl/krep/wiki/User:-Introduction-to-default-options#injected-options)
    - [Extra options](https://github.com/cadappl/krep/wiki/User:-Introduction-to-default-options#extra-options)
  - [Introduce to git options](https://github.com/cadappl/krep/wiki/User:-Introduce-to-git-options)
  - [Introduce to gerrit options](https://github.com/cadappl/krep/wiki/User:-Introduce-to-gerrit-options)
- pattern
  - [Pattern Inside](https://github.com/cadappl/krep/wiki/User:-Pattern)

Other support features are listed:

- Git
  - [Introduce to git options](https://github.com/cadappl/krep/wiki/User:-Introduce-to-git-options)
  - [Introduct to git extra options](https://github.com/cadappl/krep/wiki/User:-Introduct-to-git-extra-options)
- Gerrit
  - [Introduce to gerrit options](https://github.com/cadappl/krep/wiki/User:-Introduce-to-gerrit-options)

And all sub-commands within branch `krep` are:

- `batch` for sub-command batch execution with a config file in git-config or
  XML format
- `git-b` for git bare repositories created with the command `git clone --bare`
- `git-p` for git repositories with the command `git clone`
  - [Sub command: git-p](https://github.com/cadappl/krep/wiki/User:-Sub-command:-git-p)
- `pki` for source code package immigration
- `repo` for the [git-repo] project
- `repo-mirror` for the [git-repo] project created with the command `repo init --mirror`
  - [Sub command: krep repo](https://github.com/cadappl/krep/wiki/User:-Sub-command:-krep-repo)

Tips:

- [Import projects to github.com](https://github.com/cadappl/krep/wiki/Import-to-github)

------
For developers, there're wiki pages to dig more into the code and designs. The
page name has the prefix like `Developer`.

- [Developer: Introduce to option extensions](https://github.com/cadappl/krep/wiki/Developer:-Introduce-to-option-extensions)
- [Developer: Introduce to krep XML format](https://github.com/cadappl/krep/wiki/Developer:-Introduce-to-krep-XML-format)

[git]: http://www.git-scm.org
[git-repo]: https://code.google.com/p/git-repo
[gerrit]: https://www.gerritcodereview.com