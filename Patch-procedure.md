* Create a release branch if one does not exists. The branch name must follow format release/<major>.<minor>. Patch version should not be included. Example: release/2.5
* Wait for a [branch build](https://ci.eclipse.org/rcptt/view/active/job/Pull_requests/job/release%252F2.5/) to pass. Ensure the build passes.
  * There are no Junit test failures.
  * There are no RCPTT test failures.
* [Publish release](https://ci.eclipse.org/rcptt/job/release/build)with parameters: GERRIT_REFSPEC = "refs/heads/release/version", MODE = "release"
* Validate the update site
```
devenv/scripts/check_repository.sh https://download.eclipse.org/rcptt/release/2.7.3/repository/
```
  * Inspect `${TMPDIR}/*/p/index.html` (see script output for exact directory)
* [Update download page](https://github.com/eclipse-rcptt/rcptt-website/commit/852c7ef3e572aa9c3338bb478707e28e42356232)
* Set final release date on [release page](https://projects.eclipse.org/projects/technology.rcptt/releases/2.7.1/edit) (Basics section)
* [Create next Eclipse portal release](https://projects.eclipse.org/node/7377/create-release)
  * Copy Project Plan/Target Environments section from the current release. (To be updated later whenever an incompatibility is detected)
* Tag the release commit with "release/x.y.z"
* [Bump](https://github.com/eclipse/org.eclipse.rcptt/blob/master/update_version.sh) minor release version in release branch (if not first release from that branch)
* Merge bump commit to master. Null out bump commit if master is already working on next release. `git pull origin release/version -s ours`

* If release version was newly created, [bump](http://web.archive.org/web/20240530232210/https://git.eclipse.org/c/rcptt/org.eclipse.rcptt.git/tree/update_version.sh) version of source base in master branch


Master branch appears on the site automagically.


[Previous, obsolete procedure](http://web.archive.org/web/20240530232210/https://wiki.eclipse.org/RCPTT/Release_procedure)