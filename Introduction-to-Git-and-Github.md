## Getting Set Up

1. Download and install [Git](https://git-scm.com/)
2. **Windows**: install [Tortoise Git](https://tortoisegit.org/download/) and [Visual Studio Code](https://code.visualstudio.com/)
3. Linux/MacOS: tbd

[Git and GitHub for Beginners - Crash Course](https://www.youtube.com/watch?v=RGOj5yH7evk)

1. Notes
   1. Definition: *Repository* -> folder or place where project is kept
   2. `HEAD`: the current branch (analogous to the 'working copy' if you're coming from Subversion)
   3. COMMANDS
      1. **`Branch` Command** [(more info here)](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
         1. Used to create feature branches and hotfixes
         2. Do NOT reuse branches that have already been merged. Delete them instead.
         3. `git branch` Lists existing branches and shows currently checked out branch
         4. `git branch <branch_name>` Creates new branch but doesn't do a checkout
         5. `git checkout <branch_name>` Switches `HEAD` to an existing branch
         6. `git checkout -b <branch_name>` Creates a new branch and switches to it. Combination of the previous two commands.

      2. **`Diff` Command**
         1. Used to show differences between branches
         2. `git diff <other_branch>` Shows differences between `HEAD` and `<other_branch>`

