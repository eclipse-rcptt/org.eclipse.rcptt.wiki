Minor version is released to deliver new features and support for latest Eclipse Platform and Java. It is usually fully compatible with a previous version in terms of test format. It may be incompatible with old Eclipse Platforms.
A second segment of version number is modified.

* Copy target definition for the release
  * It should only reference the oldest supported PDE and its dependencies
  * It should not reference any dynamic repositories ("latest", "nightly", etc.)
  * Example: `/org.eclipse.rcptt.targets/2.5/ide.target`
* Create a maintenance branch for the release. The branch name must follow format release/<major>.<minor>. EPatch version should not be included. Example: "release/2.5".
* Switch releng/pom.xml/project/properties/eclipse-pde-repository to the oldest supported Eclipse release update site
  * Skip he switch commit when merging to master branch
* Wait for a [branch build](https://ci.eclipse.org/rcptt/view/active/job/Pull_requests/job/release%252F2.5/) to pass. Ensure the build passes.
  * There are no Junit test failures.
  * There are no RCPTT test failures.
* [Bump](http://web.archive.org/web/20240530232210/https://git.eclipse.org/c/rcptt/org.eclipse.rcptt.git/tree/update_version.sh) version of source base in master branch
* [Create next Eclipse portal release](https://projects.eclipse.org/node/7377/create-release) (x.x.0)
    Copy Project Plan/Target Environments section from the current release. (To be updated later whenever an incompatibility is detected)
* When build is stabilized and release is deemed publish worhty follow [patch procedure](https://github.com/eclipse-rcptt/org.eclipse.rcptt/wiki/Patch-procedure) with patch version 0.
