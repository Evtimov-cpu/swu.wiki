# Git merge

*The very last step is merging the branch with the parent branch once you have finished developing your branch and everything is working as it should. The Git merge command is used to achieve this.
To combine various branches into one, the Git merge command is used. Take into account that you must first be on the specific branch you want to merge with your feature branch. To merge your feature branch into the development branch, you need to switch to the dev branch using the command:* 

**$ git checkout dev** 

**And then update the local dev branch using the command:**

__$ git fetch__

*Then, finally, merge it using the command:* 

_$ git merge <branch-name>_