`krep` is the tool to import git repositories or source code into the [git] or [gerrit] server easily.

It provides several sub-commands to work with the git repositories and [git] or [gerrit] servers. Currently it supports following sub-commands:

- `batch` for sub-command batch execution with a XML config file
- `git-b` for git bare repositories created with the command `git clone --bare`
- `git-p` for git repositories
- `repo` for the [git-repo] project
- `repo-mirror` for the [git-repo] project created with the command `repo init --mirror`

There're some extra components with the so-called `topic`s to assist the sub-commands. More details can be explored to run the sub-commands with `--help`.

[git]: http://www.git-scm.org
[git-repo]: https://code.google.com/p/git-repo
[gerrit]: https://www.gerritcodereview.com