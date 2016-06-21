# General Commands #
`<ARG>` =>  Required field  
`[ARG]` => Optional field  
`{ARG} {ARG} .. ` => Choose one 
 
## Linux ##
| command | description |
|---|---|
| `ctrl + c` |  Stop the currently executing program|
| `ls` | List the files is the current directory |
| `cd <RELATIVE_PATH>` | Change directory to a relative location (use `../` for up)|
| `cd ~` | change directory to the home folder |
| `cd /<ABSOLUTE_PATH>` | Change directory to an absolute location |

## Git ##
| command | description |
|---|---|
|`git clone <URL>` | Clone a repository from an URL |
|`git fetch --all --prune` | Get all new branches and remove deleted ones |
|`git pull` | Get all changes |
|`git status` | Show the status of your local copy |
|`git commit {-a} {<FILE> ..}` | Commit changes (all or specified files) |
|`git add {-A} {<FILE> ..}` | Add new files |
|`git push` | Push all made commits to the remote |
|`git clean -f -d` | Remove all untracked files |
|`git reset --hard` | Reset all changes to the last commit |
|`git checkout {<BRANCH>} {<COMMIT>}` | Go to another branch or a specified commit |
|`git checkout -b <NAME>` | Create a new branch |