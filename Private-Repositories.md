Any fork made from the project repo `github:QMCPACK:qmcpack:*` must be public, since the project repo itself is public. If private development is necessary, the following recipe will create a _copy_ of the project repository that anyone in the QMCPACK github organization will be able to read.

1. Under the QMCPACK/ namespace on Github, click the new repository button.

2. Pick a name (e.g. "bobs_private_qmcpack"), and mark it as Public (this will change in step 6 below). Do not initialize with any README, .gitignore, license, or other files. 
    
    This creates an empty `github:QMCPACK:bobs_private_repo:*`

3. On your local machine, clone the repository old repo (e.g. "github:QMCPACK:qmcpack:*") to be copied to the private repo and cd into its top directory.

        $ git clone https://github.com/qmcpack/qmcpack.git
        $ cd qmcpack

4. "Mirror push" the old repo to the new repo that will become private

        $ git push --mirror https://[githubid]@github.com/qmcpack/bobs_private_qmcpack.git

    Now `github:QMCPACK:bobs_private_qmcpack:*` is a _copy_ of `github:QMCPACK:qmcpack:*`

5. Now you can delete the clone of the old repo on the local machine if desired

        $ cd ..
        $ rm -rf qmcpack

6. On the github website, go into the settings for `github:QMCPACK:bobs_private_qmcpack:*`, and make it private

7. Clone a working copy of the now private `github:QMCPACK:bobs_private_qmcpack:*`

        $ git clone https://bob@github.com/qmcpack/bobs_private_qmcpack.git

Development can now take place in this local repository similarly to the process described for public forks in the [[Develop New Feature]] page.  However, when the topic branch from this private repo is to be submitted back to the public project repo `github:QMCPACK:qmcpack:develop`, it must be pushed to a users public fork, from which a pull request can be submitted as usual. At this point, the branch is now publicly visible.

1. (Assume private repo `github:QMCPACK:bobs_private_qmcpack:*` has been created by the process described above)

2. Clone and do development work

3. Set up a public fork as a remote so that the topic branch can be made public

        $ git remote add public https://bob@github.com/bob/bobs_private_qmcpack.git

4. Push finished topic branch to a public fork of the public project repo `github:QMCPACK:qmcpack:*`

        $ git push public <featuer_branch>

5. [Create a Pull Request](https://help.github.com/articles/creating-a-pull-request/)