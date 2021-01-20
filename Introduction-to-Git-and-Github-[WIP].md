## Getting Set Up

1. Download and install [Git](https://git-scm.com/)
2. **Windows**: install [Tortoise Git](https://tortoisegit.org/download/) and [Visual Studio Code](https://code.visualstudio.com/)
3. Linux/MacOS: tbd

[Free Code Camp: Git and GitHub for Beginners - Crash Course](https://www.youtube.com/watch?v=RGOj5yH7evk)


## Definitions
1. *Repository*: folder or place where project is kept
2. *Branch*: a named (labeled) commit in the commit tree such as `MASTER`, `MAIN`, `issue-1234`, or `Kevin`. Created with the `branch` command (see below).
2. `HEAD`: the current branch (analogous to the 'working copy' if you're coming from Subversion). Switch between branches using the `branch` command (see below).

## Shell Commands
1. To show a list of available commands, execute `git` without any options.
1. **`Help` Command**
   1. Launches help for specified command in HTML browser
   2. `git help <command>`
1. **`Init` Command**
   1. Use this command to create (initialize) a new repo in the current folder.
   2. `git init`
1. **`Config` Command**
1. **`Status` Command**
1. **`Add` Command**
1. **`Stage` Command**
1. **`Commit` Command**
1. **`Branch` Command** [(more info here)](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
   1. Used to create new feature branches and hotfixes
   2. Think of branches as named pointers to a specific commits. Committing while on a branch moves that pointer to the new commit.
   3. Do NOT reuse branches that have already been merged. Delete them instead.
   4. `git branch` Lists existing branches and shows currently checked out branch
   5. `git branch <branch_name>` Creates new branch but doesn't do a checkout
   6. `git branch -d <branch_name>` Deletes a branch. This removes the named pointer. It doesn't remove any of the commits themselves.
1. **`Checkout` Command**
   1. Used to switch between branches
   2. `git checkout <branch_name>` Switches `HEAD` to an existing branch
   3. `git checkout -b <branch_name>` Creates a new branch and switches to it. Combination of the previous two commands.
1. **`Diff` Command**
   1. Used to show differences between branches
   2. `git diff <other_branch>` Shows differences between `HEAD` and `<other_branch>`
1. `Merge`
1. `Clone`
1. `Fetch`
1. `Pull`
1. `Push`
1. `Remote`
   1. `remote add origin`
 

