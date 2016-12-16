# Policy Questions

- Squash commits before pull request?
- No merge commits in PR (i.e. rebase or squash)?
- How many code reviews required / upper limit on patch length for single reviews?
- What are the test coverage requirements for new patches?
- What are the documentation requirements for new patches? E.g. Doxygen?

# General QMCPACK Development
(TODO)

- Workflow model, branch explanations, submitting PRs, suggest reviewers, asking for comments before finished, etc.
- Code review policies: See [[Code Reviews]] for more information.
- General Courtesies: squash typos/bugfixes out of intermediate commits
- Code documentation policies
    - Do comments exist and describe the intent of the code?
    - Are all functions commented?
    - Is any unusual behavior or edge-case handling described?
    - Is the use and function of third-party libraries documented?
    - Are data structures and units of measurement explained?
    - Is there any incomplete code? If so, should it be removed or flagged with a suitable marker like ‘TODO’?

# Code formatting
New code submitted in pull requests should be neat and have a uniform formatting. To help with this, one can use the [ClangFormat](http://clang.llvm.org/docs/ClangFormat.html) tool that comes with the LLVM Clang compiler. It can be used as a command-line file processor, or it can integrate with most editors.

        $ clang-format -style=file <source.cpp>

This will automatically use the `.clang-format` configuration file included with the QMCPACK source code.

Some things aren't handled by ClangFormat. Here are some more general guidelines:
- There should be no commented out code
- Variable/function/class names should be self-documenting

# Release process
(TODO)

# Issue handling 
(TODO) how to assign and close? e.g. issue fixer should not close, to force a doublecheck