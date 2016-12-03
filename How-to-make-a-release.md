# New stable release

__@msteindorfer/@joukestoel : please explain the mvn steps?__

# New intermediate bootstap release until we do semver 

Until we do semantic versioning correctly and we release more often, we might want to do an internal release of rascal, just for bootstrapping purposes.

The following hack works, at the moment:

__please add how to "tag" the new bootstrap version__

1. Make sure the build server is finished building the rascal-shell
2. Test that the new http://update.rascal-mpl.org/console/rascal-shell-unstable.jar works as the bootstrap source
3. login to `ssh daybuild@update.rascal-mpl.org`
4. `cd www/vhosts/update.rascal-mpl.org/console`
5. `curl -L http://update.rascal-mpl.org/console/rascal-shell-unstable.jar > rascal-shell-<newVersion>.jar`