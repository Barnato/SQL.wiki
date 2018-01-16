Adding new file to GitHub using the command line 

1. Mkdir ~/sqlvicky

2. Cd ~/sqlvicky/sql2

3. Inside the ~/sql2

4. git clone https://github.com/Barnato/SQL.git

5. Create new file 

6. Save changes

7. Initialize the local directory as a Git repository.

8. git init

9. Add the files in your new local repository. This stages them for the first commit.
git add .

**Adds the files in the local repository and stages them for commit. To unstage a file, use 'git reset HEAD YOUR-FILE'.**

**Commit the files that you've staged in your local repository. Note if specifying specific file need full filename and file extension** e.g. filename.rtf

10. git commit -m "First commit" 

commits the tracked changes and prepares them to be pushed to a remote repository. To remove this commit and modify the file, use 'git reset --soft HEAD~1' and commit and add the file again.

9. Copy remote repository URL field. At the top of your GitHub repository's Quick Setup page, click to copy the remote repository URL.

10. In Terminal, add the URL for the remote repository where your local repository will be pushed. 
Git remote add origin remote repository URL 
Sets the new remote

11. git remote -v 
Verifies the new remote URL

12. Push the changes in your local repository to GitHub. 
git push -u origin master

13. Pushes the changes in your local repository up to the remote repository you specified as the origin