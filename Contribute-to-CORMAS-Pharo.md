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
