_The below git commands have taken from an [online cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf). The commands can be entered into GitBash/Command prompt._



### GitClone
```r
$ git clone [URL] 
```
Retrieve an entire repository from GitHub via URL

### GitBasics

```r
$ git branch 
```
List your **branches**. a * will appear next to the currently active branch.

```r
$ git status
```
Check current working branch for untracked files or can be used to check current local branch against remote branch.

```r
$ git checkout {branch_name}
```
Switch to another branch and **check it out** into your working directory.

```r
$ git checkout -b{branch_name}
```
Create a new local branch

```r
$ git checkout -b{branch_name} --track {remote_branch_name}
```
Create a new local branch tracking a remote branch.

```r
$ git pull
```
Fetch and **merge** any commits from the tracking remote branch.

```r
$ git pull origin master
```
Pull latest commits from master branch. **It is highly advised that you pull from the master branch regularly to limit merge conflicts**.

```r
$ git add {path+filename}
```
```r
$ git add .
```
```r
$ git add --patch
```
Add a **ﬁle/s** as it looks now to your next commit (stage).

```r
$ Git commit -m “[descriptive message]"
```
**Commit** your staged content as a new commit snapshot.

```r
$ git push [alias][branch]
```
**Transmit** local branch commits to **remote** repository branch.

<br />
<br />

> This is not an exhaustive document of the most common GitBash commands. If there are any you use frequently that have been missed additions are welcomed.

