**Initializing Git (MUST BE DONE FIRST)**
1. Navigate to correct directory using 'cd nextdirectory'
2. git init
_I prefer to navigate my directories one file at a time, but you can also type the full directory._

**Adding a Remote Repository**
1. git remote add origin https://github.com/citlalih1421/Group3-SE
2. git remote -v _(verifies the remote repo was added)_

**Pushing to a Branch in the Remote Repository**
1. git branch (returns current branch)
2. git checkout -b localbranchname
3. git add .
4. git commit -m "Your commit message goes here"
5. git push -u origin newbranchname _(put Development if pushing to that branch)_

**Fetching Changes to the Branch**
_put Development if fetching changes made by the others_
1. git fetch origin branch 
2. git merge origin/branch