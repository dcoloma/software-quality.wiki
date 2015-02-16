# Creating a PR
This is the workflow that is typical to contribute to the upstream repository:

### Updating your working copy

Firstly we need to download the content of the upstream

```
$ git fetch upstream
```

Then let's switch to the branch we would like to work with:

```
$ git checkout gh-pages
```

Now, it's to merge the content of upstream into our local branch:

```
$ git merge upstream/gh-pages
```

### Updating your GH Repo

Once we are totally updated we need to create a local branch to use 

```
$ git checkout -b yourbranchname
```

You can now modify the file(s) you wan to.

Once you have done with all the changes you need to add the file to the stage environment:

```
$ git add -A
```

... and finally commit it to your Github fork:

```
$ git commit -m “blahblahblah”
$ git push -u origin yourbranchname
```
### Creating a Pull Request

You can go directly to the commit in GH and select the option "Create a Pull Request"