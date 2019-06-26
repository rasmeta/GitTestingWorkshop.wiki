# Intro to git

## Basic git commands:
* clone - create local repository copy from a given source
* commit - save changes to current branch
* push - send changes from this branch to a different repository copy
* pull - get changes on this branch from different repository copy and apply them (merge if needed)
* fetch - get changes on this branch from different repository copy
* branch - branches management
* checkout - switch to another branch
* merge - merge two branches together
* stash - save current changes 'for later' with some name. Very useful if you don't want to commit these yet.

## .gitignore

A file used to configure automatic file exclusion in the repository based on regular expressions.

## Gitflow branches:
- master - Latest stable
- develop - Latest staging.
- release/* - Release branches. ALWAYS branched from develop. Merged into master after releasing new version. The only changes allowed on this branch after its creation are bugfixes (merged into develop after fixing).
- hotfix/* - ALWAYS branched out from master. Merged down into master and develop upon finishing the fix.
- feature/* - ALWAYS branched from develop. These are branches that are made for daily work, i.e. hiding some button when some condition is met would be a feature developed in a feature branch.