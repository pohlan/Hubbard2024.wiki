# Part A: Setup

### SSH key

There are lots of tutorials on how to do that, e.g. [this one.](https://www.warp.dev/terminus/git-clone-ssh)

### Clone the repository

```
$ git clone git@github.com:pohlan/Hubbard2024.git
```

# Part B: How to commit, push and PR

***

### Create your own branch

```
$ git checkout -b amy_num_modelling
```

(This creates a branch and checks it out at the same time.)


Then push your local branch to remote:

```
$ git push --set-upstream origin amy_num_modelling
```

Always work on your own branch so the main branch stays clean. When it's time to share your code with others, or if you have reached a milestone, you can create a pull request.

### Commit and push

Create a file within your local Hubbard2024 repository and work on it.
At least once at the end of the day, commit changes:

Checking the status is always a good idea to check what changes are going into the commit
```
$ git status
```

Then, if changes are clean and as intended, stage changes (necessary only if a new file was created):

```
$ git add -A  # stage everything
$ git add myfile1.py # stage only one file
```

Finally, commit with a short descriptive comment:

```
$ git commit -am "added feature xy"
```

I would recommend pushing every time after a commit, this also serves as a backup.

```
$ git push
```

(This might ask you for a password.)

### Create a pull request

When it's time for a PR, go to the main github page of the repository --> branches --> `amy_num_modelling` --> compare & pull request. You can add some comments, use tags or request a review by someone.

### Merge into main

Either directly on github:

main repo page --> Pull requests tab --> PR xy --> Merge button

or locally:

```
$ git pull
$ git checkout main
$ git merge amy_num_modelling
$ git push                     # closes the PR automatically
```

**If something goes wrong, google is your friend!**


# Tutorial

[This](https://learngitbranching.js.org/) tutorial might help visualize the commit tree.

