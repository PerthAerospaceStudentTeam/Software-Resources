# Introduction to GitHub

This is a reference manual to help introduce readers to GitHub. This guide will cover the basics of what GitHub is, how to use it for a basic project and some basic project management tools included with GitHub.

# Contents

* [GitHub](#github)

    * [GitHub Account](#github-account)

        * [Account Creation](#account-creation)

        * [Two Factor Authentication](#two-factor-authentication)

    * [Repositories](#repositories)

        * [Creating a New Repository](#creating-a-new-repository)

        * [Repository Remote Path](#repository-remote-path)

        * [Creating Personal Access Tokens](#creating-personal-access-tokens)

            * [Fine-grained Tokens](#fine-grained-tokens)

            * [Classic Tokens](#classic-tokens)

        * [Using Personal Access Tokens](#using-personal-access-tokens)

    * [Forks](#forks)

    * [Pull Requests](#pull-requests)

    * [Issues](#issues)

        * [Milestones](#milestones)

    * [Projects](#projects)

        * [Project Views](#project-views)

            * [Table View](#table-view)

            * [Board View](#board-view)

            * [Roadmap View](#roadmap-view)


# GitHub

GitHub is a cloud-based platform which acts as a cloud-hosting service for Git repositories. It is important to note that GitHub is not the same as Git, nor is it interchangeable. GitHub is an online service that allows the user to interact with Git repositories which are hosted and stored remotely on GitHub's servers. As such, most of the concepts covered here assume prior knowledge of Git. 

Whilst GitHub uses most of the same concepts as Git, it has a few added features or improvements that allow for better management of remote repositories. This guide introduces the most important additions to GitHub.

## GitHub Account

As GitHub is a cloud-based service, and since GitHub has permission based repository management, a GitHub account is essential for creating, pushing to, pulling from and managing a private remote repository. It is possible to pull from a public repository without a GitHub account, however, a GitHub account will be required to push to the public repository. The GitHub account will dictate which repositories you have access to and your specific permissions within each repository.

### Account Creation

To create a GitHub account, visit the homepage on the GitHub website at [https://github.com/](https://github.com/ "The GitHub website") and press the "Sign up" button. Then, follow the instructions to create a GitHub account.

### Two Factor Authentication

As of 2024, two factor authentication is required to push code to GitHub. To enable two factor authenitcation for your account, first sign into your account and then navigate to settings. Settings can be accessed by either visiting [https://github.com/settings](https://github.com/settings "The GitHub settings page") or by selecting the icon representing your profile picture in the top right of the dashboard. This is shown below:

![An image showing the process to open settings from the GitHub dashboard](./Images/GitHub/GitHub_Settings.png "An image showing the process to open settings from the GitHub dashboard")

Once the settings page has been opened, select the `Password and authentication` field from the `Access` section. Then select the `Enable two-factor authentication` button. Follow the steps shown to enable two-factor authentication.

> ![IMPORTANT]
> Don't forget to download your two-factor authentication recovery codes and save them somewhere important in the event that you lose access to your 2FA method.
> Also, make sure the 2FA method is correct as you will not be able to remove it afterwards. You will, however, still be able to change it.

## Repositories

To view all repositories, click on the navigation menu (the profile picture in the top right) and select repositories.

![An image showing the process to open the repositories tab from the GitHub dashboard](./Images/GitHub/GitHub_Repositories.png "An image showing the process to open the repositories tab from the GitHub dashboard")

### Creating a New Repository

To create a new repository, go to the repositories section and press the `New` button. From here you can select who will own the repository and have administrative permissions over it, you can provide the repsitory name, description and some other configurations for the repository.

The owner can be specified as something other than yourself if you need to make a repository in the name of an organisation. This will essentially store the repository in the organisation account, but provide you with pull and push access.

The repository name specified should be descriptive and unique for the provided owner. This means that two different owners may have the same repository name, but the same owner may not have two different repositories with the same name.

A short description can be provided to document the purpose of the repository.

The visibility of the repository must be specified. This can either be `Public` or `Private`. A private repository will be visible only to organisation members or yourself, depending on whether the organisation owns it or you do, respectively. For a private repository that you own, only you will be able to see the repository and modify it. A public repository will be visible to the public. Anyone will be able to pull from the repository and view its code, however, only collaborators will be able to modify the repository.

A `README` file can be added to the repository from its creation. This simple README file contains the name of the repository along with the description provided when creating the repository.

A `.gitignore` file can also be added to the repository from its creation. GitHub provides several presets depending on which language will primarily be used. This can be added later if the file structure is unique or not commonly used.

A licence can also be added to the repository. This licence can be chosen from a list of provided open source licences. Many licences ensure that the code remains open sourced by forcing other users of the code to copy the same licence. As such, always check the licence, if applicable, associated to a GitHub repository when copying code from it.

### Repository Remote Path

When adding the GitHub repository as a remote repository within your local Git repository, a path to the remote repository must be specified. The path can either be specified in terms of an SSH path, or a HTTPS url. The path to the GitHub repository you have created can be retrieved from multiple different locations depending on whether you have uploaded or created files within your repository.

If the GitHub repository has been newly created without having any files within it, the path is clearly visible on the front page of the code section. Similarly, the url of the webpage can also be used as a HTTPS path.

![Possible HTTPS links for a new repository](Images/GitHub/GitHub_Repositories_Link_New.PNG "Possible HTTPS links for a new repository")

If the GitHub repository has already been pushed to, the path can be found by selecting the `code` button and copying the path. Similarly, the url of the webpage can also be used as a HTTPS path.

![Possible paths for an existing repository](Images/GitHub/GitHub_Repositories_Link_Existing.PNG "Possible paths for an exsiting repository")

For either case, an SSH path can be chosen instead of a HTTPS url. The SSH path allows for the use of SSH keys for authentication, streamlining GitHub actions. This guide will not cover SSH keys, however, for more info, the [following](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account "https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account") guide can be useful.

### Creating Personal Access Tokens

When interacting with a GitHub repository via command line, except for pulling from a public repository, an authentication will be required to ensure you have the necessary permissions to complete that action. Previously, this authentication was done by entering one's GitHub username and password, however, GitHub has moved to more secure methods such as `Personal Access Tokens`. These are long tokens which are essentially used instead of your password for authentication.

There are two types of personal access tokens: `Fine-grained tokens` and `Tokens (classic)`. Both types of tokens provide authentication for certain GitHub actions but, as the name suggests, fine-grained tokens are more specific about which actions can be approved, and hence, are more secure.

To view, or create any access tokens, navigate to settings and scroll down to the `Developer settings` section.

![An image showing the developer settings tab in the settings](Images/GitHub/GitHub_Settings_DevSettings.PNG "An image showing the developer settings tab in the settings")

Then, either the fine-grained tokens tab can be selected, or the classic tokens tab can be selected. Regardless of the token type, a token can be generated by pressing the `Generate new token` button.

![An image showing the 'Generate new token' screen](Images/GitHub/GitHub_Settings_Tokens.PNG "An image showing the 'Generate new token' screen")

#### Fine-grained Tokens

A fine-grained token is an access token with a lot of control on what actions are permissible and what actions are not. These tokens are usually repository specific. When a fine-grained token is used, it will allow the user to perform only the actions specified when creating the token.

To begin, a token name must be provided. This name must be unique and should help to distinguish between tokens.

A description of the token should also be provided, however, this is not necessary. This description should briefly explain what the token is for and how it can be used.

The owner of the token should also be provided. This is often yourself, but can also be an organisation. If an organisation is provided as the resource owner, a request message can be provided to explain why the token needs to be created. Similarly, if an organisation is selected as the token owner, the request must first be approved by an organisation administrator before it can be used.

An expiration date must also be specified, although this can be specified to never expire. It is always recommended to provide an expiration date for security. This expiration date will ensure that after the provided date, the token will no longer be usable and a new token will have to be generated.

The repository access level must be specified for the current token. This will determine which repositories the token will affect. There are three main levels of repository access:

* Public repositories
* All repositories
* Only select repositories

If the public repositories access is selected, the token will not provide any added permissions in terms of repositories, but will instead only provide account specific permissions.

If the all repositories access is selected, the token will apply for every repository that you own. This will also, however, not allow push access to public repositories.

If only select repositories access is selected, you will be provided with a list from which to select which repositories this token will affect. This is usually the most common option when creating an access token.

Once the access level has been selected, the permissions may chosen. To choose permissions, press the `Add permissions` button and then select the required permissions from the dropdown list. There are two main types of permissions:

* Repository-level permissions
* Account-level permissions

Repository-level permissions only apply if the public repositories access level was not chosen. These permissions pertain solely to the provided repository. For example, these types of permissions can allow repository contents access, repository secrets access or repository administrator access. The main repository-level permissions that are granted include:

* Contents
* Issues
* Pull requests
* Secrets
* Variables

The repository-level permissions can also be explicitly stated as providing read-only permissions or also write permissions.

Account-level permissions apply regardless of the access level chosen, but only apply to account actions for your specific account. This does not include repository permissions. These permissions relate only to account specific actions for GitHub as opposed to any permissions pertaining to Git.

To learn more about permissions, click [here](https://docs.github.com/rest/overview/permissions-required-for-fine-grained-personal-access-tokens "https://docs.github.com/rest/overview/permissions-required-for-fine-grained-personal-access-tokens").

#### Classic Tokens

Classic tokens are less secure to fine-grained tokens as these are not specific to any one repository and can provide any user access to any private repository.

Classic tokens do not have a name, but must have a note. This note is a mix between a fine-grained token description and name. The note should have brief information regarding what the classic token does.

An expiration date must also be specified, although this can be specified to never expire. It is always recommended to provide an expiration date for security. This expiration date will ensure that after the provided date, the token will no longer be usable and a new token will have to be generated.

For classic tokens, permissions can also be specified but are more general and less secure. These permissions are also called scopes. These scopes include both repository-level permissions and account-level permissions. For most applications, only the `repo` scope will be needed.

To learn more about what the scopes do, click [here](https://docs.github.com/apps/building-oauth-apps/scopes-for-oauth-apps/ "https://docs.github.com/apps/building-oauth-apps/scopes-for-oauth-apps/").

<br>

Regardless of the token type, once everything has been specified, the `Generate token` button can be pressed to create the token. The token will then be visible to you. Ensure that this token is copied and written somewhere as you will not be able to view this token again. 

Tokens can be regenerated to keep the same permissions and extend the expiration date, but this will generate a new token. This means that any references to the previous token will need to be updated to refer to the new token.

### Using Personal Access Tokens

When trying to push to a GitHub repository via the command line, you will be prompted to provide a username and password. Enter your GitHub username and instead of your GitHub password, enter the access token for that repository. This will allow you to successfully authorise whatever action you were trying to complete.

To bypass the need to provide credentials for every action relating to GitHub via the command line, the remote url can be specified in terms of a related access token. The new url can be provided as:

```
https://{PAT}@github.com/{username}/{repository}.git
```

where `{PAT}` is the full personal access token for the required repository, `{username}` is either your profile name or the organisation name tha the personal access token is under, and `{repository}` is the name of the remote repository.

For example, for the following link: `https://github.com/uni-ro/Git-Workshop.git`, and the following access token: `pat_123456789`, the new remote repository url would be: `https://pat_123456789@github.com/uni-ro/Git-Workshop.git`.

If a remote url has already been provided, this can be changed with the following command:

```
git remote set-url {name} {url}
```

where `{name}` is the name of the remote, usually `origin`, and `{url}` is the new path.

This should now allow for pushing/pulling without authentication via username and password.

> [!NOTE]
> Ensure that this is not done on a shared PC as anyone with access to the `.git/config` file within that repository will be able to view the personal access token and will have full access to use it.

## Forks

A fork is essentially a copy of a repository. This copies all of the commit history and any branches to the fork. The main difference between a direct copy of a repository and a fork is that any fork made is intrinsically linked to the original repository that has been forked.

This essentially makes the original repository a remote repository of the fork where pull requests can be submitted on the original repository to merge any commits from the fork. Similarly, any upstream changes can automatically be synced or copied to the fork. For the rest of this section, the original repository will be referred to as the remote and the forked repository will be referred to as the fork.

To create a fork from a repository, assuming the repository has been setup to allow forks, press the fork button from the code section or the main repository page.

When creating a fork an owner must be chosen and a name must also be chosen. Often the owner will be under your profile name, but can also be under an organisation name. You cannot fork a repository if the original is owned by you. The fork can be renamed, but is usually just kept the same as the remote. The name can deviate if the fork is a continuation of a project with a significant difference, or if you already have a repository with the same name as the remote.

A description can also be provided when creating the fork, however, this is not necessary.

There is also the option of copying only the main branch, or copying all branches with the fork. The main branch is often the only branch with complete functionality, but if you wish to contribute to a developer branch then all the other branch will have to be forked too.

> [!NOTE]
> When a fork is created, it must follow the same visibility requirements as the remote. This ensures that any forks of public repositories must remain public.

The fork can then be used as any other repository. To push to the fork, the origin url can be set to the fork's url instead of that of the remote.

The true power of forks is the ability to submit pull requests to the remote based on the new commits on the fork.

## Pull Requests

Pull requests are one of GitHub's most used features as this allows users to contribute to a repository whilst ensuring the original author, or maintainers, of the repository have the final say in the commit.

Any user can submit a pull request to any public repository, whereas only users who have at least read access to a private repository can submit pull requests to that private repository.

Completing a pull request is akin to filling out an application requesting that your code be integrated into the repository that you submit the pull request for. This usually requires the pull request to be in the required format for that repository. Similarly, the maintainers of the repository can reject your pull request if the code does not follow the standards outlined for the code base. Usually both standards and pull request templates will be documented.

To create a pull request, navigate to the repository you would like to contribute to and select the `Pull requests` tab, then press `New pull request`.

![An image showing how to create a pull request](Images/GitHub/GitHub_PR_List.PNG "An image showing how to create a pull request")

When creating a pull request, the base and compare branches or references must be specified. These can be either branches, commits or tags from the current repository or any forks you have access to. Usually the base is the branch you are trying to commit to on the original repository and the compare is the respective branch from the fork.

> [!NOTE]
> It is best practice to submit a pull request when merging from any branch to the `main` branch on the same repository instead of simply merging the two branches. This is especially true for completing merges between a `dev` branch and the `main` branch as it allows maintainers to verify the code before fully committing it to the `main` branch.

If you select the compare dropdown, you may notice that forks are not visible. To compare between forks, the `compare across forks` toggle must be selected. This is found under the `Compare changes` heading. Selecting this can toggle forks both on and off.

As seen below, any branch from any fork can be merged into any other branch on the original repository given that the two are compatible. 

![An image showing the steps to create a pull request from a fork](Images/GitHub/GitHub_PR_Creation.PNG "An image showing the steps to create a pull request from a fork")

This pull request creation menu also shows the commit differences between the `base` and the `compare`.

Once the `Create pull request` button has been selected, a different interface will appear. At this point the pull request has still not been created until the `Create pull request` button is selected again.

At this stage, a title for the pull request can be specified along with a description. This description should clearly describe what the pull request is implementing and the reason for the pull request.

![An image showing additional information for creating a pull request](Images/GitHub/GitHub_PR_Creation_Menu.PNG "An image showing additional information for creating a pull request")

As seen above, the panel on the right allows for additional information to be added to the pull request.

A reviewer can be added to the pull request by selecting the `Reviewers` gear icon. This will assign a user to review the pull request code and ensure it is correct.

An assignee can be added to the pull request by selecting the `Assignees` gear icon. This will assign a user as the main maintainer or overseer of the pull request. This user will be in charge of merging the pull request and will ultimately be responsible for it.

Labels are tags or identifiers for the pull request. This can be either a bug, duplicate, documentation fix or anything relating to the provided labels. To add a label to the pull request, select the `Labels` gear icon and then select one or more labels from the dropdown.

Projects are useful for project management within GitHub. One can assign a project to a pull request by selecting the `Projects` gear icon. More information on projects can be found in the [Projects](#projects) section.

Milestones are specific goals that the code base is aiming to achieve. These can be attached to a pull request if the pull request is contributing progress towards a specific milestone. This can be assigned by selecting the `Milestone` gear icon. More information on milestones can be found in the [Milestones](#milestones) section.

The development section allows for any open issues to be automatically closed when the pull request is merged. This can be only added after the merge request has been fully created. To add any open issues to the pull request via the `Development` tab, select the gear icon and select any open issue. More information on issues can be found in the [Issues](#issues) section.

> [!NOTE]
> Many of these sections may only be accessible to collaborators of the repository.

Comments can be made on the pull request if clarification is needed or if there are issues with the pull request.

Once the pull request is complete, it can be merged and then closed. A pull request can also be closed without merging if the code is not formatted correctly, or if the code is incorrect.

Pull requests can also be automatically accepted or rejected depending on the level of automation defined for the project. This is out of the scope of this guide, but more information about this can be found [here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request "https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request")

## Issues

Issues are also among the most commonly used features on GitHub as it allows for users to submit reports regarding issues with the code. Issues submitted are often bugs, but can also be feature requests, requests for better documentation or even questions on specific topics. Each issue is often identified by its label which categorises the type of issue.

Much like pull requests, issues often also have a format that must be adhered to for the issue to be properly considered. This format varies from repository to repository.

Issues can also be used as tasks that may need to be assigned to different collaborators for the repository. In this way, a project may be segmented into multiple different issues, where the completed issues are sections of a project which have been completed. For example, one issue might be to create documentation or pseudocode for the project and sub-issues might include documentation or pseudocode for each different module. In this way, issues can also be useful in project management on GitHub.

To view all active issues, select the `Issues` tab in a repository. Several options for filtering the issues appear, but most notably are the `Open` and `Closed` selections. These show issues that are still unresolved and issues that have been successfully resolved respectively.

Labels can also be edited or viewed by selecting the `Labels` button.

To create a new issue, press the `New issue` button.

![An image showing how to create a new issue](Images/GitHub/GitHub_Issues_Creation.PNG "An image showing how to create a new issue")

This will create a draft issue which will only be saved when the `Create` button is selected.

At this stage, a title for the issue can be specified along with a description. This description should clearly describe what the issue is about and why it is being created. This should also follow standards set for creating issues.

![An image showing the menu when creating a new issue](Images/GitHub/GitHub_Issues_Creation_Menu.PNG "An image showing the menu when creating a new issue")

As seen above, the panel on the right allows for additional information to be added to the issue.

An assignee can be added to the issue by selecting the `Assignees` gear icon. This will assign a user as the main maintainer or overseer of the issue. This user will be in charge of closing or resolving the issue and will ultimately be responsible for it.

Labels are tags or identifiers for the issue. The issue should be assigned a correct label depending on what the issue is about. This can be for example, a bug, duplicate or documentation fix. To add a label to the issue, select the `Labels` gear icon and then select one or more labels from the dropdown.

A type is an organisation specific subsection that allows for further classification of the type of issue. This is in addition to labels, but works similar to labels and is consistent across the organisation as opposed to only across the repository.

Similarly, the fields subsection contains any custom fields for the issue which are controlled by the organisation. This is additional information that can be added to the issue for further and better project management.

Projects are useful for project management within GitHub. One can assign a project to an issue by selecting the `Projects` gear icon. More information on projects can be found in the [Projects](#projects) section.

Milestones are specific goals that the code base is aiming to achieve. These can be attached to an issue if the issue is contributing progress towards a specific milestone. For example, fixing a specific bug might progress towards the v1.0 release of the project. This can be assigned by selecting the `Milestone` gear icon. More information on milestones can be found in the [Milestones](#milestones) section.

> [!NOTE]
> Many of these sections may only be accessible to collaborators of the repository.

Comments can be made on the issue if clarification is needed or if there are issues with the formatting or information in the issue.

Once the issue has been resolved, it can be closed by pressing the `Close issue` button.

> [!IMPORTANT]
> Similar to pull requests, the subsections in the sidebar may change depending on the repository. Similarly, any way of creating issues or pull requests may also change depending on the repository. This is due to the customisation of these subsections on a per-repository basis. As such, the subsections identified above are not an exhaustive list, but only among the most common.

### Milestones

Milestones are another project management tool included with GitHub. Milestones are significant goals within the repository that are met through the completion of different issues. As an issue is closed, progress towards the milestone will automatically be updated. Once all issues for a particular milestone have been closed, that milestone will be considered as complete. Pull requests can also be associated with milestones to keep track of which changes contribute to which milestones.

To view all current milestones, navigate to the `Issues` tab, and select the `Milestones` button.

![An image showing how to get to the milestones list](Images/GitHub/GitHub_Milestones_Menu.PNG "An image showing how to get to the milestones list")

Then, to create a milestone, select the `New milestone` button. This will lead to a simple menu where some details about the milestone can be inputted.

The milestone will need a name which can briefly describe what the milestone is going to achieve. This can be a specific version number or any specific goal.

A due date can also be specified as a deadline although this deadline is not strict as the milestone can be overdue. This is also an optional field if the current timeline of the project is not known

A description can also be provided for the milestone to describe what the milestone is for.

To add issues to the milestone, either select the `New issue` button for the specific milestone in the milestones list, or, when creating an issue, select the milestone it relates to in the sidebar. For specific information on how to assign a milestone to an issue, refer to the [Issues](#issues) section

> [!NOTE]
> An issue can only ever be assigned to one milestone. An issue may not belong to multiple different milestones.

## Projects

Projects, much like milestones, are centred around project management and provide an overview of the issues in a repository as a whole. There are three default views for a GitHub project which include tables, boards and roadmaps.

Projects are unique in that they are linked to a GitHub profile instead of a repository. That being said, the issues in a project are linked to a GitHub repository, but the project itself is saved to a user's profile.

Thus, there are two ways of creating a new project:

* from the repository
* from your profile

> [!NOTE]
> Projects for a specific repository can be found listed under that repository for easy access. This is done by navigating to the `Projects` tab of the repository.

#### Creating a project from a repository

To create a project from a repository, navigate to the repository you want to create the project for. Then, select the `Projects` tab and press the `New project` button.

![An image showing how to create a project from a repository](Images/GitHub/GitHub_Projects_Creation_Repository.PNG "An image showing how to create a project from a repository")

#### Creating a project from a profile

To create a project from your profile, navigate to your profile, then to the `Projects` tab. Once in the projects tab, select the `New project` button to create a new project.

![An image showing how to create a project from your profile](Images/GitHub/GitHub_Projects_Creation_Profile.PNG "An image showing how to create a project from your profile")

> [!TIP]
> Organisation owned projects can be found in a similar way by navigating to the `Projects` tab from the organisation profile.

#### Creating a project

When creating a project, you can choose from a template or create a project from scratch. To create a project from scratch, you select a default view for the project. More information on views can be found in the [Project Views](#project-views) subsection.

Once a view or a template has been selected, the name for the project can be specified along with the repository from which to import issues. Issues can be automatically imported from a repository if the `Import items from repository` option is toggled on. Otherwise, issues will have to be manually imported later.

If the `Import items from repository` toggle is on, any open issues, open pull requests, or both (depending on your selection) will be automatically imported into the project.

### Project Views

A view is simply a different way of visually organising issues and information related to these issues.

A project can have multiple different views. These default views include a table view, a board view and a roadmap view.

#### Table View

The table view is a tabular format to arrange the open issues and pull requests for a repository. This includes all of the information regarding the issue such as assignees, the status of the issue, labels, etc. New fields can be added to the table view by selecting the `+` icon at the end of the header row.

![An image showing the table view for a project](Images/GitHub/GitHub_Projects_Views_Table.PNG "An image showing the table view for a project")

#### Board View

The board view is a Kanban style board of all the open pull requests and issues for a repository. This is a visual representation and only shows basic information like the issue name and status. To move an issue between the different sections, the issue can be dragged. This updates the status on the issue. An issue that is moved to the `Done` section will close the issue.

Additional columns can be added by selecting the `+` icon to the right and outside the sections.

![An image showing the board view for a project](Images/GitHub/GitHub_Projects_Views_Board.PNG "An image showing the board view for a project")

#### Roadmap View

The roadmap view is similar to a Gantt chart in that expected dates and timelines for open issues and pull requests can be represented in a waterfall format. The roadmap view is customisable in that additional markers can be added to the view including milestones and start/target dates. These markers can be added using the `Markers` button above the timeline. Similarly, a start and target date can be assigned according to date fields in the issue by selecting the `Date fields` button and the start/target dates.

Once a start and target date has been set for the issue, the issue can be dragged around to change the start/target dates whilst maintaining the length.

![An image showing the roadmap view for a project](Images/GitHub/GitHub_Projects_Views_Roadmap.PNG "An image showing the roadmap view for a project")

> [!TIP]
> Settings for the current view can be modified by selecting the `View` button.