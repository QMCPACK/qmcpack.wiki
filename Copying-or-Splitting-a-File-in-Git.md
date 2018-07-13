## Maintain the history to best effort
When a file is copied in the same directory this [git mv trick](https://stackoverflow.com/a/44036771) keeps git blame simple, i.e. no extra switches are required. 

When using this trick only the "original" file gets the full log without a switch.

However if a file is moved to a different directory generally you will need to use some extra git magic to regain your log and file history.

## History appears lost?  What to do
Git is better than this and in general the above trick is to placate those of us that grew up with "file" based history like in SVN and CVS.

```shell
git log --follow <file>
git blame -C -M <file>
```
