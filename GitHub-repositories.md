# Private repositories

## General strategy
Each private repository should be created as a duplicate of public repository.
See: https://help.github.com/articles/duplicating-a-repository

Lets say the customer is called _jahoda_ then the repository should be called _h2o.jahoda_.

Each private repository contains a master branch and customer branch called _jahoda_.
The master branch contains the mirror of public master branch, customer branch contains customer specific 
code.

## How to pull merge changes from public h2o repository?
1. add read-only remote (read-only because of used URL kind) called _public_
```
git remote add public git://github.com/0xdata/h2o.git
```
To list remotes use ```git remote -v```

2. fetch all changes from _public_ remote
```
git fetch public
```
3. merge incoming changes from public repository into master of customer repository
```
git checkout master
git merge public/master
git push 
```

