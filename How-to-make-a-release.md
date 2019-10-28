Note that continuous unstable releases are produced by the build server at http://ci.usethesource.io producing continuous releases at http://nexus.usethesource.io/content/repositories/snapshots/

# New stable release for Rascal

The following steps produce a new consolidated and bundled jar file on the nexus repository at http://nexus.usethesource.io/content/repositories/releases/. We assume you have configured maven by providing passwords for this server in your `settings.xml`.

0. First assume you have released all the dependencies correctly already , including capsule and vallang.
1. `cd yourRascalCloneDirectory`
2. `git pull` to find out nothing has changed since your last test run and the continuous integration build. If something did change, it's time to reconsider your plan for a stable release.
3. `mvn release:prepare` and give the release a version number and the new target version as well
4. then to clean up you have to: `mvn release:clean`
4. if that went well: `git checkout jenkins-deploy`
5. forward the deploy branch to the last deployed tag `git merge --ff-only v<version that was just released>` 
6. `git push origin jenkins-deploy` 
8. `git checkout master` to return to your normal branch
7. the deploy will now run on the jenkins server, and will appear on nexus on completion
8. it's time to think about updating the version of the dependency of rascal-eclipse on rascal in `rascal-eclipse/rascal-eclipse/pom.xml` 

# New stable release for Rascal Eclipse

1. grep for current version
2. remove snapshot (pom.xml) and qualifier (MANIFEST.MF/plugin.xml) postfixes
3. also make sure all dependencies are pointing to non-snapshot releases; 
   * Are we using the latest release of the rascal project too? 
   * Do not forget about updating version numbers in the feature project, the update site and the parent pom.
   * Also make sure to have a stable release of impulse before releasing 
4. `mvn clean package` to see if it works
5. make a release commit
6. `git tag v<version> HEAD` to tag the current release
7. grep for the current version
8. bump all instances and add back `-SNAPSHOT` or `.qualifier` for the pom.xml and the other files
9. `mvn clean package` to test again
10. commit
11. `git push`
12. `git push origin v<version>` to push the tag
4. `git checkout jenkins-deploy`
5. forward the deploy branch to the last deployed tag `git merge --ff-only v<version>` 
6. `git push origin jenkins-deploy` 
8. `git checkout master` to return to your normal branch
7. the deploy will now run on the jenkins server, and will appear on nexus on completion

# New intermediate bootstap release until we do semver 

Until we do semantic versioning correctly and we release more often, we might want to do an internal release of rascal, just for bootstrapping purposes.

The following hack works, at the moment:

1. Make sure the build server is finished building the rascal-shell
2. Test that the new http://update.rascal-mpl.org/console/rascal-shell-unstable.jar works as the bootstrap source
3. login to `ssh daybuild@update.rascal-mpl.org`
4. `cd www/vhosts/update.rascal-mpl.org/new/console`
5. `curl -L http://update.rascal-mpl.org/console/rascal-shell-unstable.jar > rascal-<newVersion>.jar`
   * verify that the download worked.
6. `sha256sum -b "rascal-<newVersion>.jar" > "rascal-<newVersion>.sha256"`
6. Go to [the latest unstable build](http://ci.usethesource.io/job/usethesource/job/rascal/job/master/lastSuccessfulBuild/) and copy the revision hash (`a3b2c1.....` for example)
7. go to your local rascal clone, `git fetch` to get up to date with remote (if there are no open changes you can also just `git pull`).
8. create the tag: `git tag v<newVersion> <revision>` (for example: `git tag v0.8.5 a3b2c1...`)
9. publish the tag: `git push origin v<newVersion>`

After this, you can edit `pom.xml` and change the bootstrap version number to `v<newVersion>` (e.g. `<rascal.boot.version>0.8.4-bs</rascal.boot.version>`). Then `git add, commit, push` to let all users roll to the next bootstrapped version.
