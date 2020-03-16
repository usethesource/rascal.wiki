Note that continuous unstable releases are produced by the build server at http://ci.usethesource.io producing continuous releases at http://nexus.usethesource.io/content/repositories/snapshots/

# New stable release for Rascal and Rascal-eclipse projects

The following steps produce a new consolidated and bundled jar file on the nexus repository at http://nexus.usethesource.io/content/repositories/releases/. We assume you have configured maven by providing passwords for this server in your `settings.xml`.

0. First assume you have released all the dependencies correctly already , including capsule and vallang.
1. `cd yourRascalCloneDirectory`
2. `git pull` to find out nothing has changed since your last test run and the continuous integration build. If something did change, it's time to reconsider your plan for a stable release.
3. `mvn release:prepare` and give the release a version number and the new target version as well. You have to choose the stable version of things these projects depend on as well. Pick carefully!
4. then to clean up you have to: `mvn release:clean`
4. if that went well: `git checkout jenkins-deploy`
5. forward the deploy branch to the last deployed tag `git merge --ff-only v<version that was just released>` 
6. `git push origin jenkins-deploy` 
8. `git checkout master` to return to your normal branch
7. the deploy will now run on the jenkins server, and will appear on nexus on completion


