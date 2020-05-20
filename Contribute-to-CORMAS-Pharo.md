**I think we should use the contributing guide instead: https://github.com/cormas/cormas/blob/master/CONTRIBUTING.md**

  - The following workflow assumes Pharo 7.
  - Assume main repository always has new changes, and sync your fork with upstream (upstream = origin repository forked by you). Replace <username> with your GitHub username below:

```bash
git clone https://github.com/<username>/cormas.git
cd cormas/
git remote add upstream https://github.com/cormas/cormas.git
git fetch upstream
git checkout master
git rebase upstream/master
```

  - Install your fork

```bash
cd $HOME/
mkdir latest_cormas
cd latest_cormas
wget -O- get.pharo.org | bash
./pharo-ui Pharo.image &
```

```smalltalk
| debugger oldLogFileName cormaslogFilename |
cormaslogFilename := 'cormas-build.log'.
oldLogFileName := Smalltalk logFileName.
Smalltalk logFileName: cormaslogFilename.
debugger := Smalltalk tools debugger.
debugger
    alwaysOpenFullDebugger: true;
    enableDebuggerWindowDistinctColor: true;
    enableStackColoring: true.
Metacello new
    onWarningLog;
    repository: 'github://<username>/cormas/repository';
    baseline: 'Cormas';
    load.
Smalltalk logFileName: oldLogFileName.
SmalltalkImage current saveAs: 'CORMAS_latest'.
SmalltalkImage current snapshot: true andQuit: true.
```

  - Setup GitHub repository working environment. One issue = One branch (you can have 1 PR per branch)

```bash
./pharo-ui CORMAS_latest.image &
```

```smalltalk
"Open Iceberg"
IceTipRepositoriesBrowser new openWithSpec
```

  - Create a branch and jump to it
    - Select cormas
    - Checkout branch
    - New branch: issNNN from https://github.com/cormas/cormas/issues where NNN is the issue number.
    - Then make modifications/fixes/etc.
    - Commit
    - Push
    - Pull Request

# A step by step guide to help you commit and push (added by Nicolas but only works if you don't update Iceberg)
You made modifications in your image which you would like to share/upload on the github repository, but you are still not sure how to do? This step by step guide may help you. Note that this is a simple guide. If requested, you can find more details in the other sections.
Note : This guide works for Pharo 6.1, but may not be up to date for the latest version of Iceberg

* In your pharo image, open Iceberg
* Select the Repository named 'cormas', right clic and select 'Synchronize repository...' ,
* A new window opens which will allow you to comment, commit and push
* when you push, it pushes to your own personnal branch of the cormas github repository. Therefore, you need to merge your personnal branch with the cormas master branch in order to share your modifications with everyone.
* To merge your personnal branch with the master branch (see why above), go to  https://github.com/cormas/cormas, select your personnal branch, and create a 'Pull Request' from your commit.
* This procedure will launch an automatic verification process that uses a deployment tool called Travis. This automatic process may take 7 to 8 minutes. When Travis has finish the verifications, the process will appear in green color meaning that it was succesful. After this operation, your personnal code branch of cormas on github, will be automatically merged with the cormas master branch (and eventually your personnal branch will deleted automatically as well). You're done!
