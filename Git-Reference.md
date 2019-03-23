**Create a new repository and commit changes:**

From folder ~/GitHub/

0. On GitHub, navigate to the main page of the repository.

1. Create repository on github barnato. Example is SQL repo.

2. Git clone and copy https://github.com/Barnato/SQL.git 

3. Open Terminal. Git clone https://github.com/Barnato/SQL.git Press enter

4. Git init SQL - create a new local branch called SQL. (Will 
need to manually configure repository to use github as remote
git remote add origin git@github.com:matttelliott/testestestes.git
)

5. Cd SQL

6. Git pull (to avoid merge conflicts)

**Create A New Branch**

1. Git checkout -b [name of feature-branch] - create a new branch to keep working changes separate from production.

**Commit Changes**

1. Create file. Make changes.

2. Git status - show status of current directory - which files are changed and which files will be included in the next commit.

3. Git add - A add all files in the directory to the staging area for the next commit. 

4. Git commit - opens editor and creates a new commit with all changes currently in the staging area.

5. Git push - push changes to github. May need to do git push --set-upstream origin feature-branch

Note: If you do not know your branch name use the command Git branch

**Create a Pull Request**

1. Go to github.com/barnato/sql

2. If your branch is not shown on the main page, go to the pull requests tab and click new pull request

3. Add a descriptive message and title for your pull request

4. Create the Pull Request

5. Wait for teammates to review pull request. Of it is a repo you have rights to click Compare pull requests.

6. When the pull request is approved (either by yourself or team member), merge it into master branch

**Forgetting To Create a New Branch and Committing to Master**

This article [Git Oh I Meant to Create a New Branch First](https://lostechies.com/derickbailey/2010/06/08/git-d-oh-i-meant-to-create-a-new-branch-first/) proved a useful resource when I got over-enthusiastic and went straight into working in the code without creating a new branch. 

1. Git log - check the commits and record the first seven characters of the sha associated with the commit you would like to undo. 

2. Git reset [sha number] e.g., git reset 2f7efb32

3. Do git log again. The commit you made accidentally should no longer be in the log (check for the sha).   

4. Go back to step 3 Git checkout -b feature-branch - create a new branch to keep working changes separate from production.