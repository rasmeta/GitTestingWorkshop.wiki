# Intro to git

## Basic git commands:
* clone
* commit
* push
* pull
* fetch
* branch
* checkout
* merge
* stash

## .gitignore

A file used to configure automatic file exclusion in the repository based on regular expressions.

## Gitflow branches:
- master - Latest stable
- develop - Latest staging.
- release/* - Release branches. ALWAYS branched from develop. Merged into master after releasing new version. The only changes allowed on this branch after its creation are bugfixes (merged into develop after fixing).
- hotfix/* - ALWAYS branched out from master. Merged down into master and develop upon finishing the fix.
- feature/* - ALWAYS branched from develop. These are branches that are made for daily work, i.e. hiding some button when some condition is met would be a feature developed in a feature branch.