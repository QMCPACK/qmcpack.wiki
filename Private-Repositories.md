TODO: explanation of when/why to use this

1. Under the QMCPACK/ namespace on Github, click the new repository button.
2. Pick a name (e.g. "newrepo"), and mark it as Public (this will change in 
   step 6 below). Do not initialize with any README, .gitignore, license, or
   other files.
3. On your local machine, clone the repository old repo (e.g. "oldrepo") to be
   forked and cd into its top directory.

        $ git clone https://github.com/qmcpack/oldrepo.git
        $ cd oldrepo

4. "Mirror push" the old repo to the new repo that will become private

        $ git push --mirror https://[githubid]@github.com/qmcpack/newrepo.git

5. Now you can delete the clone of the old repo on the local machine

        $ cd ..
        $ rm -rf oldrepo

6. On the github website, go into the newrepo settings, and make it private
7. Clone a working copy of the now private newrepo

        $ git clone https://[githubid]@github.com/qmcpack/newrepo.git
