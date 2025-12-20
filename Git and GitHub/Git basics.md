## `git init`
We can turn a directory into git repository with `git init` command.
![[git workflow_fullwidth.svg]]
## Git Workflow
A Git project has ==3 parts==:
1. A *Working Directory* - when you'll be doing all the work: editing, creating, deleting, organizing.
2. A *Staging Area* - where you will list changes you make to the working directory
3. A *Repository* - where Git permanently stores those changes as different versions of the project
Changes are saved with a **commit**.

## `git status`
You can check changes made to the files in the working directory with `git status` command.

## `git add`
It stages new file, modification or deletion to be included in the next commit.
To add all the files in the directory we use: `git add .` or we can also add multiple files at once like so `git add filename filename filename...`

## `git diff`

We can check the differences between working directory and staging area with `git diff filename` command.

## `git commit`
Permanently stores changes from the staging area into the repository.

```
git commit - m "Message..."
```

Standard Conventions for Commit Messages:
- Must be in quotation marks
- Written in the present tense
- Should be brief (50 characters or less) when using `-m`

## `git log`
This command shows a list of commits in the chronological order.
In the output, notice:
- A 40-character code, called a _SHA_, that uniquely identifies the commit. This appears in orange text.
- The commit author (you!)
- The date and time of the commit
- The commit message
We can also make Git show us info in one line with `git log --oneline`.
## **Git Cheat Sheet**![[git-cheat-sheet-education.pdf]]