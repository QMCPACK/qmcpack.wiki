Contents:

- [Code formatting in QMCPACK](https://github.com/QMCPACK/mgl_private_test/wiki/Development-workflow#code-formatting-in-qmcpack)
    - [Code documentation](https://github.com/QMCPACK/mgl_private_test/wiki/Development-workflow#code-documentation)
- [Workflow process](https://github.com/QMCPACK/mgl_private_test/wiki/Development-workflow#develop-a-new-feature)
- [Code reviews](https://github.com/QMCPACK/mgl_private_test/wiki/Development-workflow#code-reviews)
    - [Code review checklist](https://github.com/QMCPACK/mgl_private_test/wiki/Development-workflow#code-review-checklist)
    - [Handling pull requests](https://github.com/QMCPACK/mgl_private_test/wiki/Development-workflow#handling-pull-requests)
- [Release process](https://github.com/QMCPACK/mgl_private_test/wiki/Development-workflow#release-process)
- [Issue handling](https://github.com/QMCPACK/mgl_private_test/wiki/Development-workflow#issue-handling)
- [Private repositories](https://github.com/QMCPACK/mgl_private_test/wiki/Development-workflow#private-repositories)
- [List of open questions](https://github.com/QMCPACK/mgl_private_test/wiki/Development-workflow#open-questions)
- [References](https://github.com/QMCPACK/mgl_private_test/wiki/Development-workflow#references)

# Code formatting in QMCPACK
New code submitted in pull requests should be neat and have a uniform formatting. To help with this, one can use the [ClangFormat](http://clang.llvm.org/docs/ClangFormat.html) tool that comes with the LLVM Clang compiler. It can be used as a command-line file processor, or it can integrate with most editors.

        $ clang-format -style=file <source.cpp>

This will automatically use the `.clang-format` configuration file included with the QMCPACK source code.

Some things aren't handled by ClangFormat. Here are some more general guidelines:
- There should be no commented out code
- Variable/function/class names should be self-documenting
- squash typos/bugfixes out of intermediate commits

## Code documentation
New code in pull requests should be thoroughly documented. Here is a checklist to consider:
- Do comments exist and describe the intent of the code?
- Are all functions commented?
- Is any unusual behavior or edge-case handling described?
- Is the use and function of third-party libraries documented?
- Are data structures and units of measurement explained?
- Is there any incomplete code? If so, should it be removed or flagged with a suitable marker like ‘TODO’?

# Workflow process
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

# Code reviews
If you are asked to review a pull request, please try to have your comments or approval in by the same time (24hrs) of the next business day. This will help to keep discussion active.

## Code review checklist
Note that most of these things should be handled by the PR submitter before others review the code in order to make their job easier. 

1. Is the new code adequately covered by appropriate tests, and do all CI tests pass?
2. Does the code follow the QMCPACK [[formatting guidelines|QMCPACK-Development-Policies]]?
3. Is the PR composed of a reasonable hunk? It should be the smallest possible, single logical feature that is complete enough to not break other parts of the application.
4. Is the code easily understood? Are class/variable/function names descriptive of what they do?
5. Is the code adequately documented? (TODO: add link to documentation policies)
6. Are invalid function inputs and return codes being checked and handled?
7. Are any new dependencies being introduced, and can they be avoided?
8. Is anything being reimplemented or duplicated that the submitter may not be aware of?

## Handling pull requests
Here is an outline of the process:

1. PR comes in for 'develop'
2. CI and github checks
    - if clean merge or CI failures go unanswered, maintainer asks submitter to fix, and eventually rejects PR.
3. maintainer does quick sanity checks
    - patch is rasonably sized (smallest possible complete logical feature)
    - code formatting
    - well commented/documented
4. Submitter addresses comments from maintainer(s)
5. If required, maintainer tags project developer(s) to review and comment
6. Submitter addresses comments from developer(s)
7. Once developers and maintainers give '+1', thumbsup, okay, whatever, maintainer contineus with [Merging a pull request](https://help.github.com/articles/merging-a-pull-request/) into `develop`.

### things to be automated
These could be automated on the server side (more robust but more CI resources), or on the developer/IDE side.

- test coverage
- copyright information
- code formatting

# Release process

# Issue handling

# Private repositories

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

# Open questions

- Squash commits before pull request?
- No merge commits in PR (i.e. rebase or squash)?
- How many code reviews required / upper limit on patch length for single reviews?
- What are the test coverage requirements for new patches?
- What are the documentation requirements for new patches? E.g. Doxygen?

# References
This page takes content from Github help pages, existing QMCPACK documentation, and is heavily inspired by the Simpy development guide.

| | |
| ---- | ---- |
| [1] | https://github.com/sympy/sympy/wiki/Development-workflow |