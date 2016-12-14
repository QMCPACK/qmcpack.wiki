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

### things to be automated
These could be automated on the server side (more robust but more CI resources), or on the developer/IDE side.

- test coverage
- copyright information
- code formatting
