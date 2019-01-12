# ![Q](https://upload.wikimedia.org/wikipedia/commons/1/14/Capitalis_quadrata_Q.SVG): How do I create a subrepo from a folder in old/existing work? (i.e. split from git subtree)

![A](https://upload.wikimedia.org/wikipedia/commons/5/52/Acap.svg): This answer assumes your old work is in a git repository, and you want to keep the commit history of the commits relevant to `<subdir>`.

You have two options depending on where you want to keep the new subrepo. It must be maintained in a separate repo or branch from the old project. Either:

### 1. You may put the `<subdir>` into its own separate _repository_ (`<remote>`), with optional unique branch name (`<branch>`):
 ```<bash>
 $ cd <old-project>
 $ git subrepo init <subdir> -r <remote> [-b <branch>]
 $ git subrepo push <subdir>
 ```

 This is likely what you want, as the shared code will then be in its own repository. You may then use this as a subrepo in your new project via the `git subrepo clone` command:
 ```<bash>
 $ cd <new-project>
 $ git subrepo clone <remote> [<subdir>] [-b <branch>]    # Use <remote>, <branch> as above- where you had put the shared code. <subdir> is where you want the subrepo in this new project.
 ```

### 2. Or we can keep the `<subdir>` in its own _branch_ in the original repository:
 ```<bash>
 $ cd <old-project>
 $ git subrepo init <subdir>
 $ git subrepo branch <subdir>
 $ git branch
 * master
   subrepo/<subdir>    <--This is the branch containing <subdir> and all its history
 ```

 That branch can be pushed/pulled wherever you need. This might be a bit cleaner for you in your use case.
 You may then use this as a subrepo in your new project via the `git subrepo clone` command:
 ```<bash>
 $ cd <new-project>
 $ git subrepo clone <old-project> [<subdir>] [-b 'subrepo/<subdir>']    # Use the correct branch name shown above.
 ```
### Synopsis
Do whichever makes the most sense for your shared code as it pertains to your use case. For one project it may make sense to keep the subrepo in the original repository, but for another it may make more sense to put it into a separate repository (e.g. for GitHub issues tracking, etc).

To migrate changes you've made back to that old project, you may either use `git push`, `git subrepo push`, or `git subrepo pull` depending on the context.

# ![Q](https://upload.wikimedia.org/wikipedia/commons/1/14/Capitalis_quadrata_Q.SVG): How do I change the subrepo's tracking branch?

![A](https://upload.wikimedia.org/wikipedia/commons/5/52/Acap.svg): If you want to switch tracking branch on one of your subrepos, say go to another tag use:

`git subrepo clone --force -b <new_remote_branch> <remote>`

This will re clone your subrepo and make it track another branch. Note that if you do this changes that you haven't pushed to the subrepo will only be left in the main repo.

# ![Q](https://upload.wikimedia.org/wikipedia/commons/1/14/Capitalis_quadrata_Q.SVG): Difference between git-subrepo, subtree, and submodule?

![A](https://upload.wikimedia.org/wikipedia/commons/5/52/Acap.svg): With subtree/submodule you may find the procedure to update and manage the common code to be more [difficult](https://stackoverflow.com/a/33579069/1185900) ([details](https://www.atlassian.com/blog/git/alternatives-to-git-submodule-git-subtree))
 and [history cluttering (old critique of git-subrepo from 2014 no longer relevant)](http://www.mos6581.org/git_subtree_alternative). With git-subrepo you can make changes within a project to the common code, commit them, and push them upstream with one `git subrepo push` command.

[git-stree has been deprecated](https://github.com/deliciousinsights/git-stree) in favor of git-subrepo [#116](https://github.com/ingydotnet/git-subrepo/issues/116).

There are still unsolved problems in git-subrepo, it is essentially still in beta unready for mainstream release. However you may find it satisfies your needs.

| | git-subrepo | subtree | submodule |
| :--- |:---| :---| :--- |
| initialize from existing repo/subdir | `git subrepo init` | `git subtree split` | `git clone` |
| | | | `git filter branch` |
| | | | [many more commands](https://stackoverflow.com/questions/17413493/create-a-submodule-repository-from-a-folder-and-keep-its-git-commit-history) |
| | | |
| put separated common code into new project | `git subrepo clone` | `git subtree add` | `git submodule add` |

# ![Q](https://upload.wikimedia.org/wikipedia/commons/1/14/Capitalis_quadrata_Q.SVG): I have a repository with commits on the order of 10^5 to 10^6 and I am concerned about performance. What is the performance/complexity of subrepo?
![A](https://upload.wikimedia.org/wikipedia/commons/5/52/Acap.svg): There are two facets to consider: 1) the setup with `git subrepo init`, and 2) routine pushing/pulling the subrepo (which requires a search for a common ancestor). For smaller repositories you will encounter hardly any delay.

### Initialization performance with `git subrepo init`
`git subrepo init` with 34000 commits took 10.5 minutes (taken Feb 15th):
 >32,000 commit repo with almost 400,000 files.
 >The Demo subdir is only referenced in 112 of those commits. [#144](https://github.com/ingydotnet/git-subrepo/issues/144#issuecomment-184467569)

 Subtree's split ran much slower than `git subrepo init` (quote fixed to reflect a performance increase):
 > rather than 10.5 minutes with subrepo and 6 hours with subtree. [#145](https://github.com/ingydotnet/git-subrepo/issues/145#issuecomment-183458709)

 Optional performance increases are in the works [#142](https://github.com/ingydotnet/git-subrepo/issues/142). e.g. option to --squash history into single commit may speed up `git subrepo init` from the 10.5 minutes to ~3  minutes as robe070 found above in [#145](https://github.com/ingydotnet/git-subrepo/issues/145). However squashing the history will loose the commit messages, and may not be what you want.

Initialization only has to be done once.

### Performance/complexity when pushing/pulling the subrepo
Thanks to grimmySwe the complexity of subrepo pushing/pulling is now excellent ([#138](https://github.com/ingydotnet/git-subrepo/issues/138) pushed Feb 9th). This follows a tree-hash common-ancestor algorithm (which may change with #142):
 > * Algorithm to find common tree ancestor (done in merge-base):
 > * (S=Subrepo, C=Clone of subrepo)
 > * Best case S+C (We always go through all commits at least once to detect duplicates)
 > * Worst case of 2S+C
 > * As C and S grows the time spent finding merge base will increase. The average case should often be like the best case because if you pull/push regularly you will find matches sooner. A reverse search is made (from most recent commit to oldest).
 > * But... worst case is having a common clone commit and then have a small change in you C that you never push.

Performance at 10^5 commits using git-subrepo v0.3.1 currently appears to be around [4 minutes](https://github.com/ingydotnet/git-subrepo/issues/142#issuecomment-191504466), but is much faster using a different git-subrepo branch [#265](https://github.com/ingydotnet/git-subrepo/issues/265).

In git-subrepo v0.3.0-0.3.1 consider squashing the history in order to have optimal push/pull performance. In 0.4.0 squashing the history won't help much other than initialization time.

# ![Q](https://upload.wikimedia.org/wikipedia/commons/1/14/Capitalis_quadrata_Q.SVG): What is currently going on in git-subrepo development? Status?
![A](https://upload.wikimedia.org/wikipedia/commons/5/52/Acap.svg): In master (v0.3.0-0.3.1) a new tree hash based implementation was used. It had been found to have [several drawbacks](https://github.com/ingydotnet/git-subrepo/issues?utf8=%E2%9C%93&q=label%3A%22Solved+by+142%2F216%22+). Try branch issue/216 if you encounter issues with master (v0.3.0-0.3.1). git-subrepo [is moving back to having values stored in .gitrepo](https://github.com/ingydotnet/git-subrepo/issues/269#issuecomment-298888343) as was done in [0.2.3](https://github.com/ingydotnet/git-subrepo/issues/142#issuecomment-182387365). More [details](https://github.com/ingydotnet/git-subrepo/issues/142#issuecomment-196026648).

These changes [will be in the 0.4.0 master release](https://github.com/ingydotnet/git-subrepo/issues/216) after review [#280](https://github.com/ingydotnet/git-subrepo/issues/280). More [details](https://github.com/ingydotnet/git-subrepo/wiki/0.4.0-Release-Plan).

# ![Q](https://upload.wikimedia.org/wikipedia/commons/1/14/Capitalis_quadrata_Q.SVG): If I managed to push, but the local .gitrepo is not updated (version 0.4.0+)
![A](https://upload.wikimedia.org/wikipedia/commons/5/52/Acap.svg): When do this happen? If the subrepo push failed and you try the push manually, you will not get the updated .gitrepo file. Easiest way to update your local gitrepo is to perform a new clone overwriting the existing one. You will need to use the --force flag for this.