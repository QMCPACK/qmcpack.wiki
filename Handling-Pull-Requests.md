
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