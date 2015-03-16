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

This is the workflow that is typical to contribute to the upstream repository.

A pull request is a way to tell others (e.g. The owner of the upstream) you have done some changes you would like to be merged in another repository.

The process for doing so is:

1/ create a working branch for your changes in your local clone.

2/ implement your changes and send that branch to your origin (the place in github you cloned - the fork you created in github)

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

## Contributing to the upstream

There is a typical workflow that is used to make contributions to the upstream repository that consists in using Pull Requests.

A pull request is a way to tell others (e.g. The owner of the upstream) you have done some changes you would like to be merged in another repository.

The process for doing so is:

0. Ensure your repository is in-sync with upstream
1. Create a working branch for your changes in your local clone.
2. Implement your changes and send that branch to your origin (the place in github you cloned - the fork you created in github)
3. from the GitHub origin create a pull request to the upstream.

### Ensure your repository is in-sync with upstream

Before creating your working branch, you need to ensure it has the latest changes done in the upstream. Firstly we need to download the content of the upstream.

<pre>
$ git fetch upstream
</pre>

This downloads the content of the upstream. This command does affect your files as it is downloads the content to a hidden folder. As described in git documentation:

> The names of refs that are fetched, together with the object names they point at, are written to .git/FETCH_HEAD. This information may be used by scripts or other git commands.

Now, it's to merge the content of upstream into our local branch:

<pre>
$ git merge upstream/master
</pre>

After this, the master branch of your local working copy will be in sync with the upstream master repository.

### Create your development branch

Once we are totally updated we need to create a local branch to implement our changes.

<pre>
$ git checkout -b breaking-bad
</pre>

Where "breaking-bad" is the arbitrary name assigned to the branch. 

### Updating your GH Repo

You can now modify the file(s) you wan to. For instance let's add breaking bad to file us-shows.txt.

<pre>
$ echo "breaking bad" >> us-shows.txt
</pre>

Once you have done with all the changes you need to add the file to the stage environment, that is the place where all the changes are staged before sending them to the repository.

But before doing it let's play with a couple of useful git commands.

