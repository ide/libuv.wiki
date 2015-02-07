```
# Fetch the latest release
git fetch upstream

# Update the branches to upstream (optional)
git rebase upstream/master master
git rebase upstream/v1.x v1.x
git push --all

# Edit the version in libuv.podspec so that it is up-to-date
git rebase upstream/master cocoapod
emacs libuv.podspec
git commit --amend -C HEAD -- libuv.podspec
git push -f

# Publish a new tag with the podspec
git checkout <tag>
git cherry-pick cocoapod
git tag <tag>-cocoapod
git push origin <tag>-cocoapod

# Publish the CocoaPod
pod trunk push
```
