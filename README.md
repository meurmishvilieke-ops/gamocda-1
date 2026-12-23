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
PS C:\Users\4518\Desktop\git exam> ^C
PS C:\Users\4518\Desktop\git exam> git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")
PS C:\Users\4518\Desktop\git exam> git add .
PS C:\Users\4518\Desktop\git exam> git push -u origin master
info: please complete authentication in your browser...
PS C:\Users\4518\Desktop\git exam> ^C
PS C:\Users\4518\Desktop\git exam> git push -u origin master
info: please complete authentication in your browser...
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 20 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 497 bytes | 497.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/meurmishvilieke-ops/gamocda-1.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
PS C:\Users\4518\Desktop\git exam> git push -u origin master
branch 'master' set up to track 'origin/master'.
Everything up-to-date
PS C:\Users\4518\Desktop\git exam> git status
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   README.md

PS C:\Users\4518\Desktop\git exam> git add .
PS C:\Users\4518\Desktop\git exam> git commit -m "edited readme"
[master 3a53f32] edited readme
 Committer: unknown <@schools.emis.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 49 insertions(+)
PS C:\Users\4518\Desktop\git exam> git push                     
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 20 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 952 bytes | 952.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/meurmishvilieke-ops/gamocda-1.git
   ef7d78d..3a53f32  master -> master
PS C:\Users\4518\Desktop\git exam> git log                      
commit 3a53f3294c86ec1852fe0718e975450d06d49a85 (HEAD -> master, origin/master)
Author: unknown <@schools.emis.ge>
Date:   Wed Dec 23 13:41:49 2026 +0400

    edited readme

commit ef7d78dad743abcbe0413d989cab96e96381c67d
Author: unknown <@schools.emis.ge>
Date:   Wed Dec 23 13:23:41 2026 +0400

    added readme and index.html
PS C:\Users\4518\Desktop\git exam> git config --global user.name "Erekle Meurmishvili"
PS C:\Users\4518\Desktop\git exam> git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
PS C:\Users\4518\Desktop\git exam> 