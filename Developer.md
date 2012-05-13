# Information for new committers

To contribute to OpenPixi,

1. [fork the OpenPixi repository](http://help.github.com/fork-a-repo/),
2. commit code to your personal fork,
3. send us a [pull request](http://help.github.com/send-pull-requests/).

## Instructions for SmartGit
Instructions for the [SmartGit client](http://www.syntevo.com/smartgit).

### Set up a local repository to point to your private fork
1. Create a fork (ONLY do the first step: ["First: Fork a repo"](http://help.github.com/fork-a-repo/). Don't do the other steps!)
2. In SmartGit, select "clone existing repository".
3. The repository URL is your private fork, e.g. "git@github.com:github_user_name/openpixi.git".
4. Select a suitable local directory and open in new project; then wait for initial clone.
5. Open menu > remote > manage remotes.
6. Add a new remote with name "upstream" which points to the official openpixi repository "https://github.com/openpixi/openpixi.git".
6. Pull the changes by pressing the "Pull" button. Select remote repository "upstream". Pull.
7. Now use menu > Branch > Branch Manager.
8. Click on "upstream/master" in the list of grey entries at the bottom of the list. 
9. Select "Switch to..", create local branch "upstream", and keep checkbox "track remote branch".
10. Switch to "master".

Now you have "master" that points to your private fork, and "upstream" that points to the official openpixi repository.

### Modify your existing local repository to point to your private fork
If you have already checked out the openpixi repository before creating a fork, you can modify your existing checkout so that the new "master" branch points to your fork, and the "upstream" branch points to the official openpixi fork.

1. Create a fork (ONLY do the first step: ["First: Fork a repo"](http://help.github.com/fork-a-repo/). Don't do the other steps!)
2. Open your *existing* repository in SmartGit. (The branch "master" is connected to the remote called "origin", which points to the official openpixi repository)
3. Open menu > remote > manage remotes: There is one remote called "origin" which points at "https://github.com/openpixi/openpixi.git". 
4. Select "origin" and rename it to "upstream".
5. Add a new remote with name "origin" which points to your private fork, e.g. "git@github.com:github_user_name/openpixi.git".
6. Pull the changes by pressing the "Pull" button. Select remote repository "origin". Pull.
7. Now use menu > Branch > Branch Manager.
8. Click on "origin/master" in the list of grey entries at the bottom of the list. 
9. Select "Switch to..", create local branch "myfork", and keep checkbox "track remote branch".
10. Select "master" and rename it to "upstream"
11. Switch to "upstream", then select "myfork" and rename it to "master".
12. Switch to "master".

Now you have "master" that points to your private fork, and "upstream" that points to the official openpixi repository.

### Merge changes from upstream to your local repository

To keep up-to-date with upstream in the future, do the following:

1. Pull "upstream" (just fetch).
2. Merge from "upstream/master".

If you want to try out latest features of upstream without changing your private fork, simply switch to "upstream". Don't forget to switch back to "master" when you are done.

## Check out other people's work
If you want to take a look at other people's private forks, just create a new remote for them, create a tracked branch, and switch to that branch.