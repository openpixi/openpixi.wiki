This manual offers information for the new comers to OpenPixi project. It consists out of the following sections

- [How do I run OpenPixi?](#run)
- [How do I contribute to OpenPixi?](#contribute)
- [How do I profile OpenPixi?](#profile)
- [How do I trace the particle movement?](#debug)

## <a name="run"/> How do I run OpenPixi?

Most of the main classes for running OpenPixi are present in `org.openpixi.pixi.ui` package. If you would like to run the graphical user interface where you can see the particles movement, run `MainControlApplet` class. Alternatively, if you just want to run the OpenPixi in the command line, run `MainBatch`.

If you would like to run OpenPixi from command line (instead of from IDE), you can run it through maven command

	mvn exec:java -Dexec.mainClass="MAIN_CLASS"

(substitute the `MAIN_CLASS` for the class you would like to run). For a specific example see the script `run` in scripts directory (`openpixi/pixi/scripts`).

## <a name="contribute"/> How do I contribute to OpenPixi?

To contribute to OpenPixi,

1. [fork the OpenPixi repository](http://help.github.com/fork-a-repo/),
2. commit code to your personal fork,
3. send us a [pull request](http://help.github.com/send-pull-requests/).

See also [How to GitHub: fork, branch, track, squash and pull request](https://gun.io/blog/how-to-github-fork-branch-and-pull-request/).

### How should I set up my own fork in SmartGit client?

Instructions for the [SmartGit client](http://www.syntevo.com/smartgit).

#### Set up a local repository to point to your private fork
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

#### Modify your existing local repository to point to your private fork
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

#### Merge changes from upstream to your local repository

To keep up-to-date with upstream in the future, do the following:

1. Pull "upstream" (just fetch).
2. Merge from "upstream/master".

If you want to try out latest features of upstream without changing your private fork, simply switch to "upstream". Don't forget to switch back to "master" when you are done.

#### Check out other people's work

If you want to take a look at other people's private forks, just create a new remote for them, create a tracked branch, and switch to that branch.

## <a name="profile"/> How do I profile OpenPixi?

Since the fast performance of OpenPixi is of great interest to us, it is often desirable to measure the time of the simulation. For collecting the time measurements we use the aspectj framework. The great advantage of aspectj is that it enables us to collect the time measurements only when we really ask for them. To find out more about aspectj see our [aspectj page]	(http://github.com/openpixi/openpixi/wiki/AspectJ-in-OpenPixi).

If you want to see some time measurements, you have to first **compile** the application **with maven profile called "aspectj-profile"**. While this is straight forward when doing so on the command line (`mvn compile -P aspectj-profile`), it is much more complicated when trying to do so from your IDE (ie. eclipse). To compile the application with "aspectj-profile" from eclipse see our [aspectj page](http://github.com/openpixi/openpixi/wiki/AspectJ-in-OpenPixi#wiki-compile-eclipse).

Once you managed to compile the application with aspectj-profile profile you can get the time measurements from the class `ProfileInfo`. For instance, if you run the class `MainBatch`, the time measurements are automatically displayed at the end of the simulation.

## <a name="debug"/> How do I trace the particle movement?

If you are developing a piece of code which relies heavily on positions and movement of particles, you can use the built in support for tracing particle movement. With this support you can see how the particle moved in each time step. Additionally, you are also notified if the particle is getting too fast covering distances larger than one cell or even larger than the simulation area itself.

To enable the support for tracing particle movement you have to set the `enabled` boolean variable in the `MovementDebug` aspect to "true". This aspect is located in the `org.openpixi.pixi.aspectj.debug` package. If you are running OpenPixi in Eclipse you should do Project > Clean each time you change this variable. If your are using maven, compile the application with the profile "aspectj-debug". To see how to enable this profile see our [aspectj page](http://github.com/openpixi/openpixi/wiki/AspectJ-in-OpenPixi#wiki-compile-eclipse).