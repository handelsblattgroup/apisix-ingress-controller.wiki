This is Handelsblatt's version of apisix-ingress-controller, usually based on the latest stable version with patches applied early.

The branch layout is as follows:

- `hmg-base-fork` usually points to the release commit of the upstream
- `hmg` is the current fully-merged branch, *history may be rewritten*
- `patches/*` contain features that have been cherry-picked to be based on `hmg-base-fork` (current or prior)

### Making a patch

```
# create a new branch based on hmg-base-fork
# this is required to not merge all other work between stable release and fork point
git switch hmg-base-fork
git switch -c patch/ingress-tls-fix

# make sure you have run "fetch" on the upstream where the feature branch resides
git remote add revolyssup https://github.com/Revolyssup/apisix-ingress-controller.git
git fetch revolyssup

# pick the merge-base (NOT the first commit) and last commit in a feature branch; or the commits the branch doesn't have yet
# the first commit will not be cherry-picked
git cherry-pick bca0d1da5e0d721ff7c94555821db55dd2659504..c33fd1789458dc618cc78a740fbfd6ef1eb99a47

# and push the branch
git push origin HEAD
```

### Making a patched version

This repo builds images from the `hmg` branch

This is how you build a fresh one:

```
# switch to branch and reset it
git switch hmg
git reset --hard hmg-base-fork

# for each feature branch, stage a squash merge
# credit the author of the PR, you can find them in the git log for the feature branch
git merge --squash patch/ingress-tls-fix
git commit --author "Ashish Tiwari <ashishjaitiwari15112000@gmail.com>"

# and force push
git push origin HEAD -f
```