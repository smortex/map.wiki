## Using the repo

The author use the following to manage a community maps: the smortex/map repo is cloned a single time to a working directory, the `main` branch is checkout.

For each fork they have a feature branch, e.g. for the ACME community, an `acme` branch.  In the ACME organizaion, they fork the repo, and after the initial setup of the fork, add a `acme` branch to their working repo that point to the `gh-pages` branch of the fork:

```
git remote add acme <url-of-the-repo>
git fetch acme
git checkout -b acme acme/gh-pages
```

## Updating a fork

If your fork has a `main` branch, sync it with the `main` branch of this repository.  The easiest way is to use the GitHub UI: on your fork repository:
1. select the `main` branch (it should **NOT** be the default branch). GitHub will show "This branch is XX commits behind smortex/map:main." (a different message indicate there is an issue, do not proceed);
2. click Sync Fork / Update branch.

Now, you need to merge the main branch into the feature branch:

```
git checkout main
git pull                    # Fetch latest modifications from the main branch
git checkout acme
git pull                    # Fetch latest modifications form the community map
git merge main
git push acme HEAD:gh-pages # `git push` alone will fail and tell you to run this
```