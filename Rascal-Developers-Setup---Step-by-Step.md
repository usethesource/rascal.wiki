## Clone Projects from github
The following projects should all reside in the same workspace which you use to develop Rascal:

* org.eclipse.imp.pdb
* org.eclipse.imp.pdb.ui
* org.eclipse.imp.pdb.values
* org.eclipse.imp.runtime
* AmbiDexter
* rascal
* rascal-eclipse
* rascal-shell

## Install Additional Dependencies
Afterwards there are still some dependencies that have to be installed as Eclipse plug-ins:

1. Go to the [Eclipse Orbit](http://www.eclipse.org/orbit/) project and select one of the latest stable releases. Say [Orbit Build: R20120526062928](http://download.eclipse.org/tools/orbit/downloads/drops/R20120526062928/) and then add the [Orbit Build Repository](http://download.eclipse.org/tools/orbit/downloads/drops/R20120526062928/repository/) to the Eclipse update sites.
  1. Install Apache Commons Math,
  2. Install Apache Commons Lang, and 
  3. Install JDOM.
2. Install Jetty from the [Composite Jetty8 P2 repo](http://download.eclipse.org/jetty/updates/jetty-bundles-8.x).
