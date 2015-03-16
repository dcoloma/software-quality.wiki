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

_git status_ is useful to check the status of your changes (whether there are changes and whether they are staged or not).

In our case:

<pre> 
$ git status 
On branch breaking-bad
Changes not staged for commit:
	modified:   us-shows.txt

no changes added to commit
</pre>

is telling us that the file us-shows.txt has some changes but they are not in the "stage" environment.

Another useful command is _git diff_ that shows the differences between the changes you made and the staging area. In other words, the differences that you could tell Git to further add to the index but you still haven’t. You can stage these changes by using git-add. 

<pre>
git diff 
diff --git i/us-shows.txt w/us-shows.txt
index 816a214..5d5b240 100644
--- i/us-shows.txt
+++ w/us-shows.txt
@@ -1 +1,2 @@
 Halt and Catch Fire
+breaking bad
</pre>

Now it's time to add the file to the staging environment. This is done with the $ git add command. You can do it with:

<pre>
$ git add us-shows.txt
</pre>

Now, before commiting the changes, let's have a look at the results of the status and diff commands after invoking git add:

<pre>
$ git status
On branch breaking-bad
Changes to be committed:
modified: us-shows.txt
</pre>

git status is telling us that the file us-shows.txt contains changes that have been staged but not committed yet.

<pre>
$ git diff
$
</pre>

As all our changes are now in the staging area, the output of git diff is empty. However, we can set an option (--cached) in the git diff command to look for differences not between your working tree and the staging environment but between the staging environment and the latest commit:

<pre>
$ git diff --cached
diff --git c/us-shows.txt i/us-shows.txt
index 816a214..5d5b240 100644
--- c/us-shows.txt
+++ i/us-shows.txt
@@ -1 +1,2 @@
Halt and Catch Fire
+breaking bad
</pre>

Now, it's time to commit the changes so they are added to the repository from the staging environment. After doing this it adds your changes to the history of your repository and assigns a commit name (hash) to it.

<pre>
$ git commit -m “Added Breaking Bad”
</pre>

The last thing you want to do is sending these changes to the origin GitHub repo. y

<pre>
$ git push -u origin breaking-bad
</pre>

By this command you push your changes to the origin remote and as the -u option is specified, the local branch will track the changes in the remote one. 

### Creating the Pull Request

In your browser, go to your remote. Close to your branch indicator, there is a green button that allows you to "Compare, review and create pull request". Following the instructions is quite simple to send a Pull Request from your origin breaking-bad branch to the upstream master branch.

Once you have created the Pull Request you depend on the owner of the upstream branch to be merged.

## Addressing Review Comments

Ideally, the owner of the upstream branch likes your changes and merges them. But in most of the cases, he might want you to change something. E.g. Imagine he not only likes "Breaking Bad" but "The Sopranos" too so he asks you to change that (he can do it via the Github comments)

If that is the case, implement those changes in the development branch you created for doing the PR. E.g.

<pre>
$ echo "The Sopranos" >> us-shows.txt
</pre>

Add the changes to the staging environment by "git add"

<pre>
    $ git add us-shows.txt
</pre>

Commit the changes by using

<pre>
    $ git commit -m "Added The Sopranos"
</pre>

OPTIONAL: If you want to show just a single commit in your Pull Request you can squash all the pending commits in a single one by using:

<pre>
$ git rebase -i upstream/master
</pre>

This will open a text editor in which you can select some commits to be squashed (into another one). This is useful to keep a single commit for a specific change, independently of the changes that were implemented after the review.

The last thing we need to do is pushing the changes so that the PR is updated

<pre>
$ git push -f
</pre>

## Addressing Conflicts

Imagine the owner of the upstream repo want to merge your changes, but it's not possible because some other changes have been applied to his repo that conflicts with yours (for instance, he has replaced all the content in the us-shows.txt file with a new show Sylicon Valley). In that case, GitHub does not let you merge the PR automaticaly and some actions are required via the command line tool. In that case you need to follow these steps:

1. Download the latest from upstream

<pre>
$ git fetch upstream
</pre>

Merge it into your master branch:

<pre>
$ git merge upstream/master
</pre>

Merge upstream master into your development branch:

<pre>
$ git checkout breaking-bad
$ git merge master
</pre>

This last command will lead to conflicts as master upstream branch was conflicting with your Pull Request as the file us-shows.txt has conflicts. If we open it we will see it shows the conflicts:

<pre>
  1 <<<<<<< HEAD
  2 Halt and Catch Fire
  3 breaking bad
  4 Los Sopranos
  5 =======
  6 Sylicon Valley
  7 >>>>>>> master
</pre>

In this case there are different ways to solve the conflicts

1. Via the git mergetool

<pre>
$ git mergetool
</pre>

2. By solving the conflicts manually and telling git they are solved.

Let's fix the conflicts and leave the file as:

<pre>
1 Sylicon Valley
2 breaking bad
3 The Sopranos
</pre>

Even after doing these changes, Git still believes there are conflicts unsolved:

<pre>
$ git status
On branch breaking-bad
Your branch is up-to-date with 'origin/breaking-bad'.
You have unmerged paths.

Unmerged paths:
	both modified:   us-shows.txt

no changes added to commit
</pre>

We need to execute git add to let Git we have solved the conflict:

<pre>
$ git add us-shows.txt 
</pre>

Git status now realizes the conflict is solved:

<pre>
$ git status 
On branch breaking-bad
Your branch is up-to-date with 'origin/breaking-bad'.
All conflicts fixed but you are still merging.

Changes to be committed:
	modified:   us-shows.txt
</pre>

The last thing is just commiting and pushing:

<pre>
$ git commit -m "Solved conflicts after sylicon valley was added"
Recorded resolution for 'us-shows.txt'.
[breaking-bad 7de4cb5] Solved conflict
$ git push origin 
</pre>

