`krep` is the tool to import git repositories or source code in directories or packages into [git] or [gerrit] servers easily.

With the contributions from the upstream branches, codes in branch `krep` provide sub-commands to work with the [git] repositories and [git] or [gerrit] servers. Currently it supports following sub-commands:

- `batch` for sub-command batch execution with a config file in git-config or XML format
- `git-b` for git bare repositories created with the command `git clone --bare`
- `git-p` for git repositories with the command `git clone`
- `pki` for source code package immigration
- `repo` for the [git-repo] project
- `repo-mirror` for the [git-repo] project created with the command `repo init --mirror`

There're some extra components with the so-called `topic`s to assist the sub-commands. More details can be explored to run the sub-commands with `--help`.

[git]: http://www.git-scm.org
[git-repo]: https://code.google.com/p/git-repo
[gerrit]: https://www.gerritcodereview.com