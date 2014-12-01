## Git setup
Some general git tips, and a few github specific tips.

* be sure to setup your name in git: ``git config --global user.name "Rascal Developer #42"``
* be sure to setup your email address: ``git config --global user.email "rascal.developer42@cwi.nl"`` (this should match one of the email addresses in your profile) 
* use the ssh URLs, they are easier to use, especially in [combination with public keys.](https://help.github.com/articles/generating-ssh-keys) 
* [make sure you use the ssh over port `443` tunneling trick](https://help.github.com/articles/using-ssh-over-the-https-port) this will assure you are able to access the repository anywhere :).

* Run this command `git config --global pull.rebase preserve` to avoid merge-commits but instead let pull rebase your unpushed commites on top of the remote commits
   - If conflict arises, you have to fix them as before, however, you have to remember to type `git rebase --continue` instead of `git commit`
   - If you would want to merge a branch, make sure not to use `pull`, but use `fetch` && `merge --no-ff`. 


## Clone Projects from github
The following projects should all reside in the same workspace which you use to develop Rascal:

* [pdb](https://github.com/impulse-org/pdb)
* [pdb.ui](https://github.com/impulse-org/pdb.ui)
* [pdb.values](https://github.com/impulse-org/pdb.values)
* [imp.runtime](https://github.com/impulse-org/imp.runtime)
* [AmbiDexter](https://github.com/cwi-swat/ambidexter)
* [rascal](https://github.com/cwi-swat/rascal)
* [rascal-eclipse](https://github.com/cwi-swat/rascal-eclipse)
* [rascal-shell](https://github.com/cwi-swat/rascal-shell)

## Install Additional Dependencies
Afterwards there are still some dependencies that have to be installed as Eclipse plug-ins:

1. Add this [Orbit Build Repository](http://download.eclipse.org/tools/orbit/downloads/drops/R20130827064939/repository/) to the Eclipse update sites.
  - And install ASM from that update site

## Configure Tutor Compiler
Optionally, if you want to run the tutor compiler, see this page: [Updating Tutor Documentation](https://github.com/cwi-swat/rascal/wiki/Updating-Tutor-Documentation).