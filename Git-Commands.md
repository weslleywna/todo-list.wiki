### Syncronize Local Branch Exactly Like Remote Branch
`git reset --hard origin/main` <remote/branch>
***
### Remove All Local Branches not on Remote
`git branch -r | egrep -v -f /dev/fd/0  <(git branch -vv | grep origin) | xargs git branch -d`

Understanding command:
* First we get all remote branches using the `git branch -r` command
* Next, we get the local branches not on the remote using the `egrep -v -f /dev/fd/0 <(git branch -vv | grep origin)` command,
* Finally we delete the branches using the `xargs git branch -d` command.

