# Pre-requisite

Download and install Git in your machine. Downloas are available at: http://git-scm.com/downloads

# Creating your fork in GitHub

* First you need to create a GitHub account as described in https://www.youtube.com/watch?v=ezxRcdJ8glM
* After that, go to https://github.com/dcoloma/software-quality/ and click on the "Fork" option.
* After doing so, you will have a copy of the repository in your GitHub account, e.g. https://github.com/youraccount/software-quality

# Downloading your fork to your computer

In a terminal window go the location in which you want the fork to be and execute:

`$ git clone https://github.com/youraccount/software-quality`

This will create a folder named "software-quality" in your current working directory. 

Now you can move within the branches of the repository, e.g.

```
$ git checkout master
$ git checkout gh-pages`
```

When you change from one branch to another branch, please bear in mind that you will stay in the same directory in your machine, but the content will be changed to reflect the content of the branch.                 

# Pointing to the original repository

Now you can type git remote -v and press Enter to see the all current configured remote repository for your fork.

```
$ git remote -v
# origin  https://github.com/youraccount/software-quality.git (fetch)
# origin  https://github.com/youraccount/software-quality.git (push)
```

Now it's time to add a new remote for the original repository where your Gh fork was created from.

```
$ git remote add upstream https://github.com/dcoloma/software-quality.git
```

To verify the new upstream repository you've specified for your fork, type git remote -v again. You should see the URL for your fork as origin, and the URL for the original repository as upstream.

```
git remote -v
# origin    https://github.com/youraccount/software-quality.git (fetch)
# origin    https://github.com/youraccount/software-quality.git (push)
# upstream  https://github.com/dcoloma/software-quality.git (fetch)
# upstream  https://github.com/dcoloma/software-quality.git (push)
```
