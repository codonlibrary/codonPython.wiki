### Checkout a branch using command line 



Once the repository has been cloned to your local machine complete the following steps to navigate the branches.

1. List all the available branches

```r
$ git branch -a
```

All available branches will be listed. You can then use the branch names as a reference to navigate and checkout the desired branch. 

```r
*master

remotes/origin/<feature_branch_1>

remotes/origin/master

remotes/origin/<feature_branch_2>
```

<a href="https://imgbb.com/"><img src="https://i.ibb.co/SxG2LvN/Branches.png" alt="Example of branches" border="0"></a>

2. Checkout the branch that you want to use.

```r
$ git checkout <feature_branch>
```
<a href="https://imgbb.com/"><img src="https://i.ibb.co/VNhZHCs/Checkout.png" alt="Checkout" border="0"></a>

3. You can also create a new branch if required.

```r
$ git checkout -b <new_branch_name>
```

4. Use the following code to confirm you are working on the correct branch.

```r
$ git branch
```