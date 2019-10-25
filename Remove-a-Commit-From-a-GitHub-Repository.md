### Remove a Commit

1.Type the following command into git bash (optional: you can include the hash value of the commit if you want to reset a specific commit).
```r
git reset –soft HEAD^
```
This will reset the repository to a previous state.


2.Type the following git command to show that the repository has been returned to a previous state.
```r
git commit -m “Reverting to the state of the project at commit/commit hash”
```

3.Type the following git command into git bash.
```r
git push origin +name_of_the_branch --force
```

4.Check the GitHub page [here](https://github.com/codonlibrary), finding the relevant repository/branch, to ensure the commit was removed from the commit history.

5.Ensure the author of the commit also follows this step-by-step guide to remove/modify the commit in their clone of the repository.