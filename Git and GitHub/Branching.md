## `git branch`

This command shows us the current branches and the active branch (with _*****_).

# Creating a branch

`git branch <branch-name>` creates a new branch  
`git switch -c <branch-name>` creates a new branch and switches to it  
`git checkout -b <branch-name>` does the same as above

# Switching branches

`git switch <branch-name>` switches to a different branch  
`git checkout <branch-name>` does the same as above  
`git switch -c <branch-name>` creates a new branch and switches to it  
`git checkout -b <branch-name>` does the same as above

> [!NOTE] 
> You can switch branches only if you have _nothing to commit_ on the current branch.  
> We can also use `git checkout <branch-name>` to switch branches (old way).

# Using git stash

We have to save the current state of our working directory without committing changes.  
`git stash save "message"` saves the changes with a message  
`git stash pop` applies the most recent stash and removes it from the stash list

# Deleting a branch

We have to switch to any other branch. We cannot remove a branch from within itself.  
`git branch -d <branch-name>` deletes a branch  (has to be merged)
`git branch -D <branch-name>` force deletes a branch (regardless of the merging status)

# Renaming a branch

We have to change to the branch we want to rename.  
`git branch -m <old-branch-name> <new-branch-name>`

# Merging Branches

Merging combines changes from one branch into another branch.

## Fast-forward merge

Occurs when the current branch has not diverged from the branch being merged.  
`git merge <branch-name>` merges the specified branch into the current branch using fast-forward if possible

### Three-way merge

Occurs when the branches have diverged and a new commit is created to combine them.  
`git merge <branch-name>` merges the specified branch into the current branch using a three-way merge if necessary

### Resolving merge conflicts

If there are conflicts during a merge, Git will pause the process and mark the conflicts in the files.  
You must resolve the conflicts manually, then add the resolved files with `git add <file-name>`  
After resolving conflicts, complete the merge with `git commit`

> [!NOTE] 
> Always ensure you are on the branch you want to merge changes _into_ before running `git merge`.

### Viewing merge conflicts

`git status` shows files with conflicts  
`git diff` shows the conflicts in detail


