## Release behaviors by GitHub Actions

1. Push commit to `master` branch
   - maven pom version includes `-SNAPSHOT` suffix
   - No release to snapshot nexus repository - User should test their pkg on their local machine
2. Push commit to `release-*` branch
   - maven pom version includes `-SNAPSHOT` suffix
   - Release `*-SNAPSHOT` to nexus snapshot repository allowing us to validate the final change before publishing final build
3. Push commit with version tag(vX.Y.Z): 
   - maven pom version MUST NOT have`-SNAPSHOT` suffix
   - Release `X.Y.Z` to nexus central repository

# Release steps

1. Create `release-X.Y` branch from master and push
```
git checkout master
git checkout -b release-X.Y
git push origin release-X.Y
```
2. [GitHub Actions](https://github.com/dapr/java-sdk/actions?query=workflow%3ABuild) will build SNAPSHOT pkgs to [Nexus OSS snapshot repository](https://oss.sonatype.org/)
3. Test snapshot build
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