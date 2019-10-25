# Create Repository
Modification of procedure [here](https://github.com/new).
## Preliminary
1. [generate a token for HTTPS and command line](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line)
1. `git --version`
1. `pwd`, `ls -a` to show hidden folders
## Setup
1. Navigate to location of new repo (e.g., `/mnt/f/blahblah`)
1. `git init`, then `ls -a` and look for `.git` folder
1. Log in to GitHub, select `+` near upper right, then "new repository", make public
1. At command line [from "push an existing repository from the command line"], `git remote add origin <repo path>`
1. `git remote -v` to see _fetch_ and _push_ branches
1. `git status` to see list of untracked/changed files
1. `git add --all` to add everything
1. `git status` to see new files added
1. `git commit -m "reason for commit"`
1. `git push -u origin master`, enter GitHub ID and use generated token for password
1. `git status` to see "branch is up to date with origin/master, nothing to commit, working tree clean"
