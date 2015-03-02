If your pull request has received some review comments and you want to address them, it's quite simple:

1. Modify your files according to the review comments in your development branch.
2. Add the files changed by using 
<pre>
$ git add changed-files
</pre>
3. Commit the changes by using 
<pre>
$ git commit -m "commit message"
</pre>
4. OPTIONAL: If you want to show just a single commit in your Pull Request you can squash all the pending commits in a single one by using:
<pre>
$ git rebase -i upstream/master
</pre>

This will open a text editor in which you can select some commits to be squashed (into another one)

5. Push the changes so that the PR is updated
<pre>
$ git push -f
</pre>