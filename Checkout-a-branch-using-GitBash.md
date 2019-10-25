### Checkout a branch using command line 



Once the repository has been cloned to your local machine complete the following steps to navigate the branches.



```r



$ git branch -a



```



1. List all the available branches



```r



*master



remotes/origin/<feature_branch_1>



remotes/origin/master



remotes/origin/<feature_branch_2>



```



All availabe branches will be listed. Using the branch names as a reference to navigate and checkout the desired branch. 



```r



$ git checkout <feature_branch>



```



2. Checkout the branch that you want to use.



```r



$ git checkout -b <feature_branch>



```



3. Can also create a new branch if required.



```r



$ git branch



```



4. To confirm you are working on the correct branch.