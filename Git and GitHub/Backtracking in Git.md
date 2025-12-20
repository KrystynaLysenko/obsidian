Backtracking in Git enables us to cancel unwanted changes and got to the earlier version the project.

## head commit
*Head commit* is the most recent commit (similar to head pointer).

## git checkout
You can reverse a file to look like it did before you made your last commit with `git checkout HEAD filename`  or `git checkout -- filename` command.

## git reset I
You can *unstage* one or more files from the commit with `git reset HEAD filename` command. It does not discard the changes in the file, just removes it from the staging area so it will not be included in the next commit.

## git reset II
You can reverse commit with `git reset commit_SHA` *the first 7 characters of the SHA of a previous [commit](https://www.codecademy.com/resources/docs/git/commit).* command.

## git commit --amend
*WORKS ONLY ON THE PREVIOUS COMMIT.* Amends the last commit.
```
git commit -m "add files"
git add forgotten_file
git commit --amend
```

## How to make Git ignore some files
For example, want to hide files with files with credentials, dependencies, or system files. For that we will use `.gitignore` file. Inside of the file, we can specify filenames we want to ignore.
For example, we want to ignore all the files with `.log` extension, so we would type `*.log` into our `.gitignore` file. The file is usually located in *root directory* of our Git repo.
To *view ignored files* we can use `git status --ignored` command.