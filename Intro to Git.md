# Version Control Systems

Version Control Systems (VCSs) are used to track all changes made to a project and maintain a history of these changes. It is also possible to maintain multiple different versions of the same project at the same time. VCSs can be considered a type of archive in which metadata can be stored along with a copy of the data itself. This is useful for maintaining projects as it often indicates who made what changes and at what time.

There are multiple different Version Control Systems which can be used, but the most relevant and the most widely used VCS is Git.

# Git

Git was initially created by Linus Torvalds to maintain the Linux kernel. This means that it can easily manage large projects, and has been created with speed and efficiency at its forefront. Git is also free and open sourced, making it an extremely popular Version Control System.

Git works with **Repositories** (repos) which store the entire history and all versions of a project. The history of a project is stored as a list of **Commits**. A commit is the information regarding updates to any files in the project. This includes information about the author, a timestamp of when the commit was created and the data that was changed. Each commit has a unique identifier in the form of a hexadecimal hash. A project or repo can have multiple different versions of the same project which are called **Branches**. Each branch has its own list of commits. Commits are also usually organised according to the timestamp in a timeline fashion. An example of a Git history can be seen below:

![An image of a flow chart depicting an example Git history](Images/Git/Git%20History%20Flowchart.jpg "An example Git history")

Git is a distributed VCS. This means that it can handle both local repositories and a centralised repository. Local repositories are workspace specific, whereas the centralised repository contains the base data for all of the local repositories. It is also possible to have a local repository without it being connected to a centralised one. Each team member can work independently on their own local/personal repository, but they all stem from the same centralised repository.

There is a strict hierarchy of changes regarding Git repositories:

1. Remote
2. Local
3. Branch
4. Workspace

Remote Repository: <br>
There is usually one remote repository which contains all of the commits for a project. This remote repository is often hosted on a cloud service such as GitHub. This is especially useful when working on a project in a team setting. This can also be referred to as the origin.

Local Repository: <br>
There is usually one local repository per team member. The local repository does not need to be synced to the remote repository and can have different changes or commits to the remote repository. This repository can be either behind (less commits) or in front of (more commits) the remote.

Branch: <br>
There can be many branches in a local repository. These branches can also be synced with the remote repository. There is always at least one branch in a repository. The branch that contains all of the functioning code is usually called the main branch or the master branch. This is usually the first branch created in the repository. Supplemental branches usually contain code that is experimental such as features that are to be implemented.

Workspace: <br>
There is only one workspace per local repository. The workspace is the collection of files that the user currently has access to. These may include uncommitted changes that have not been synced to the current branch or that have not been archived into the local repository yet. These unarchived changes are still working changes. These working changes should contain very little experimental code that will later be committed to the current branch. This includes features like specific functions or methods that are currently being worked on.

Changes in Git are not saved/archived automatically and must be manually added to the repository through Git's commands. This can be done using Git's command line interface (CLI) or using a graphical user interface (GUI). This guide will mainly focus on using Git CLI and Visual Studio Code as a facilitator for Git GUI.

## Installation

### Linux (Ubuntu)

Git should be automatically installed with Linux. Otherwise, it can be installed manually using the following command:

`apt-get install git`

### macOS

