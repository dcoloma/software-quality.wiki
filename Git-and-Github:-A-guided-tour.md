## Creating your fork in GitHub

1. First you need to create a GitHub account as described in https://www.youtube.com/watch?v=ezxRcdJ8glM
2. After that, go to https://github.com/usj-qa/tvshows/ and click on the "Fork" option.
3. After doing so, you will have a copy of the repository in your GitHub account, e.g. https://github.com/youraccount/tvshows

## Downloading your fork to your computer

In a terminal window go the location in which you want the fork to be and execute:

<pre>
$ git clone https://github.com/youraccount/tvshows
</pre>

This will create a folder named _"tvshows"_ in your current working directory. Move to that folder:

<pre>
$ cd tvshows
</pre>

You are by default in the master branch of your repo. You can list your branches with:

<pre>
$ git branch -v
</pre>

## Pointing to the original repository (Remotes)

Now you can type _git remote -v_ and press Enter to see the all current configured remote repository for your fork. A remote is a way to let you combine in your clone contributions from other places (remotes).

<pre>
$ git remote -v
# origin  https://github.com/youraccount/tvshows.git (fetch)
# origin  https://github.com/youraccount/tvshows.git (push)
</pre>

Currently there is only one remote, the "origin" remote, that is the remote for the place you clone the repo from. 

Now it's time to add a new remote for the original repository where your Gh fork was created from

<pre>
$ git remote add upstream https://github.com/usj-qa/tvshows.git
</pre>

_NOTE: upstream is just a label, so you can put there the text you want, however upstream is a well-known name._

To verify the new remote added to your repository you've specified for your fork, type git remote -v again. You should see the URL for your fork as origin, and the URL for the original repository as upstream:

<pre>
git remote -v
# origin    https://github.com/youraccount/tvshows.git (fetch)
# origin    https://github.com/youraccount/tvshows.git (push)
# upstream  https://github.com/usj-qa/tvshows.git (fetch)
# upstream  https://github.com/usj-qa/tvshows.git (push)
</pre>

_NOTE: you could have as many remotes as you want, for instance you could have a remote for the repository of a colleague you work clase with._


