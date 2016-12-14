
# Conventions used in this documentation

- To describe the location of branches, we use the abbreviation `machine:gituser:repo:branchname`. Obviously, this is not git command syntax. Here are some examples:
    - `local:alice:qmcpack:newfeature` (alice's "newfeature" branch in a "qmcpack"  respository that is local to the repo cloned on her laptop/desktop, titan account home area, etc.)
    - `github:bob:qmcpack:issue27` (the bob user's "issue27" branch that resides in his "qmcpack" repo on github)
    - `github:QMCPACK:qmcpack:*` (all branches in the "QMCPACK" organization's "qmcpack" repository on github)
- Commands typed at the linux comman prompt will be in fixed-width font and start with '$'. Command representation follows the conventions of the git man pages: Optional arguments are enclosed in square brackets.  User-supplied information is enclosed in angle brackets. An example ("branch" is a user-supplied branch name argument that is optional):
    - `$ git checkout [<branch>]`
- PR, PRs = "pull request," "pull requests"

[[Project Development Policies]]

[[Develop a new feature and integrate it back into the main public repository|Develop New Feature]]

# Create a private copy of the QMCPACK repository on Github. 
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

# Using the 'git flow' git extensions __TODO__

see <https://github.com/nvie/gitflow>

# Helpful configuration for developers __TODO__

- `.gitconfig` settings
    - name and email address for commits
    - helpful aliases
- skip typing github username
- skip typing github password

# Developers handling pull request code reviews __TODO__

- code review checklist

# Maintainers handling pull request submissions and merging __TODO__
[Merging a pull request](https://help.github.com/articles/merging-a-pull-request/)

__outline__
- PR comes in for 'develop'
- CI and github checks
    - if CI fails or not a clean merge, maintainer asks submitter to fix
- maintainer does sanity checks
    - patch is logically sized (one main 'topic' for the patch, hopefully < 1k
      lines)
    - code formatting
    - well commented/documented
- Submitter addresses comments from maintainer(s)
- If required, maintainer tags project developer(s) to review and comment
- Submitter addresses comments from developer(s)
- Once developers and maintainers give '+1', thumbsup, okay, whatever,
  maintainer merges PR into 'develop'


# Transition todo

- Documentation — github wiki and/or qmcpack manual
   - general developer workflows (graham)
   - pull request handling for maintainers (graham)
   - code review checklist (graham)
   - release process
   - old wiki move - what to include?
   - issue processes - how to assign and close? e.g. issue fixer should not close, to force a doublecheck
- CI 
   - infrastructure availability status (graham)
   - how to automate code formatting check/enforcing (graham)
       - based on style at https://sites.google.com/a/cmscc.org/qmcpack/developers-forum/coding-guides
       - checkout: 
          - http://stackoverflow.com/questions/22866609/can-clang-format-tell-me-if-formatting-changes-are-necessary
          - http://www.labri.fr/perso/fleury/posts/programming/using-clang-tidy-and-clang-format.html
          - https://llvm.org/svn/llvm-project/cfe/trunk/tools/clang-format/git-clang-format
   - update scripts for new CI infrastructure
   - remove svn specifics from testing infrastructure and code
   - partition tests into PR, nightly, weekly
   - how to deal with nightly/weakly failures/regressions? - maintainer triages and assigns to right person?
- SVN to git repo conversion
   - authors file / translation svn to github emails - "best effort" (mark)
   - archive old issues (mark)
   - move open issues (mark)
       - how to deal with comment chains? cut/paste into main body of
         corresponding issue on github. use github API?