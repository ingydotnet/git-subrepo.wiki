# Create a subrepo from a folder in old/existing work, for use in other projects (i.e. split from git subtree)

First cd into your local copy of that work.

Create a subrepo of that work, then create a branch for that subrepo:
```<bash>
$ git subrepo init <subdir>
$ git subrepo branch <subdir>
$ git branch
* master
  subrepo/<subdir>
```

That branch can be pushed/pulled wherever you need.

Instead of putting <subdir> into its own branch in the repo, you may put the <subdir> into its own (remote) repo instead, see `git subrepo help init`:
```<bash>
$ git subrepo init <subdir> [-r <remote>] [-b <branch>]
$ git subrepo push <subdir>
```

After making changes and to push those changes back to that old project, you may either use `git push`, `git subrepo push`, `git subrepo pull` depending on the context.