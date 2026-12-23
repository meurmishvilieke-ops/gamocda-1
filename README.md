PS C:\Users\4518\Desktop\git exam> git init
Initialized empty Git repository in C:/Users/4518/Desktop/git exam/.git/
PS C:\Users\4518\Desktop\git exam> git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
        index.html

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\4518\Desktop\git exam> git add .
PS C:\Users\4518\Desktop\git exam> git commit -m "added readme and index.html"
[master (root-commit) ef7d78d] added readme and index.html
 Committer: unknown <@schools.emis.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 2 files changed, 20 insertions(+)
 create mode 100644 README.md
 create mode 100644 index.html
PS C:\Users\4518\Desktop\git exam> git status 
On branch master
nothing to commit, working tree clean
PS C:\Users\4518\Desktop\git exam> git status 
On branch master
nothing to commit, working tree clean
PS C:\Users\4518\Desktop\git exam> git remote add origin https://github.com/meurmishvilieke-ops/gamocda-1.git
PS C:\Users\4518\Desktop\git exam> git status
On branch master
nothing to commit, working tree clean
PS C:\Users\4518\Desktop\git exam> git branch
* master
PS C:\Users\4518\Desktop\git exam> git add .
PS C:\Users\4518\Desktop\git exam> git status
On branch master
nothing to commit, working tree clean
PS C:\Users\4518\Desktop\git exam> 