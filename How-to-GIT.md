The whole project is developed for a **GIT** usage. If you are not familiar with git or how to commit, try the following tutorial first, to learn basic git commands: [Interactive Tutorial](https://try.github.io/levels/1/challenges/1)
Furthermore it's necessary to understand the basic git flow or structure of this project, as multiple people are working on it at the same time.
<br />
<br />
## How it works
The best practice for structuring a project is the following [Git branching](http://nvie.com/posts/a-successful-git-branching-model/) model.

<img src="http://nvie.com/img/git-model@2x.png" width="400">

Basically it says, that each repository should have two main repositories `master` and `develop`, and several `feature` branches, which get merged into the develop branch and the develop branch himself gets merged from time to time in the master, if it's considered stable.

This workflow **SLIGHTLY ADAPTED** is also used for *VALID* as it proved to be them most successful for collaborating teams. As it's a relatively small project, with only a few contributors so far, we are currently omitting the `develop` branch. All development is done on `feature` branches, which are merged back into the `master` from time to time. An example workflow is listed below:

1. Pull from `master` branch, which contains always the latest stable version. (Don't commit directly to it! Except in specific cases!)
2. Create a `feature_XXX` branch, which should start with the keyword **feature_**.
3. Work on the feature branch locally and push it to the repository. (See next section for further details)
4. After you finished your work on the branch, create a **Pull Request** which gets merged into the master branch, after a review.

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/99/Nuvola_apps_important_green.svg/576px-Nuvola_apps_important_green.svg.png" width="50"> **DO's & DON'Ts:** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/99/Nuvola_apps_important_green.svg/576px-Nuvola_apps_important_green.svg.png" width="50">
* If you commit to `master`, only do it for hotfixes, where you are absolutely sure.
* Feature branches start always with `feature_` and then the name.
* Create a `pull request` for your feature branch after its finished.
* Feature branches should only be related to one specific issue or one problem.
* More feature branches are better than less.
* As issues is created, make sure labels are assigned correctly.
* Try to help others with bugs and review code.
* Assign issues to persons who can fix them reliantly.
<br />


## How to commit
It's recommended to use PyCharm for the commits, as it offers the best possibilities for version control and message committing. Before you commit make sure there are no errors and write a meaningful, but short message in one of the following formats:
For a single change, which either references an issue or closes it.
```
Fixes Bug XXX and implements (refs #IssueNr.) (closes #IssueNr.)
```
For multiple changes, which fixed various stuff.
```
Multiple Changes:
* Fixes Bug XXX (refs #IssueNr.)
* Removes XXX (closes #IssueNr.)
etc. ...
```

Before we show an example commit with PyCharm and the workflow behind it, we would like to show you some useful tips and commands, when working in the command line of git.

