This page summarizes two alternate ways of organizing your git development workflow with respect to the main project QMCPACK/qmcpack repository, your own fork on github at github_user_id/qmcpack, and your local working respository.

First, it will be helpful to define some terminology:

- __origin__ refers to the remote repository that the local repository was cloned from. If you run `git clone https://github.com/QMCPACK/qmcpack.git`, then the QMCPACK/qmcpack GitHub repository will be 'origin'. Likewise, if you run 
`git clone https://github.com/some_user_id/qmcpack.git`, then some_user_id/qmcpack will be 'origin' for that particular local repository.
- __remote__ refers to any repository that is not the local working repository. A remote is normally used to pull/push branches in order to share code changes. 'origin' is a special remote that gets configured automatically when the local repository is cloned. Other remotes can be configured using the `git remote` set of commands.
- A __fork__ in this document refers to the repository that lives on GitHub that was created using the "Fork" button in the GitHub interface. Most commonly, a some_user_id/qmcpack fork will be created from the QMCPACK/qmcpack repository.
- __upstream__ in this document refers to the GitHub repository that a fork was created from. Most commonly, QMCPACK/qmcpack would be considered 'upstream' for a some_user_id/qmcpack repository that was created using the "Fork" button on the QMCPACK/qmcpack page.

# Variant 1 - QMCPACK/qmcpack as upstream; github_user_id/qmcpack as origin

# Variant 2 - No upstream; QMCPACK/qmcpack as origin