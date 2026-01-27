
# Git Project

This repository contains a Git learning project.

All exercises are organized inside the `work/` directory.

## Install git

to install git open terminal and run this commands :

    sudo apt install git 

check if git installed 

    git --version

## Configuration

Set username and email  : 

```bash
	git config --global user.name "name" 
	git config --global user.email "email"
```

check config :

    git config --list

## Initialized a new Git repository

### `Git Init`

A `.git` directory was created to store all version control information.

check status 

```bash
git status

On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	hello.sh

nothing added to commit but untracked files present (use "git add" to track)
```

modify the file [hello.sh](http://hello.sh) :

```bash
#!/bin/bash

echo "Hello, $1"i
```

stage & commit  :

```bash
git add hello.sh
git commit -m "initial commit : hello world script" 
```

modify the file [hello.sh](http://hello.sh) :

```bash
#!/bin/bash

# Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```

## separate commits

Create **multiple commits from the same file** by staging only specific changes.

    `git add -p hello.sh` 

prompted :

    Stage this hunk [y,n,q,a,d,e,?]?

but there is a problem when I choose `s` 

```bash
Sorry, cannot split this hunk
```

so I decided to split it manual with `e` 

- commit the third line :

```bash
@@ -1,3 +1,5 @@
 #!/bin/bash
 
+# Default is "World"
```

save & exit

then commit 

    git commit -m "commit the third line"

same thing for the rest of line (line 4 & 5)

## Git History & Logs

shows full commit history with hashes, author, date, and message :

    git log

provides a compact, one-line-per-commit view :

    git log --oneline

filters to show the last two commits :

    git log -2 

shows commits made in the last 5 minutes :

    git log --since="5 minutes ago"

gives a customized, audit-friendly log format :

    git log --pretty=format:"* %h %ad | %s (%d) [%an]" --date=short

## check it out

Find the first commit :

    git log --oneline --reverse

Restore working tree to that snapshot :

    git checkout fa7eb94 hello.sh

Restore Second Recent Snapshot :

    git checkout HEAD~1 hello.sh

returns the file to the latest version in the main branch without using specific commit hashes :

    git checkout main hello.sh

## Tags

tags the current version :

    git tag v1

tags the previous version :

    git tag v1-beta HEAD~1

Display a list of all tags present in the repository :

    git tag

Navigating Tagged Versions:

Move back and forth between the two tagged versions, `v1` and `v1-beta`  

    git checkout v1` & `git checkout v1-beta

## **Changed your mind?**

**Staging and Cleaning**:

Introduce unwanted changes to the file, stage them, then clean the staging area to discard the changes .

    git add hello.sh

    git stash

**Committing and Reverting**:

Add the following unwanted changes again, stage the file, commit the changes, then revert them back to their original state.

```bash
git add hello.sh 
git commit -m "add unwanted commit"
git reset 3ebe18e 
git stash
```

**Tagging and Removing Commits**:

Tag the latest commit with `oops`, then remove commits made after the `v1` version. Ensure that the `HEAD` points to `v1`.

```bash
git add hello.sh 
git comit -m "add another unwanted commit"
git tag oops
git reset v1 
git stash
```

**Displaying Logs with Deleted Commits**:

Show the logs with the deleted commits displayed, particularly focusing on the commit tagged `oops`.

    git show oops

or

    git reflog 

**Cleaning Unreferenced Commits**:

Ensure that unreferenced commits are deleted from the history, meaning there should be no logs for these deleted commits.

    git reflog expire --expire=now --all

**Author Information**:

 update the file to include the email without making a new commit, but include the change in the last commit.

```bash
git add hello.sh
git commit --amend --no-edit
```

## Move it

**Moving hello.sh**:

Using Git commands, move the program `hello.sh` into a `lib/` directory, and then commit the move.

```bash
mkdir lib
git add lib/hello.sh
git mv hello.sh lib/hello.sh
git commit -m "move hello.sh to lib"
```

Create a `Makefile` in the root directory of the repository with the provided content and commit it to the repository.

```bash
touch Makefile
git add Makefile
git commit -m "create Makefile"
```

**Exploring `.git/` Directory**:

Navigate to the `.git/` directory in your project and examine its contents.You will have to explain the purpose of each subdirectory, including `objects/`, `config`, `refs`, and `HEAD` in the audit.

### `.git/`

The `.git` directory is the core of a Git repository. It contains all the metadata and object data that Git uses to manage version control. 

- **objects/ :**

The `objects` directory is Git’s object database. It stores all content tracked by Git as immutable objects identified by hashes. These objects include blobs (file contents), trees (directory structures), and commits (snapshots of the project). Every version of every file ever committed exists here
- **HEAD :**

The `HEAD` file indicates the current position in the repository’s history. It usually points to a branch reference, which in turn points to the latest commit of that branch.
- **refs**/ :

The `refs` directory contains references, which are named pointers to commits. Branches and tags are stored here. For example, `refs/heads/main` points to the latest commit on the `main` branch, while `refs/tags/v1` points to the commit tagged as `v1`.
- **config** :

The `config` file stores repository-specific configuration settings. This includes information about remotes, branch tracking, and local Git options. These settings only apply to the current repository.
- **index :**

The `index`, also called the staging area, is an intermediate area between the working directory and the repository history. It records which changes will be included in the next commit. When you run `git add`, files are written to the index.
- **logs**/ :

The `logs` directory records changes to references such as HEAD and branches. It keeps a history of where HEAD and branches have pointed over time. This data allows Git to recover commits using commands like `git reflog`.
- **hooks/ :** 

The `hooks` directory contains optional scripts that Git can execute at specific points in its workflow, such as before committing or after merging. These scripts can be used to enforce rules or automate tasks.

**Latest Object Hash**:

 Find the latest object hash within the `.git/objects/` directory using Git commands 

    git rev-parse HEAD

 print the type of this object using Git commands.

    git cat-file -t f7ba6d

 print the content of this object using Git commands.

    git cat-file -p f7ba6d

this command prints :

```bash
The tree hash (snapshot of the project)
The parent commit 
The author and committer
The commit message
```

**Dumping Directory Tree**:

Use Git commands to dump the directory tree referenced by this commit.

```bash
git cat-file -p f7ba6d (commit hash)
git cat-file -p f451b9 (tree hash)
```

Dump the contents of the `lib/` directory and the `hello.sh` file using Git commands.

```bash
git cat-file -p a8d1ae (lib hash)
git cat-file -p b9b74e (hello.sh hash)
```

## **Branching**

**Create and Switch to New Branch :**

Create a local branch named `greet` and switch to it.

    git checkout -b greet

In the `lib` directory, create a new file named `greeter.sh` and add the provided code to it. 

    touch lib/greeter.sh

[greeter.sh](http://greeter.sh) content :

```bash
#!/bin/bash

Greeter() {
    who="$1"
    echo "Hello, $who"
}
```

[hello.sh](http://hello.sh) content :

```bash
#!/bin/bash

source lib/greeter.sh

name="$1"
if [ -z "$name" ]; then
    name="World"
fi

Greeter "$name"
```

makefile content  :

```bash
# Ensure it runs the updated lib/hello.sh file
TARGET="lib/hello.sh"

run:
	bash ${TARGET}
```

then i switched to the main branch :

    git checkout main

after comparing the content of the files in the branch main and greet , i noticed that what i committed in the greet branch is not present in the main branch .

Generate a `README.md` file for the project with the provided content. Commit this file.

    touch README.md 

Draw a commit tree diagram illustrating the diverging changes between all branches to demonstrate the branch history.

    git log --all --graph --online

output :

```bash
* d692ed3 (HEAD -> main) add readme file
| * 4bc931e (greet) modify the makefile content
| * 8cec71c change hello.sh content
| * 372eeff creat lib/greeter.sh and add content
|/  
* f7ba6d0 creating the makefile
* 476ae70 moving hello.sh to lib
* d018262 add author
| * 16eecb6 (refs/stash) WIP on main: 3ebe18e adding commit for line 4 & 5
|/| 

| * 742bdff index on main: 3ebe18e adding commit for line 4 & 5
|/  
* 3ebe18e (tag: v1) adding commit for line 4 & 5
* d1b9aa3 (tag: v1-beta) commit the third line
* fa7eb94 initial commit : hello world script
```

explanation : 

```bash

*** :
→ A commit 

| :
→ History continues on the same branch

| * :
→ A different branch’s commits

/ or \ :
→ Branch divergence or convergence

Top of the graph :
→ Most recent commits

Bottom of the graph :
→ Oldest commits 

Shared commits : 
→ Common history between branches

Commits under greet 
→ Changes only in the greet branch

(refs/stash) :
→ Temporary commits created by git stash**
```

## **Conflicts, merging and rebasing**

**Merge Main into Greet Branch**:

Start by merging the changes from the `main` branch into the `greet` branch.

Switch to `main` branch and make the changes below to the `hello.sh` file, save and commit the changes.

```bash
git add hello.sh 
git commit -m "make hello.sh interactive"
```

**Merging Main into Greet Branch (Conflict)**:

Attempt to merge the `main` branch into `greet`. Bingooo! There you have it, a `conflict`.

    git merge main

output :

```bash
CONFLICT (content): Merge conflict in hello.sh
Automatic merge failed; fix conflicts and then commit the result.
```

the [hello.sh](http://hello.sh) content :

```bash
#!/bin/bash
<<<<<<< HEAD
name=${1:-"World"}
echo "Hello, $name"
=======
echo "What's your name"
read my_name
echo "Hello, $my_name"
>>>>>>> main
```

explanation : 

- `<<<<<<< HEAD` → current branch (`greet`)
- `=======` → separator
- `>>>>>>> main` → incoming changes from `main`

Resolve the conflict (manually or using graphical merge tools), accept changes from `main` branch, then commit the conflict resolution.

[hello.sh](http://hello.sh) after accepting changes from main branch : 

```bash
#!/bin/bash

echo "What's your name"
read my_name

echo "Hello, $my_name"
```

**Rebasing Greet Branch**:

Go back to the point before the initial merge between `main` and `greet`.

    git reset HEAD~1

Rebase the `greet` branch on top of the latest changes in the `main` branch.

    git rebase main

output :

```bash
Auto-merging lib/hello.sh
CONFLICT (content): Merge conflict in lib/hello.sh
error: could not apply 8cec71c... change hello.sh content
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
Could not apply 8cec71c... change hello.sh content
```

solve the conflict then contunie the rebase :

    git add hello.sh

    git rebase --continue

output :

```bash
dropping 4834ad7232f297218bc187ac8b180bbf9ff9f316 fixed conflict -- patch contents already upstream
Successfully rebased and updated refs/heads/greet.
```

**Merging Greet into Main**:

Merge the changes from the `greet` branch into the `main` branch.

    git merge greet

output :

```bash
Updating ed16c96..465e493
Fast-forward
 Makefile       | 1 +
 lib/greeter.sh | 7 +++++++
 2 files changed, 8 insertions(+)
 create mode 100644 lib/greeter.sh
```

**Understanding Fast-Forwarding and Differences**:

Explain fast-forwarding and the difference between merging and rebasing.

- **Fast-Forward** :
Fast-forward happens when Git can move a branch pointer forward without creating a new commit. There is **no divergence** between branches.
before :

```bash
A---B---C   (main)
         \
          D---E   (greet)
```

     after :

```bash
A---B---C---D---E   (main, greet)
```

- **Merge**:
    
    Merge combines two branches and keeps their full history. Creates a merge ****commit if branches diverged.
    
    before :
    

```bash
A---B---C   (main)
     \
      D---E   (greet)
```

      after :

```bash
A---B---C---------F   (main)
     \             /
      D---E-------   (greet)
```

- **Rebase** : 
Rebase moves your commits on top of another branch. Rewrite commit history and make history linear .
before :

```bash
A---B---C   (main)
         \
          D---E   (greet)
```

     after : 

```bash
A---B---C---D'---E'
```

## **Local and remote repositories :**

• In the `work/` directory, make a clone of the repository `hello` as `cloned_hello`. (Do not use `copy` command)

    git clone hello cloned_hello

Show the logs for the cloned repository.

```bash
465e493 (HEAD -> main, origin/main, origin/greet, origin/HEAD) modify the makefile content
2aca937 creat lib/greeter.sh and add content
ed16c96 make hello.sh interactive
d692ed3 add readme file
f7ba6d0 creating the makefile
476ae70 moving hello.sh to lib
d018262 add author
3ebe18e (tag: v1) adding commit for line 4 & 5
d1b9aa3 (tag: v1-beta) commit the third line
fa7eb94 initial commit : hello world script
(END)
```

Display the name of the remote repository and provide more information about it.

    git remote -v 

List all remote and local branches in the `cloned_hello` repository.

    git branch -a

Inside the cloned repository (`cloned_hello`), fetch the changes from the remote repository and display the logs. Ensure that commits from the `hello` repository are included in the logs.

    git fetch 

Merge the changes from the remote `main` branch into the local `main` branch.

    git merge origin/main

Add a local branch named `greet` tracking the remote `origin/greet` branch.

    git checkout -b greet origin/greet

Add a `remote` to your Git repository and push the `main` and `greet` branches to the `remote`.

```bash
git remote add github https://github.com/Karima-Hanani/git.git
git push github main greet 
git push github --tags
```

**"What is the single git command equivalent to what you did before to bring changes from remote to local `main` branch?"**

```bash
git pull does two things at once:

	- git fetch (gets changes from the remote)

	- git merge (merges them into your current branch, e.g. main)
```

## **Bare repositories**

**What is a bare repository and why is it needed?**

A **bare repository** is a Git repository that contains **only Git history and metadata**, without a working directory (no checked-out files).

It usually ends with `.git`.

### Why it’s needed

- It is used as a **shared central repository**
- Multiple developers can **push and pull safely**
- No risk of modifying working files on the server

Create a bare repository named `hello.git` from the existing `hello` repository.

    git clone --bare hello hello.git 

Add the bare `hello.git` repository as a remote to the original repository `hello`.

    git remote add bare ../hello.git