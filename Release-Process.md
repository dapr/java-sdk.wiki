*Release behaviors:*
1. Push commit to master branch: POM version includes `-SNAPSHOT` suffix. No release to snapshot nexus repository - User should test their pkg on their local machine
2. Push commit to release-* branch: POM version includes `-SNAPSHOT` suffix. Release `*-SNAPSHOT` to nexus snapshot repository - which allows us to validate the final change before publishing final build
3. Push commit with version tag: POM version does not have`-SNAPSHOT` suffix. Release `x.y.z` to nexus central repository

*Release steps:*
1. Create `release-x.y` branch from master and push to origin
2. CI will build SNAPSHOT pkgs to snapshot repository
3. Validation + endgame
4. Remove snapshot suffix by using mvn command
```
mvn versions:set -DnewVersion=x.y.z
mvn versions:commit
```
5. Push the change to `release-x.y`
```
git commit -m "Release x.y.z" -a
git push origin release-x.y
```
6. Create version tag and push it
```
git tag v{x.y.z}
git push origin --tags
```
7. CI will release final build to central repository
8. Increase pkg version in master branch
```
git checkout master
git pull
git checkout -b next-release
mvn versions:set -DnewVersion=x.y.z-SNAPSHOT
mvn versions:commit
git commit -m "Prepare next-release" -a
git push origin next-release
```
9. Create PR from next-release to master branch