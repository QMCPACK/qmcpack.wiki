## Quick Reference

1. Fork the public repo, clone to local machine, configure "upstream" (done only once)
2. Sync new development from upstream (if fork already exists)
3. Create a topic branch
4. Update branch if necessary
5. Push topic branch to Github forked repo
6. Develop feature, make commits
7. Push development to fork, create pull request

## Step by step with explanations

1. [Fork A Repo](https://help.github.com/articles/fork-a-repo/) __(If you already have a fork, skip to Step 2.)__

    The above page describes how to 
    1. create (fork) `github:alice:qmcpack:*` from the existing `github:QMCPACK:qmcpack:*` by clicking the "Fork" button in the top right corner on Github.
    2. create (clone) `local:alice:qmcpack:*` from the `github:alice:qmcpack:*` repo just created in "1.i."
    3. configure "upstream" to point to the original `github:QMCPACK:qmcpack:*`. This is needed for keeping the forked repo up-to-date with the original.
    
    This first step only needs to be done once. The same fork can be used for all subsequent new feature development activities.

2. Sync new development from upstream (cf. [Syncing a fork](https://help.github.com/articles/syncing-a-fork/)) __(This is the starting point if the fork (Step 1) already exists. If you just forked, skip this step)__

    1. [Configuring a remote for a fork](https://help.github.com/articles/configuring-a-remote-for-a-fork/)  This makes `github:QMCPACK:qmcpack:*` "upstream" for the _local_ repo `local:alice:qmcpack:*` (if not already done as in Step 1.iii)

    2. bring changes from `github:qmcpack:qmcpack:develop` into `local:alice:qmcpack:develop`

            $ git fetch upstream  (this will fetch changes from all branches  `github:qmcpack:qmcpack:*` but not merge them)
            $ git checkout develop
            $ git merge upstream/develop
    
    Now `github:qmcpack:qmcpack:develop` and `local:alice:qmcpack:develop` are in sync, but `github:alice:qmcpack:develop` will still need to be updated if desired. (Advanced: `github:alice:qmcpack:develop` doesn't really need to stay in sync, and in fact `local:alice:qmcpack:develop` could be set to track `github:qmcpack:qmcpack:develop` instead)

        $ git checkout develop
        $ git push

    Note that the [Syncing a fork](https://help.github.com/articles/syncing-a-fork/) Github documentation describes the process for updating `master`. The `$ git fetch upstream` will get updates for all branches, so that this only needs to be done once to update multiple local branches from `upstream` (using `$ git checkout <branch>` ... `$ git merge upstream/<branch>`).
   
3. Create a topic branch for the new feature

        $ git checkout -b <feature_branch>

    This is really a shortcut combination of the following two commands:

        $ git branch <feature_branch>
        $ git checkout <feature_branch>
 
4. If some `<feature_branch>` has been developed for a while already, one can bring the new development into this working feature branch. Do this after performing Step 2 above. 
            
        $ git checkout <feature_branch>
        $ git merge develop

5. Make a branch available on Github for collaborating on the feature and for eventually submitting the pull request

        $ git push -u origin <feature_branch>

6. Develop new feature, adding commits

7. When the new feature is ready, it is time to think about [Creating a pull request](https://help.github.com/articles/creating-a-pull-request/).  (Read more [About pull requests] (https://help.github.com/articles/about-pull-requests/) here.)

    1. Sync `local:alice:qmcpack:<feature_branch>` with `github:alice:qmcpack:<feature_branch>`

            $ git checkout <feature_branch>
            $ git push

    2. [Create a pull request](https://help.github.com/articles/creating-a-pull-request/) from `github:alice:qmcpack:<feature_branch>` to `github:QMCPACK:qmcpack:develop`.

    To make suggested updates to the new feature code based on feedback from the testing or code reviews, just continue to make edits and commits in `local:alice:qmcpack:<feature_branch>`. When `$ git push` is used to update `github:alice:qmcpack:<feature_branch>`, the pull request will be automatically updated.