There are three main methods of installing Git on macOS as described [here](https://git-scm.com/install/mac "https://git-scm.com/install/mac").

* Homebrew
* MacPorts
* XCode Command Line Tools

#### Homebrew

Install Homebrew from [here](https://brew.sh/ "https://brew.sh/") and then run the following command:

`brew install git`

#### MacPorts

Install MacPorts from [here](https://www.macports.org/ "https://www.macports.org/") and then run the following command:

`sudo port install git`

#### XCode Command Line Tools

If this is already installed, then Git has already been installed as it is included with this package. Regardless, to manually install the [XCode Command Line Tools](https://developer.apple.com/xcode/resources/ "https://developer.apple.com/xcode/resources/"), the following command can be run:

`xcode-select --install`

### Windows

The latest Git installer (and other Git downloads for Windows) can be found on the Git website: [here](https://git-scm.com/install/windows "https://git-scm.com/install/windows"). To install Git for Windows, follow the instructions in the installer.

## How to Use Git

As discussed previously, Git tracks changes made to files and file systems and maintains a history of these changes. The changes must be manually committed to the local repository to be stored. The files would otherwise remain in an unsynced state in the current workspace / working directory. Before any changes can be saved, however, the Git repository must first be initialised.

### Initialisation

To initialise a local repository, the following command should be used:

`git init`

This creates a Git repository in the current directory. The file structure after running this command resembles the following:

```
.
└── .git
```

To create a directory in the current directory and create a Git repository in that newly created directory, the following command can be used:

`git init {Repository Name}`

where `{Repository Name}` is replaced with the intended name of the new repository. This creates the following file structure:

```
.
└── Repository Name
    └── .git
```

In either case, a folder with the name `.git` is created. This directory contains all of the internal data that Git uses to maintain this repository. This includes all of the commits and branches for this local repository.

A new repository can also be created by cloning from an existing repository. This allows for the creation of a local copy of a remote repository. To do this, the following command can be used:

`git clone {path}`

where `{path}` is the path to the repository that you want to clone. This can either be a url to a remote repository or a local path (either absolute or relative) to a folder containing a `.git` directory.

### Configuration

Before committing changes to a repository, recall that Git stores information about the author of each commit. This information is completely unknown and must first be set before changes can be committed. To store this information, Git has a global configuration file and a local configuration file. The global configuration file dictates the config for all repositories created, whereas the local config files dictate the config for only the current repository. Please note that the local config file takes precedent over the global config file.

Git requires the name and the email of the author to be defined before changes can be committed. These do not have to be real names and emails for individual projects, but should be identifiable for projects completed in groups.

To change the author name, the following command is used:

`git config user.name "{Name}"`

where `{Name}` is replaced with the actual name (or username) that will be logged for each commit.

To change the author email address, the following command is used:

`git config user.email "{Email}"`

where `{Email}` is replaced with the actual email address that will be logged for each commit.

It is also important to note that either field can be queried at any time by simply omitting the name or email fields.

The above commands set the configuration values for the current local repository. If one intends to set the configuration values globally for all repositories, one must simply add the `--global` flag like so:

`git config --global user.name "{Name}"`

To see the current Git configuration, the following command can be used:

`git config -l`

Similarly, the global Git configuration can be displayed by adding the `--global` flag as seen below:

`git config --global -l`

### Staging Your Changes

After having added some files or having made some changes to your working directory, Git can recognise which files and which lines in these files have been modified. Git shows these changes relative to the latest commit in the current branch. To be able to view these changes, the following command can be used:

`git status`

This command shows all staged changes, all unstaged changes, tracked files and untracked files. This essentially describes the current state of your working directory compared to the latest commit in the current branch.

In Git, before committing your changes to the repository, the changes must first be staged. This is a way to notify Git which changes in which files you want to commit to the repository. This allows for completed code to be committed later and to keep the experimental code in your working directory. To stage a file for commit, the following command is used:

`git add {file}`

where `{file}` is the name of the file that you want to stage and commit to the repository.

To remove a file from the staged area, the following command can be used:

`git restore --staged {file}`

where `{file}` is the name of the file that you want to remove from the staged area. This will move the file to the unstaged area meaning it will not be committed to the repository when the commit command is run. The restore command can also be used to reset a file to the same version as the latest commit in the current branch. This command is the same as above, but without the `--staged` flag.

### Committing Your Changes

Once a file or multiple files have been staged, these changes can be committed to the local repository. Every commit within Git requires a commit message which should be a brief description of the changes in the commit itself. To commit all of the staged changes, the following command can be run:

`git commit -m "{message}"`

where `{message}` is a brief description of the changes made to the repository in this commit. This commits all of the staged changes and leaves the unstaged changes alone.

✔️ A good commit message:

`git commit -m "Implemented foo function to complete bar."`

❌ A bad commit message:

`git commit -m "Another commit"`

The changes that have been committed are now stored in the repository as part of the history. The changes are now stored in the current branch. To verify that the staged changes have been committed, the `git status` command can be run. There should no longer be any changes to be committed, only untracked files and changes not staged for commit. To truly verify that the changes have been committed, the following command can be run:

`git log`

This shows a history of all the commits on the current branch. An example of this output log can be found below:

![An example image of the git log function output](Images/Git/Example%20Git%20Log.PNG "An example image of the git log function output")

This output log shows the commit SHA256 hash of the contents which is the identifier, the author name and email, the date the changes were committed and the commit message. Depending on the Git repository, additional information may be displayed. For example, in the above image tags (more on that later) are displayed in the history.

Regarding the commit identifier, it is important to note that when referring to the specific commit it is sufficient to state only the first few characters of the identifier. For example, to see the difference between two different commits the following command can be used:

`git diff {commit1} {commit2}`

where `{commit1}` and `{commit2}` are the SHA256 commit hash identifiers. Referring to the above image, the command `git diff 42cb98 9b4ca4` has the same functionality as using the full commit hash ids. To see the difference between the latest commit and the current working directory, the command can be used without any commit hashes like so: `git diff`.

> [!NOTE]
> Untracked files will not appear in `git diff`.

### Removing Files

When you remove a file from the current working directory, the file is not removed from the repository itself (assuming that file has already been committed). There are a couple of ways of removing a file from a repository:

1. Removing the file manually and then staging the deletion
2. Using Git's remove command to remove the file and automatically stage the file.

For the first method, the file must be deleted and then the following command can be run:

`git add {name}`

where `{name}` is the name of the file that was deleted. This stages the deletion event.

For the second method, the following command can be run:

`git rm {name}`

where `{name}` is the name of the file to delete. This removes the file from the current working directory and also stages the deletion event.

Once the deletion has been staged, it is a matter of committing the change for the file to be removed from the repository. This does not remove the file from the history, and can still be seen in earlier commits.

### Branching

When committing changes, the changes are always committed to the current branch. It is also possible to change between branches and hence different commit histories. Branches are used to continue development while maintaining a working version of the software. This working version is usually in the main branch. A new branch should be created for every new significant addition to the codebase or, in the case for multiple developers working at the same time, a new branch should be created for each project that the developers are working on. This allows for each developer to work independently of each other and ensure that merging is seamless. To create a branch from the current commit, the following command is run:

`git branch {name}`

where `{name}` is the name of the branch to create. To be able to view all of the current branches, the same command can be run without the `{name}` parameter like so: `git branch`. The branch with an asterisk next to it and written in green is the current branch.

If you change your mind about the name of the branch and wish to rename the branch so that it better reflects the changes made on it, the following command can be used:

`git branch -m {old} {new}`

where `{old}` is name of the branch to rename and `{new}` is the new name of the branch.

Now that a new branch has been created, development must start on the new branch. This means that the current working directory must be changed to the new branch. To do this, one must 'checkout' the new branch like so:

`git checkout {name}`

where `{name}` is the name of the branch to checkout. It is also possible to checkout any commit in the case that branching must occur from a commit earlier in the history. To do this, the `{name}` parameter can be replaced by the full commit hash or an abbreviated version.

Now that the new branch has been checked out, the current `HEAD` is the new branch. This means that the current working directory is on the new branch. When switching back to the main branch, the `HEAD` will be on the main branch.

Changes can be made on this branch without the affecting the main branch. This allows for experimental development while maintaining a functional main branch. Staging and committing on the new branch is the same as on the main branch.

### Merging

After having committed many changes to a new branch and having completed the task that the branch was created for, the branch should be merged back to the main branch. This is the equivalent of 'updating' the main branch with the new and working code. The merge will insert the commit history from the point of branching to the latest commit into the main branch, therefore all of the commit history on the branch will be preserved. To merge a branch into the current branch, the following command can be used:

`git merge {name}`

where `{name}` is the name of the branch to merge from. To merge into any branch, the branch that you want to merge into must first be checked out. For example, to merge the commits in foo-branch to the main branch, one must checkout the main branch first, then merge:

```
git checkout main
git merge foo-branch
```

This will merge foo-branch -> main.

Git will attempt to automatically merge the respective files. Sometimes this will not work and will eventuate in merge conflicts. These merge conflicts will need to be resolved manually. Merge conflicts happen most commonly when the same lines in a file have been changed to two different things.

In the event of a merge conflict, Git will mention which file(s) are conflicting. An example of the output can be found below:

![Example Merge Conflict](Images/Git/Example%20Git%20Merge%20Conflict.PNG "Example Merge Conflict")

As seen above, the file "file.txt" has some merge conflicts. This prevents the merge from occurring. When the merge is prevented, the files that have no merge conflicts have been staged for a commit, whereas the files with merge conflicts are kept in the unstaged pool. To fix the merge conflict, you must open the file manually and select which lines of code you would like to keep. Alternatively, additional changes can be made to the file at this point. Once the file contents have been rectified, the file should be staged and the changes can be committed. Below is an example of the merge conflict inside the affected file.

![Example Merge Conflict in File](Images/Git/Example%20Git%20File%20Merge%20Conflict.PNG "Example Merge Conflict in File")

The top section,

> <<<<<<< HEAD <br>
> This is a not awesome text file <br>
> \=\=\=\=\=\=\=

indicates that this is the current state of the file on the current branch that has been checked out (this is the branch you are merging to). This is evident by the indication of "HEAD".

The bottom section,

> \=\=\=\=\=\=\= <br>
> This is a very awesome text file!!!!!! <br>
> \>\>\>\>\>\>\> b2

indicates that this is the current state of the file on the branch "b2". This is the branch you are merging from. This is evident as it states that this section is from the branch "b2".

The sections in between the indicators (the actual text) are the lines that have been modified at the same time. To resolve the merge conflict, one of three strategies can be employed:

1. Remove the section from the HEAD branch entirely.
2. Remove the section from the incoming branch (b2) entirely.
3. Rewrite the entire section so that it agrees with both options.

Regardless of which option is chosen, the indicators must be removed for the file to be useful again. This means removing the "<<<<<<< HEAD", "=======" and ">>>>>>> b2" parts from the file, leaving the file with only one line (for strategies 1 and 2).

As mentioned earlier, after the merge conflicts have been resolved, the file can be staged with the others and all of the changes can be committed. 

> [!NOTE]
> It is customary to include the head and incoming branch names in the commit message for a merge.

To visualise the merge, the log command can be used with some additional flags like so:

`git log --branches --graph`

This allows for branch visualisation. The graph demonstrates the path of each commit, and each branch is labelled in brackets on its latest commit. 

> [!NOTE]
> Some branches may not appear if they do not have unique commits.

Once a branch has exceeded its usefulness or reached the end of its lifetime (ie. the feature has been completed and successfully merged into the main branch), the branch should be deleted so that an excessive number of branches do not accumulate over time. Before deleting a branch, however, the branch should be tagged to keep an archive of the point at which the branch was merged (more information on tagging in the following section). Good practice is to use a tag name of the following structure:

`git tag archive/{branch_name} {branch_name}`

where `{branch_name}` is the name of the branch you want to tag.

After having tagged the commit, the branch can finally be deleted using the following command:

`git branch -d {name}`

where `{name}` is the name of the branch you want to delete.

> [!WARNING]
> Only delete a branch <ins>AFTER</ins> it has been merged into the main branch.
> See advanced functionality for tips on recovering a deleted branch.

### Tagging

Tagging is important for marking specific commits as important. The commit hash is not very readable for understanding what happens at specific points in the history. The commit messages can aid in understanding each commit, but tagging allows for further readability in marking special points in the commit history.

When deleting branches, tagging is used to mark the commits of a branch so that a record exists regarding which branch the commits came from. This allows for easier access to previous commits from previous branches as it is much easier to search for a tag with a known name than to search for a commit with an unknown hash. This is more so for book keeping purposes.

Tagging can also be used to identify specific versions of the project. For example, it can be used to identify commit relating to the 1.0 release of a project. This simply allows for easier viewing of the commit when searching through the commit logs.

To add a tag to a specific commit, the following command can be used:

`git tag {name} {hash}`

where `{name}` is the name of the tag and `{hash}` is either the full or abbreviated version of the commit hash.

Similarly, it is also possible to provide a description of the created tag. This is done the same way as creating a message on a commit. The command can be found below:

`git tag {name} {hash} -m "{message}"`

where `{name}` is the name of the tag, `{hash}` is either the full or abbreviated version of the commit hash, and `{message}` is the message or description of the tag.

> [!TIP]
> A branch name can be used instead of the `{hash}` argument to specify the latest commit on that branch.
> It is also possible to specify a tag name instead of the `{hash}` argument so that the newly created tag is created on the same commit as the specified tag.

A tag may only represent a single commit. That is to say that there cannot be multiple commits with the same tag. It is possible, however, for a single commit to have multiple different tags.

To view all of the current tags, the following command can be used:

`git tag -l`

Similarly, the `--list` flag can be replaced with the `-l` flag to achieve the same effect.

To delete a tag, the `-d` flag or `--delete` flag can be added to the command like so:

`git tag -d {name}`

where `{name}` is the name of the tag to delete.

To see the commit that relates to a specific tag, the following command can be used:

`git show {name}`

where `{name}` is the name of the tag. This shows the commit hash, the author, date and commit message, and a summary of the changes made on that commit.

### Stashing

Stashing can be an extremely useful feature as it allows you to store your current working directory in a temporary "commit" called a stash. When checking out a commit or a different branch, the working tree must be clean before the switch can occur. This means that there must not be any unsaved changes to tracked files in your working directory otherwise a checkout will override those changes. As a safety precaution, Git forbids checking out the branch or commit until the tracked changes have been saved or committed. Committing the current changes, however, may not be optimal as your working directory may still have experimental code that is incomplete. Thus, a stash can be created to store those changes until you check back into the current branch, where the changes can be resumed.

To create a stash of the changes on the current branch the following command can be used:

`git stash -m "{message}"`

where `{message}` is a brief description of what the stash contains, or any information regarding the stash. This command saves all of the tracked changes into the stash.

> [!IMPORTANT]
> The above command does not stash untracked files. Stashing untracked files is not needed for switching branches, but this may be desired in specific situations.
> If stashing untracked files along with tracked files is desired, the `-u` flag can be added to the command as seen below:

`git stash -m "{message}" -u`

> [!NOTE]
> The `-m {message}` flag is an optional flag and can be omitted. If the flag is omitted, Git will automatically assign a temporary message to the stash.

All the stashes in a current repository can be viewed by using the following command:

`git stash list`

This provides a list of the stashes, the stash IDs and the stash messages. An example list of stashes can be found below:

![Example Git Stash List Annotated](Images/Git/Example%20Git%20Stash%20List%20-%20Annotated.PNG "Example Git Stash List Annotated")

The latest stash is always found on top of the others and always has a stash ID of 0.

After having created a stash, the stashed changes can be reapplied to the current working directory. There are two main commands that allow for this to happen, the `apply` command and the `pop` command. The `apply` command is shown below:

`git stash apply {id}`

where `{id}` is the ID of a specific stash. This is an optional argument and, when omitted, will apply the latest stash - ie. the stash with the ID of 0.

When applying the stash, the changes that have been saved in the stash are moved to the current working directory. The stash is also kept in the list of stashes. This is useful in case you want to maintain a backup of the stash for the purpose of reverting back to it later.

Similarly, stashes can be popped like so:

`git stash pop {id}`

where `{id}` is the ID of a specific stash. This is an optional argument and, when omitted, will pop the latest stash - ie. the stash with the ID of 0.

Popping a stash has a similar effect to applying a stash in that it places the stashed changes into the working directory, but popping a stash will also delete the stash from the list of stashes. This means that it will no longer be accessible.

> [!NOTE]
> When applying and popping stashes, it is not necessary to be on the same branch as the one that the stash was created on. Thus, stashes are independent of the branch or commit. This may cause conflicts if the current commit has modified the same code as the stash.

After some time, even if stashed have been applied instead of popped, some stashed may need to be deleted without wanting the changes applied to the current working directory. To delete stashes, the following command can be used:

`git stash drop {id}`

where `{id}` is the ID of a specific stash. This is an optional argument and, when omitted, will drop the latest stash - ie. the stash with the ID of 0.

### Remote Repositories

Up to now the focus has been on local repositories. This is the same repository that holds your current working directory. However, for Git to be useful for team projects, repositories and the contents within them must be shared with other team members so that each team member is working on the same codebase. To do this efficiently, Git allows for remote repositories to store the commits separate to the local repositories. More often than not, these remote repositories will be hosted on a cloud service so that they can be accessed anywhere as opposed to only locally. One of the most common cloud services for remote repository hosting is GitHub. This section, however, will focus on using remote repositories in Git which are not cloud hosted, but still locally hosted.

> [!NOTE]
> Git allows for having multiple remote repositories at any given time, however only one of these repositories is the default repository. This section will focus on having only one remote repository as this is the most common situation.

Since the local repositories and remote repositories are separate, there must exist a way to synchronise the changes between the two repositories. Git allows for separate commands to control downstream synchronisation (copying from the remote) and upstream synchronisation (writing to the remote). To properly understand these commands, some new terminology must be introduced:

Upstream: <br>
The remote origin of all the changes. This is separate to the current local repository. All of the local repository changes are based on the upstream changes (ie. the changes in the remote repository). This term is often used when referring to branches. The upstream branch is the same branch on the remote repository.

Downstream: <br>
The local source of all the changes. These are the current changes worked on in the working directory and any commits not uploaded to the remote repository. The remote repository is updated according to the local repository. This term is often used when referring to branches. The downstream branch is the same branch, but on the local repository.

Fetching: <br>
Fetching involves downloading changes from the remote repository into the local repository, but keeping it separate from the current local history. This allows for retrieving remote updates that can be reviewed before these updates are merged into the local repository. This does not affect the current working directory.

Pulling: <br>
Pulling from a remote repository is similar to fetching in that it updates the local repository with the changes from the remote repository, but pulling goes a step further and merges the fetched changes into the current working directory.

Pushing: <br>
Pushing to a remote repository is the opposite of pulling or fetching in that any commits in the local repository will be sent to the remote repository to update the remote repository.

Before fetching, pulling or pushing to a remote repository, Git must first be aware that the remote repository exists. To notify Git of a remote repository, the remote repository must be added to the current repository via the following command:

`git remote add {name} {path}`

where `{name}` is a name to give the remote repository when referring to it in this local repository and `{path}` is the path to the remote repository. The `{path}` can be either a link to a cloud stored repository or a path (either relative or absolute) to a locally stored repository.

> [!TIP]
> The name of the default remote repository is usually called the origin. This would then make the above command look more like: `git remote add origin {path}`.

Once the remote repository has been added, changes can be fetched from this repository using the following command:

`git fetch {name}`

where `{name}` is the name of the remote repository to fetch from. If this is omitted, Git will default to fetching from the default remote repository (usually the origin). The branch, or specific commit, can also be specified like so: `git fetch {name} {branch}`. An example of the output can be seen below:

![Example Git Fetch Output](Images/Git/Example%20Git%20Fetch%20-%20Annotated.PNG "Example Git Fetch Output")

In the above example, the remote repository is called "local" instead of "origin" as it is fetched from a local path, rather than a remote url. The path is also shown in the image as the remote is a local repository at the relative path of "../TemporaryRemoteGit".

To view all fetched branches, the following command can be run:

`git branch -r`

These fetched branches can be checked out like any other branch. Similarly, in the above image the latest commit hash can also be checked out. To integrate the remote changes into the local repository, the changes must be merged into the current repository. This is done by switching to the respective branch in your local repository and running the merge command. An example of this command can be: `git merge origin/main`. This merges the `main` branch from the `origin` remote into the current branch.

For simplicity, the above can be condensed into a single command - the pull command. This both fetches and merges the changes into the current repository.

> [!NOTE]
> Unlike the fetch command, however, the pull command can lead to merge conflicts which will need to be resolved.

To pull from a remote repository the following command can be used:

`git pull {name}`

where `{name}` is the name of the remote repository to pull from. If this is omitted, Git will default to pulling from the default remote repository (usually the origin). The branch or specific commit can also be specified like so: `git pull {name} {branch}`, where `{branch}` is the name of the branch to pull.

The changes are copied from the remote repository and then merged into the current local repository, updating the local repository.

> [!NOTE]
> Pulling from a remote repository requires that the current working directory is clean. This means that there are no uncommitted changes in the working directory. If you must pull from the remote without first committing your changes, a stash should be used to temporarily store the changes.

Pulling and fetching from a repository updates the local repository with the remote changes, but to be able to cohesively work in a team on the same repository, any changes done on a local repository should be pushed to the remote repository, updating the commits in the upstream branch. To do this, the following command can be used:

`git push {name}`

where `{name}` is the name of the remote repository to push to. If this is omitted, Git will default to pushing to the default remote repository (usually the origin). The branch or specific commit can also be specified like so: `git push {name} {branch}`, where `{branch}` is the name of the branch to push.

To remove a remote repository, the following command can be used:

`git remote remove {name}`

where `{name}` is the name of the remote repository (usually origin).

## Best Practices

<!-- NOTE: The coloured text within the headers for the Do and Don't sections have been manually converted to bold unicode
characters. This is to demonstrate a bold effect in LaTeX as GitHub does not correctly render LaTeX bold commands. 
This is the same as any alerts within a spoiler as GitHub cannot render alerts within spoilers.
-->

> ### ✔️ $\space\color{green}\text{𝐃𝐨:}$
> <ul>
> <li>Commit one distinct change at a time</li>
> <li>Use brief and descriptive commit messages</li>
> <li>Make a new branch for every new feature</li>
> <li>Push and pull regularly</li>
> <li>Tag important commits</li>
> <li>Merge branches when fully complete</li>
> <li>Make a new commit to fix an error</li>
> <li>Clone a repository and use remote repositories to share changes</li>
> </ul>

> ### ❌ $\space\color{red}\text{𝐃𝐨𝐧'𝐭:}$
> <ul>
> <li>Make too many changes in one commit</li>
> <li>Leave commit messages empty</li>
> <li>Make every change on just the main branch</li>
> <li>Rebase commits</li>
> <li>Share copies of raw repository files</li>
> </ul>

## Advanced Functionality

<details>
  <summary style=><b>Restoring a deleted branch</b></summary>

Use the following command to identify the hash of the commit relating to your branch:

`git reflog --no-abbrev`

Alternatively, the "--no-abbrev" flag can be omitted for improved ease of reading. Find the hash that is at the tip of the deleted branch (ie. the latest commit on that branch).

If the branch was just deleted, the delete message should contain text similar to:

> Deleted branch `{name}` (was `{hash}`).

The `{hash}` value is the hash at the tip of the branch. This only works if you still have the command history of when the branch was deleted.

To recreate the branch, the found commit should be checked out and branched off using the following command:

`git checkout -b {name} {hash}`

where `{name}` is the new name of the branch to create and `{hash}` is the hash of the commit from which to create the branch.

</details>

<br>

<details>
  <summary><b>Restoring a deleted stash</b></summary>

> <img src="Images/Git/important-icon.svg"/>$\space\space\color{#b581ff}\text{𝐈𝐦𝐩𝐨𝐫𝐭𝐚𝐧𝐭}$ <br>
> This is not a guaranteed way of restoring a deleted stash. This method may also only work on Linux. This method is from the Linux manual for the git stash command.

To get a list of stash entries that are no longer accessible, but still in the repository, the following command can be run:

```
git fsck --unreachable |
grep commit | cut -d\  -f3 |
xargs git log --merges --no-walk --grep=WIP
```

> <img src="Images/Git/important-icon.svg"/>$\space\space\color{#b581ff}\text{𝐈𝐦𝐩𝐨𝐫𝐭𝐚𝐧𝐭}$ <br>
> If the stash had a custom message, it will not be found by this command. To find a deleted stash with a custom message, the name of the branch that the stash was created on will be required.
> Once the branch name is known, replace the `--grep=WIP` flag in the xargs command with `--grep={name}`, where `{name}` is the name of the branch.
> For example, to find any deleted stashes on the `main` branch, the flag should be replaced with `--grep=main`.
> If all else fails, it should also be possible to find all deleted stashes by removing the `--grep=WIP` flag entirely. This may, however, also show unwanted stashes so the output may require some filtering or trawling to find the correct stash.

If an entry was found, it may be possible to recover its changes. By checking out the commit hash found, it may be possible to retrieve all of the changes by checking out the found commit hash. This should retrieve all staged changes and only the unstaged changes on tracked files.

If the stash contained untracked files, these may be recoverable by checking out the latest commit hash in the `Merge` field. Below the commit hash found by the above command, there exists a field called `Merge`. The latest commit hash (rightmost) in that list should contain any unstaged and untracked files that were stashed.

</details>

<br>

<details>
  <summary><b>Dealing with multiple remotes</b></summary>

Often, a single remote repository is sufficient for any Git project, however, it is possible to add multiple remote repositories to Git. This can be useful for dealing with a fork of a repository alongside the actual repository or for dealing with mutliple repositories which port the same code to different platforms.

To add another remote repository, the same command as adding the initial remote repository can be used. Ensure that the new remote repository name is different to the current remote repository name.

To view all of the current remote repositories, the `-v` flag can be added to the `git remote` command like so:

`git remote -v`

This shows the fetch and push urls/paths for every remote. It is possible for the push and fetch urls/paths to be different for the same remote. To change the urls/paths for each remote the following command can be used:

`git remote set-url {name} [--push] {path}`

where `{name}` is the name of the remote to change, `[--push]` is an optional flag that determines whether the fetch or push url/path is set. If `--push` is included in the command, the push url/path will be set, else, if the `--push` flag is omitted, the fetch url/path will be set.

Pushing, pulling and fetching follow the same commands as before, but the remote must be specified, otherwise the pushing, pulling or fetching will occur from the default remote.

With multiple remotes, additional branches can be added to the local repository, each with a different ref. This can be done when creating the branch, or after the branch has been created.
When creating the branch, the following command can be used:

`git branch {name} {remote}/{upstream}`

To do this after the branch has been created, the following command can be used:

`git branch -u {remote}/{upstream} {name}`

where `{name}` is the name of the branch to create, `{remote}` is the name of the remote from which to place the upstream from, and `{upstream}` is the name of the branch in the `{remote}` from which to push/pull from. This will be the upstream of the newly created branch.
</details>

<br>

<details>
  <summary><b>Reconciling divergent branches</b></summary>

Divergent branches occur when pulling from an upstream branch that has been modified in a way dissimilar to the history on the current branch. This often occurs when one team member pushes a change (or series of changes) onto one branch while another team member already has different local commits on the same branch. Pulling from the upstream branch conflicts with the local changes and so these divergent branches must be reconciled. As Git cannot decide how to reconcile these branches, the user must manually select a method to incorporate the upstream changes with the local changes. The message below is displayed when attempting to reconcile these changes for the first time (assuming no global preference exists):

![An image of the information printed when trying to pull from a divergent branch.](Images/Git/Git%20Branch%20Reconcile.PNG "An image of the information printed when trying to pull from a divergent branch.")

As seen above, there are three main reconciliation strategies:

1. Merging
2. Rebasing
3. Fast-forwarding

The merge strategy is the same as merging any two branches together. If any conflicts arise, they must be manually corrected before committing the merge.

The rebase strategy is similar to the merge strategy, however, the rebase strategy does not require an extra 'merge commit' to add the upstream changes to the local repository. This essentially updates the local branch so that any new commits on it appear to occur after (or based on) the commits pulled from the upstream branch.

The fast-forwarding strategy allows Git to pull the commits from the remote and onto the local repository as long as there are no merge conflicts. This means that when there is no divergence (the HEAD can directly reach the current commit), the HEAD is updated to be the latest commit.

As seen above, to select one of these reconciliation strategies, a specific key must be set in the config, or a specific flag must be used when pulling.

The following table demonstrates the commands or flags needed for each strategy:

| Strategy        | Command                        | Flag          |
| :-------------- | :----------------------------- | :------------ |
| Merging         | `git config pull.rebase false` | `--no-rebase` |
| Rebasing        | `git config pull.rebase true`  | `--rebase`    |
| Fast-forwarding | `git config pull.ff only`      | `--ff-only`   |

</details>

<br>

<details>
  <summary><b>Using .gitignore</b></summary>

There may sometimes exist some files within the current working directory that should not be committed to the repository. These can be build files that would otherwise clutter the repository, log files or debug files that are for local testing, or any files with secrets/personal information that should not be committed to the repository. Instead of manually dealing with these files by never staging them and stashing these files on every checkout, Git provides a much easier and convenient way of ensuring these files are not committed or added to the repository.

To omit files or directories from a commit, a .gitignore file must first be created. This file should be in the root directory of the repository (the same directory that contains the .git directory). Within this file, simple patterns can be specified to omit files according to their paths or names.

For example, a .gitignore file that would omit all files called "foo" and all directories called "bar/" would look like:

```
foo
bar/
```

This can become more advanced when using wildcard characters like "*" or "?" to match generic path names. The asterisk matches a file/directory regardless of the name, whereas the question mark only matches one character that can be anything. Much like regex, a range of characters can be specified by using square brackets like so: [A-Za-z]. To match all directories or all files, a "\*\*" can be used before or after a pattern. For example, "\*\*/foo" matches the foo file in any directory above it (same as using only "foo"). The "bar/\*\*" pattern matches all of the files/directories inside the bar/ directory. Similarly, using "foo/\*\*/bar" matches all bar regardless of how many directories are between foo and bar.

To better illustrate the possibilities with a .gitignore file, assume a current file structure similar to that below:

```
./
├── dir1/
│   ├── file1.txt
│   ├── file2.txt
│   ├── file3.txt
│   └── file4.exe
├── dir2/
│   ├── dir4/
│   │   ├── dir5/
│   │   │   ├── file5.txt
│   │   │   └── file6.log
│   │   ├── file5.txt
│   │   └── file6.exe
│   ├── dir6/
│   │   └── dir7/
│   │       └── dir5/
│   │           └── file7.log
│   ├── file7.obj
│   ├── file8.obj
│   └── data
├── dir3/
│   └── dir4/
│       ├── dir5/
│       │   └── file8.log
│       ├── file9.txt
│       └── file1.txt
└── data/
    └── file10.log
```

To exclude all .log files, a .gitignore file may look like:

```
*.log
```

or like:

```
**/*.log
```

<br>

To exclude all the files in dir1, a .gitignore file may look like:

```
dir1/
```

or like:

```
dir1/**
```

<br>

To exclude all files that begin with "file", a .gitignore file may look like:

```
file*
```

Whereas, to exclude all files that begin with file and are .txt files, a .gitignore file may look like:

```
file*.txt
```

<br>

To match a directory with an unknown path, but a known common root, the following may be used in a .gitignore file:

```
dir2/**/dir5/
```

This will match the directories `./dir2/dir4/dir5` and `./dir2/dir6/dir7/dir5/`, but not `./dir3/dir4/dir5/`. This matches `dir5/` as long as it comes after `dir2/`, but `dir5/` does not necessarily have to be a direct child of `dir2/`. 

<br>

> <img src="Images/Git/note-icon.svg"/>$\space\space\color{#4493f8}\text{𝐍𝐨𝐭𝐞}$ <br>
> There exists a difference between using `name/` and `name` in a .gitignore file.
> For example, a .gitignore file that looks like:
> 
> ```
> data
> ```
> 
> will match all the files in the `./data/` directory and it will also match the file at `./dir2/data`,
> whereas a .gitignore file that looks like:
>
> ```
> data/
> ```
>
> will only match the `./data/` directory (and the files in it), but this won't match the file at `./dir2/data` which will not be omitted. 

</details>

## Exercise

This section will allow you to use the commands above to create and manage a simple Git repository. It would be useful to attempt each part before verifying with the solution. Be aware that there may exist multiple methods to complete the task and that the provided solution is primarily an example answer.

### 1. Create a Repository

For this task, a new repository should be created called `Git-Workshop`.

<details>
  <summary>Click to Reveal the Answer</summary>
  
  ```
  git init "Git-Workshop"
  ```

</details>

### 2. Configure Repository Details

For this task, the username and the email of the committer should be configured. These details should be specific to this repository and should represent you as the committer in case someone needs to contact you.

<details>
  <summary>Click to Reveal the Answer</summary>
  
  ```
  git config user.name "Your Name"
  git config user.email "Your-Email@domain.com"
  ```

</details>

### 3. Create an Initial Commit

The initial commit for a repository should be very small, and usually only adds the skeleton structure of the repository. For this example a README.md file will be added.

Create a file called README.md and a short description about what this repository is going to be about. After that, stage the file and commit it to the repository, providing a useful commit message.

<details>
  <summary>Click to Reveal the Answer</summary>

  ```
  README.md

  This is a repository that will serve as a learning tool to understand how to use Git commands properly.
  ```

  <br>

  ```
  git add README.md
  git commit -m "Initial Commit - Added README"
  ```

</details>

### 4. Rename main branch

By default Git will create the main branch under the name `master`. This can be configured in the global (or local) Git config file by using the command:

`git config --global init.defaultBranch main`

We will be using the `main` branch as the main branch as opposed to the `master` branch. First check your current branch name. Assuming the config key has not been configured, the active branch name after the commit should be `master`. Rename this to `main`. Verify afterwards that the branch has been properly renamed.

<details>
  <summary>Click to Reveal the Answer</summary>

  ```
  git branch
  ```

  This reveals that the current branch is the `master` branch:

  ![An image showing that the current branch is the master branch](Images/Git/Git%20Exercise%204-CurrBranch.PNG "An image showing that the current branch is the master branch")

  To rename this branch, the following command was run:

  ```
  git branch -m master main
  ```

  Then, verifying that the branch was correctly renamed the following command was run:

  ```
  git branch
  ```

  which yielded the following output:

  ![An image showing that the master branch was renamed to main](Images/Git/Git%20Exercise%204-MainBranch.PNG "An image showing that the master branch was renamed to main")

</details>

### 5. Create a new branch

When adding experimental features, a new branch should be created to ensure that any changes done on this branch do not affect changes done on other branches by other developers.

Create a new branch called `hello-world` and checkout this branch after creation. Verify that you are on the `hello-world` branch after you have checked out the new branch.

<details>
  <summary>Click to Reveal the Answer</summary>

  ```
  git branch hello-world
  git checkout hello-world
  
  git branch
  ```

  After having run `git branch` to verify that the hello-world branch has been successfully checked out, the following should be the output:

  ![An image showing that the current branch is the hello-world branch](Images/Git/Git%20Exercise%205-NewBranch.PNG "An image showing that the current branch is the hello-world branch")

  If the asterisk is not next to `hello-world` then the branch was not successfully checked out.

</details>

### 6. Adding Some Code

Now that a new branch has been created to house the experimental code, it is time to actually begin implementing the experimental code.

To begin, create a simple hello world program in C, then commit the source file to the repository.

<details>
  <summary>Click to Reveal the Answer</summary>

  ```C
  HelloWorld.c
  
  #include <stdio.h>

  int main()
  {
    printf("Hello World!");

    return 0;
  }
  ```

  Then the commands run to commit this file to the repository are:

  ```
  git add HelloWorld.c
  git commit -m "Added HelloWorld.c to print Hello World!"
  ```

</details>

### 7. Testing the code

Once some code has been written and committed to the branch, it is important to test the code and ensure that it works. Before running the program, the code must first be compiled. A makefile should be created for easier compilation in the future.

Create a makefile, compile the program, and then run it. If the output is correct, commit the makefile to the repository.

<details>
  <summary>Click to Reveal the Answer</summary>

  ```make
  makefile
  
  CC= gcc
  CFLAGS= -Wall -g
  OBJ= HelloWorld.o
  EXEC= main

  $(EXEC): $(OBJ)
    $(CC) $(OBJ) -o $(EXEC)

  HelloWorld.o: HelloWorld.c
    $(CC) $(CFLAGS) HelloWorld.c -c

  clean:
    rm -rf $(OBJ)
  ```

  To compile and run the program, simply use the following commands:
  
  ```
  make
  ./main
  ```

  Then to commit this file to the repository run:

  ```
  git add makefile
  git commit -m "Added makefile to compile HelloWorld.c"
  ```

</details>

### 8. Adding More Code

Your project has become a victim of scope creep and the higher-ups want you to add an image of a world after the hello world message is printed. This image (in the form of ascii characters) can be general and exchanged later, so your code must include functions to read this text from a file and print that text to the terminal.

The world 'image' is 21x10 (cols x rows excluding newlines) and can be found below:

```
        _____        
    ,-:` \;',`'-,    
  .'-;_,;  ':-;_,'.  
 /;   '/    ,  _`.-\ 
| '`. (`     /` ` \`|
|:.  `\`-.   \_   / |
|     (   `,  .`\ ;'|
 \     | .'     `-'/ 
  `.   ;/        .'  
jgs `'-._____.       
```

ASCII Art taken from the [ASCII Art Archive](https://www.asciiart.eu/art/6443c9c58b43a8a3) and created by Joan G. Stark.

For simplicity, it can be assumed that all further images are going to be of the same size.

Create a new file to hold the 'image', and a source and header file for the functions to read the data from the 'image' file. For example, three files should be created: art.txt, file.c and file.h.

Once the file IO functions have been created, update HelloWorld.c to print out the 'image' after writing "Hello World!" Ensure to update the makefile also and test the code.

Commit all changes throughout the entire process.

<details>
  <summary>Click to Reveal the Answer</summary>

  ```
  art.txt

          _____        
      ,-:` \;',`'-,    
    .'-;_,;  ':-;_,'.  
   /;   '/    ,  _`.-\ 
  | '`. (`     /` ` \`|
  |:.  `\`-.   \_   / |
  |     (   `,  .`\ ;'|
   \     | .'     `-'/ 
    `.   ;/        .'  
  jgs `'-._____.       
  ```

  Once art.txt has been added, commit it to the repository before doing anything else.

  ```
  git add art.txt
  git commit -m "Added world image file to print"
  ```

  Now, begin writing the file.c and file.h files.

  ```C
  file.h

  #ifndef __INC_FILE_H
  #define __INC_FILE_H

  #include <stdlib.h>
  #include <stdio.h>

  #define NCOLS 22  // 22 Columns because of new line character
  #define NROWS 10

  #ifdef __cplusplus
  extern "C"
  {
  #endif

  char ** readFile(FILE * file, int rows, int columns);
  void freeContents(char ** contents, int rows);

  #ifdef __cplusplus
  }
  #endif

  #endif
  ```

  ```C
  file.c

  #include "file.h"

  char ** readFile(FILE * file, int rows, int columns)
  {
    char ** charArr = (char **) malloc(rows * sizeof(char *));

    for (int i = 0; i < rows; i++)
    { 
      // + 1 Character to ensure string always has \0 at the end
      charArr[i] = (char *) calloc(columns + 1, sizeof(char));
    }

    for (int i = 0; i < rows; i++)
    {
      for (int j = 0; j < columns; j++)
      {
        char c = fgetc(file);
        
        if (c != EOF)
        {
          charArr[i][j] = c;
        }
      }
    }

    return charArr;
  }

  void freeContents(char ** contents, int rows)
  {
    for (int i = 0; i < rows; i++)
    {
      free(contents[i]);
      contents[i] = NULL;
    }

    free(contents);
    contents = NULL;
  }
  ```

  Test that the file reading code works as intended and that there are no memory leaks or errors. Once the code has been verified to be working, commit the files to the repository.

  ```
  git add file.h file.c
  git commit -m "Added readFile and freeContents for reading contents from a file"
  ```

  Now, update the HelloWorld.c file to print out the correct 'image' after the "Hello World!" statement.

  ```C
  HelloWorld.c

  #include <stdio.h>
  #include <stdlib.h>

  #include "file.h"

  int main()
  {
    printf("Hello World!\n");

    FILE * file = fopen("art.txt", "r");

    if (file != NULL)
    {
      char ** contents = readFile(file, NROWS, NCOLS);

      for (int i = 0; i < NROWS; i++)
      {
        printf("%s", contents[i]);
      }

      printf("\n");

      freeContents(contents, NROWS);

      fclose(file);
    }

    return 0;
  }
  ```

  To be able to test the entire program and verify that it works correctly, the makefile must first be updated to correctly compile everything.

  ```make
  makefile
  
  CC= gcc
  CFLAGS= -Wall -g
  OBJ= HelloWorld.o file.o
  EXEC= main

  $(EXEC): $(OBJ)
    $(CC) $(OBJ) -o $(EXEC)

  HelloWorld.o: HelloWorld.c
    $(CC) $(CFLAGS) HelloWorld.c -c

  file.o: file.c file.h
    $(CC) $(CFLAGS) file.c -c

  clean:
    rm -rf $(OBJ)
  ```

  Compile the program and test it to ensure that the intended output is printed and that no memory leaks have occurred. Once the program has been verified to work, commit the HelloWorld.c changes and then the makefile changes.

  ```
  git add HelloWorld.c
  git commit -m "Updated HelloWorld.c to print world image after Hello World!"
  ```

  ```
  git add makefile
  git commit -m "Updated makefile to include file.c linkage"
  ```

</details>

### 9. Adding a .gitignore File

Now that the project has grown, multiple build files have accumulated in the repository. These build files should be excluded from the git repository as anyone can create these files by building the source code. It is also good practice to include detailed steps on how to compile / build the source code in the documentation. To ensure that the build files are not accidentally committed to the repository, a .gitignore file should be created to exclude these files.

Create a .gitignore file to exclude all of the object files (.o) and the main program executable. After the file has been created, commit the .gitignore file to the repository.

If you have already committed some of the object files or the program executable, remove the files from the repository. This can either be done before or after the .gitignore file has been committed.

<details>
  <summary>Click to Reveal the .gitignore File Contents</summary>

  ```
  .gitignore

  *.o
  main
  ```

  Assuming that no object files have already been committed, verify that the .gitignore works by running `git status`. After verifying that the object files no longer show up in `git status`, commit the .gitignore file.

  ```
  git add .gitignore
  git commit -m "Added .gitignore to ignore build files"
  ```

</details>

<br>

<details>
  <summary>Click to Reveal the Object File Removal Commands</summary>

  ```
  git rm *.o main
  git commit -m "Removed object files and executable"
  ```

</details>

### 10. Merging into main

Now that the code for the hello-world branch has been completed, the hello-world branch has outlived its use. The code should now be merged into the main branch.

Merge the hello-world branch into the main branch and delete the hello-world branch. Don't forget to tag the branch to maintain a record of the branch merge point.

<details>
  <summary>Click to Reveal the Answer</summary>

  <br>

  First, checkout the main branch, if not already checked out.

  ```
  git checkout main
  ```

  Then, merge the branch into main.

  ```
  git merge hello-world
  ```

  Now, add a tag to the hello-world branch or merge commit.

  ```
  git tag archive/hello-world hello-world -m "Fully implemented hello world functionality on the hello-world branch"
  ```

  After the branch has been merged and tagged, the branch is now safe to remove.

  ```
  git branch -d hello-world
  ```

</details>

### 11. Adding a Remote Repository

Adding a remote repository is essential in collaborative work, but can also be useful in backing up local repositories. More often than not, the remote repository will be hosted on GitHub or a different cloud service. The remote repository will serve as a centralised repository which will contain the main source code of the project.

Add a remote repository from GitHub. The url for the remote repository should be: `https://github.com/PerthAerospaceStudentTeam/Git-Workshop.git`.

<details>
  <summary>Click to Reveal the Answer</summary>

  ```
  git remote add origin https://github.com/PerthAerospaceStudentTeam/Git-Workshop.git
  ```

</details>

### 12. Fetching from a Remote Repository

Sometimes, it is useful to fetch from a remote repository to check what changes have been made upstream. This can be preferred over simply pulling from the upstream as it allows for full control over when the merge actually occurs.

Fetch the upstream changes from the remote repository and then check for any differences between the upstream main and the local main.

<details>
  <summary>Click to Reveal the Answer</summary>

  ```
  git fetch
  ```

  This fetches the origin branches and puts them into the current repository. These branches are not merged into the local branches however, and are instead placed into a separate storage location. This is usually indicated when using `git fetch`.

  ![An example output of git fetch](Images/Git/Git%20Exercise%2012-Fetching.PNG "An example output of git fetch")

  For example, the above image shows that the main branch and the file-operations branches were fetched and changed to the origin/main branch and origin/file-operations branch respectively.

  To check the differences between the current main branch and the upstream main branch, the `git diff` command can be used. However, assuming that the `main` executable file is still in the current working directory, Git may have returned an error stating that the term "main" is ambiguous as it refers to both the local branch and the file in the current working directory. There are a few different ways of fixing this issue, some of which are shown below:

  Use the hash instead of the branch name:
  
  ```
  git diff 01cf261d origin/main
  ```

  or, assuming that the current HEAD is on the main branch, use HEAD instead:

  ```
  git diff HEAD origin/main
  ```

  or, use `..` between the branch names to signify to Git that both specified names are revisions and not files.

  ```
  git diff main..origin/main
  ```

</details>

<!-- This needs to be redone. The remote should be pulled from the beginning somehow allowing for a common first commit. Either that, or don't worry about remotes in this walkthrough. Similarly, it should also be redone to use merging not rebasing -->

### 13. Pulling from a Remote Repository

Now that the the changes from the remote repository have been fetched and verified, we can safely merge the commits into the local repository. This can either be done by using the merge command to merge from origin/main into the current main, or it can be done by pulling from the remote. Pulling from the remote also fetches the references, so usually there is no need to fetch then pull, but for completeness we have covered both.

Pull the commits from the origin and resolve any merge conflicts that might arise.

> ![NOTE]
> Usually, the merge strategy would be employed, however, the rebase strategy should be used here as the repositories do not share a common root commit.

<details>
  <summary>Click to Reveal the Answer</summary>

  <br>

  First, the strategy for which the merge will occur must be specified. This is due to the evident difference in code in the local repository and that for the remote where both change the same files. For now we will set rebasing as the default reconciliation strategy for divergent branches. This is as the two repositories do not share a common commit, so they cannot be merged using `git merge`.

  ```
  git config pull.rebase true
  ```

  Now, pull from the origin:

  ```
  git pull origin main
  ```

  There should have been some warnings indicating that a merge conflict has occurred. Resolve this conflict by entering each file manually and deleting the added symbols. To see which files have been affected, the status command can be used:

  ```
  git status
  ```

  Once all of the merge conflicts have been resolved, stage the affected files and then run:

  ```
  git rebase --continue
  ```

</details>