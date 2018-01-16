###  How to know if latest commit to master has been pushed to the remote?

There are a variety of ways:

git status

If the output is:

On branch master nothing to commit, working directory clean

Then you have pushed the current commit.

Another way:

1. Review the output of the terminal post successful commit. You should see a number for your commit e.g., master 609d03f 

![Image of commit number from terminal](https://github.com/Barnato/SQL/blob/master/Screen%20Shot%202018-01-15%20at%2010.53.48%20PM.png)

2. Navigate to the repo on Github and go to the code tab and search for your commit. 

You can use the commit number, in this case 609d03f (see above screenshot), to search for your changes and then compare the two branches.

![Image of commit number](https://github.com/Barnato/SQL/blob/master/Screen%20Shot%202018-01-15%20at%2010.55.19%20PM.png)

3. You should see differences between file versions indicated by the different colours and formatting (see screen shot below)

![Image of commit](https://github.com/Barnato/SQL/blob/master/Screen%20Shot%202018-01-15%20at%2010.33.19%20PM.png)