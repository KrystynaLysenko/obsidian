A *remote* is a shared Git repository that allows multiple collaborators to work on the same Git project from different locations.
Collaborators work on the project independently, and merge changes together when they are ready to do so.
A remote address have a name `origin` (can be changed).

# `git clone`
In order to get your own replica of code from remote repository, you have to ***clone*** it:
```
git clone <remote-location> <clone-name>
```
- `<remote-location>` tells Git where to find the remote (web address or filepath)
-  `<clone-name>` is the name you give to the directory, in which Git with clone the repository (IS OPTIONAL)

# `git remote -v`
You can see a list of Git project's remotes with the command:
```
git remote -v
```
``` Output:
$ git remote -v
origin  /home/ccuser/workspace/curriculum/science-quizzes (fetch)
origin  /home/ccuser/workspace/curriculum/science-quizzes (push)
```
- Git lists the name of the remote, `origin`, as well as its location.
- Git automatically names this remote `origin`, because it refers to the remote repository of origin. However, it is possible to safely change its name.
- The remote is listed twice: once for `(fetch)` and once for `(push)`.

# `git fetch`
We can see if changes were made to the remote repository with the `git fetch` command. This will not merge changes from the remote. It brings them on a *remote branch*.

# `git merge origin/master`
The command `git merge origin/master` specifically merges the remote `origin` repository's `master` branch into your current branch, which is usually `master`. If you're working with different branches, you would replace `origin/master` with the appropriate remote and branch names.

# ***Git workflow***
1. **Fetch** and **merge** changes from the remote.
2. **Create a branch** to work on a new projects feature.
3. **Develop** a feature on your branch and **commit** your work.
4. **Fetch** and **merge** from the remote again (in case new commits were made while you were working).
5. **Push** your branch up to the remote for review.
 
Steps 1 and 4 are a safeguard against _merge conflicts_, which occur when two branches contain file changes that cannot be merged with the `git merge` command.

# `git push`
`git push` "pushes" your changes up to the `origin`. After review, it can merged into the `master` branch.
```
git push origin <your-branch-name>
```