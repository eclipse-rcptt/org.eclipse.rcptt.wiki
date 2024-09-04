* Create a release branch if one does not exists. The branch name must follow format release/<major>.<minor>. Patch version should not be included. Example: release/2.5
* Wait for a [branch build](https://ci.eclipse.org/rcptt/view/active/job/Pull_requests/job/release%252F2.5/) to pass. Ensure the build passes.
  * There are no Junit test failures.
  * There are at most two RCPTT test failures.
* [Publish release](https://ci.eclipse.org/rcptt/job/release/build)with parameters: GERRIT_REFSPEC = "refs/heads/release/version", MODE = "release"
* Validate the update site
```
rm -rt /tmp/reports
mkdir /tmp/reports
cd /tmp/reports
 "/Applications/Eclipse Installer.app/Contents/MacOS/eclipse-inst" \
 -application org.eclipse.oomph.p2.core.RepositoryIntegrityAnalyzer \
 -consoleLog \
 -noSplash \
 -o "cd /tmp/reports/o" \
 -s "Vasili Gulevich" \
 -v \
 -t "cd /tmp/reports/tests" \
 -p "cd /tmp/reports/p" \
 "https://download.eclipse.org/rcptt/release/2.5.5/repository/" \
 -vmargs \
   -Dfile.encoding=UTF-8 \
   -Dorg.eclipse.emf.ecore.plugin.EcorePlugin.doNotLoadResourcesPlugin=true \
   -Xmx8g
```
  * Inspect /tmp/reports/p/index.html
* [Update download page](https://github.com/eclipse/rcptt-website/commit/17e1c9ede1052a860d040eb6b2e940cfcd3c09d6) (see [Web site update](#web-site-update))
* [Create next Eclipse portal release](https://projects.eclipse.org/node/7377/create-release)
* [Bump](https://github.com/eclipse/org.eclipse.rcptt/blob/master/update_version.sh) minor release version in release branch (if not first release from that branch)
* Merge bump commit to master. Null out bump commit if master is already working on next release. `git pull origin release/version -s ours`

* If release version was newly created, [bump](http://web.archive.org/web/20240530232210/https://git.eclipse.org/c/rcptt/org.eclipse.rcptt.git/tree/update_version.sh) version of source base in master branch

# Web site update
## Modify

    git clone "git@github.com:eclipse/rcptt-website.git"
    git checkout sculpin
    do changes
    git commit
    git push

## Deploy

    sculpin generate --env=prod # or if docker is installed:
    docker run -ti --rm --mount "type=bind,source="`pwd`",destination=/data" clue/sculpin generate --env=prod
    git checkout master
    cp -r output_prod/* .
    git checkout blog/atom.xml #Sometimes generation is broken
    git diff for sanity
    git commit
    git push

Master branch appears on the site automagically.


[Previous, obsolete procedure](http://web.archive.org/web/20240530232210/https://wiki.eclipse.org/RCPTT/Release_procedure)