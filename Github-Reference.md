###  How to know if latest commit to master has been pushed to the remote?

There are a variety of ways:

git status

If the output is:

On branch master nothing to commit, working directory clean

Then you have pushed the current commit.

You can also navigate to the repo on Github and go to the code tab and search for your commit. The output post successful commit should give you a number for your commit

![Image of commit number from terminal](https://github.com/Barnato/SQL/blob/master/Screen%20Shot%202018-01-15%20at%2010.53.48%20PM.png)

You can use this number 609d03f (see above screen shot) to search for your changes and then compare the two branches

![Image of commit number](https://github.com/Barnato/SQL/blob/master/Screen%20Shot%202018-01-15%20at%2010.55.19%20PM.png)

You can see the differences indicated by the different colours and formatting

![Image of commit](https://github.com/Barnato/SQL/blob/master/Screen%20Shot%202018-01-15%20at%2010.33.19%20PM.png)