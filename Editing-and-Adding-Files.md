The following instructions show you how to use Git to make any editions to files already in the repository or how to add a new file to the repository. 

1. Checkout or create a new branch using GitBash depending on the type of work you are doing. If you are unsure whether to use an existing branch or create a new one then email codon.library@nhs.net.

_If checking out an existing branch, use the following command to ensure your version of this branch is up to date._

`git pull`

<a href="https://ibb.co/crLKt81"><img src="https://i.ibb.co/sVHpQ12/git-pull.png" alt="git-pull" border="0"></a>

2. Follow instruction 2a or 2b depending on whether you are editing an existing file, or adding a new file.

If **editing** a file:

a) Open the file you wish to edit in your chosen editor e.g. notepad, VS code etc. Edit the file (ensuring any code complies with [`codon` style guides](https://github.com/codonlibrary/codonPython/blob/master/CONTRIBUTING.md)) and then save it.

If **adding a new file**:

b) Copy the file (ensuring any code complies with [`codon` style guides](https://github.com/codonlibrary/codonPython/blob/master/CONTRIBUTING.md)) to wherever you have cloned the repository on your local machine, ensuring the file is in the correct folder.

3. Stage any changes you have made by typing the following into GitBash:

`git add <name_of_file>`

<a href="https://ibb.co/JyWXj14"><img src="https://i.ibb.co/xfKVqk0/git-add.png" alt="git-add" border="0"></a>

4. Commit those changes using the following command. Your `<commit message>` should be concise and descriptive of the changes you have made e.g. added suppression function, fixed typo.

`git commit -m "<commit message>"`

<a href="https://ibb.co/tM2347s"><img src="https://i.ibb.co/Z6gNVn8/Example-commit.png" alt="Example-commit" border="0"></a>

5. Push your changes to your local copy of the repository by typing the following command into GitBash. You may be asked to sign into GitHub at this point.

`git push`

<a href="https://ibb.co/BqtbH59"><img src="https://i.ibb.co/ZWV5Rp0/git-push.png" alt="git-push" border="0"></a>

Any changes you made will now be visible on your clone of the repository on your GitHub account. We suggest only committing changes once you are happy with them, rather than committing an unfinished piece of work several times. In this scenario you should stage several changes (instruction 3), then commit them all once you are happy.  

These changes will still only be visible on your local clone of the repository. You must then request to merge these changes into the `codonPython` repository by submitting a pull request. Instructions on doing this can be found here.

