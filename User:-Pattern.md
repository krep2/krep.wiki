`krep` handles different cases on the heads and tags of git repositories. If
there's a simply used implementation, it'll satisfy the tool and the framework
with the elemental requirements including:

1. Function match and non-match
1. Function replacement

The two functions can be supported with Python `regex`. Thus, something called
*pattern* is implemented.

### Expression

`krep` supports lots of actions. The actions should be categorized with the
actual behaviours. Several characters are defined with specified delimiters:

|Ch | Function |
|---|-----------------------------------|
| : | Category delimiter                |
| , | Pattern delimiter                 |
| ! | Opposite delimiter                |
| @ | Name delimiter                    |
| ~ | Replacement delimiter             |
| = | Continuuous replacement delimiter |

Effective patterns could be:

```bash
# Matching pattern(s)
p:git-repo
p:git-repo,tools/repo
# Replacement pattern
p:git-repo@~aosp~~
# Continuuous replacement patterns
p:LineageOS/.+@=LineageOS/android=android=,=android/device=device=
```

Here, `p` is defined by the sub-command `git-p` and `repo` for project match
and repository name replacement.