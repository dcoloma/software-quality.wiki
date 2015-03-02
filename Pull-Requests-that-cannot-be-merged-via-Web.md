When a pull request cannot be merged via the command tool is because there are some conflicts Github does not know how to solve automatically. In that case you need to follow these steps:

Download the latest master version:

$ git fetch upstream

Merge it into your master branch:

$ git checkout master
$ git merge upstream/master

Merge upstream master into your development branch:

$ git checkout <your-development-branch>
$ git merge master

This last command will lead to conflicts...

In this case there are different ways to solve the conflicts

1/ Via the $ git mergetool
2/ By solving the conflicts manually and telling git they are solved by using "$ git add" later on

The last thing is just commiting and pushing:

$ git commit -m "a meaningful commit message for the conflict solving"
$ git push origin <your-development-branch>