## Getting Set Up

1. Download and install [Git](https://git-scm.com/)
2. **Windows**: install [Tortoise Git](https://tortoisegit.org/download/) and [Visual Studio Code](https://code.visualstudio.com/)
3. Linux/MacOS: tbd

[Free Code Camp: Git and GitHub for Beginners - Crash Course](https://www.youtube.com/watch?v=RGOj5yH7evk)

Full text of Pro Git book is available [here](https://git-scm.com/book/en/v2)

## Definitions
1. *Repository*: folder or place where project is kept
2. *Branch*: a named (labeled) commit in the commit tree such as `MASTER`, `MAIN`, `issue-1234`, or `Kevin`. Created with the `branch` command (see below).
2. `HEAD`: the current branch (analogous to the 'working copy' if you're coming from Subversion). Switch between branches using the `branch` command (see below).

## Shell Command Cheat Sheet
Note: Command syntax in square brackets is optional.

1. To show a list of available commands, execute `git` without any options.
1. **`Help` Command**
   1. Launches help for specified command in HTML browser
   2. `git help <command>`
1. **`Init` Command**
   1. Use this command to create (initialize) a new repo in the current folder.
   2. `git init`
1. **`Config` Command** [(more info here)(https://git-scm.com/docs/git-config)
   1. Configures settings either for the current repo or for all repos on the local machine.
   2. `git config [--global] user.email "you@example.com"` - sets your email address for your commits to the repo. Add the --global flag to make this a system wide setting.
   3. `git config [--global] user.name "first_name last_name"` - sets your name for commits to the repo.
1. **`Status` Command**
   1. `git status` Displays the current branch, as well as the status of all untracked or modified files in the current Git branch.
   2. New and modified files will be listed as either staged for the next commit or unstaged and left out of the next commit.
1. **`Add` Command** [(more info here)](https://git-scm.com/docs/git-add)
   1. Used to move new and modified files to the Git "staging" area.
   2. Staged files will be part of the next commit to the branch, while unstaged files will remain with outstanding changes.
   3. This allows you to pick and choose which files to include in a particular commit, at a file-by-file level.
   4. `git add .` Adds all untracked and modified files in the current Git workspace to the staging area.
   5. `git add <filename>` Adds a specific file (or wildcard pattern) to the staging area.
   6. `git reset` Unstages all files, i.e. clears the staging area. More on the `reset` command below.
1. **`Stage` Command** - this is basically just an alias for `git add`
1. **`Commit` Command** - save staged file changes to a new commit in the checked out branch. The branch label will advance to the new commit.
   1. `git commit [-m "header message" [-m "extended message"]]` - commits the staged changes along with the header and optional extended message. If the first -m option is left out, Git will launch the system's default text editor and allow you to add a commit message. Exiting the editor without saving or a blank message will cause the commit to fail.
   2. `git commit -a|--all ...` - the -a|--all switch will automatically stage all available files and then commit.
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
1. **`Reset` Command**
1. **`Diff` Command**
   1. Used to show differences between branches
   2. `git diff <other_branch>` Shows differences between `HEAD` and `<other_branch>`
1. **`Merge` Command**
1. **`Remote` Command**
   1. Used to list a remote repository that you want to push to or pull from.
   1. `remote add <remote_label> <user@host.com:path/to/git/repo>` - adds a link to a remote repo named _remote_label_, using the username and path provided. The remote label can be any name you want, such as _origin_, _github_, _kevin_, or _archive_.
1. **`Clone` Command**
1. **`Fetch` Command**
1. **`Pull` Command**
1. **`Push` Command**

 

