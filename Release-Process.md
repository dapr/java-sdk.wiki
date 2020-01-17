## Release behaviors by GitHub Actions

1. Push commit to `master` branch
   - maven pom version includes `-SNAPSHOT` suffix
   - Push snapshot package to nexus repository
2. Push commit to `release-X.Y.Z` branch
   - maven pom version includes `X.Y.Z.RCx` suffix
   - Release `X.Y.Z.RCx` to nexus snapshot repository
3. Push commit with version tag(vX.Y.Z): 
   - maven pom version MUST NOT have`-SNAPSHOT` suffix
   - Release `X.Y.Z` to nexus central repository

## Release steps

1. Create `release-X.Y` branch and push
```
git checkout -b release-X.Y

mvn versions:set -DnewVersion=X.Y.Z.RCx
mvn versions:commit

git commit -m "Release X.Y.Z.RCx" -a
git push origin release-X.Y
```

2. Tag RC version (vX.Y.Z.RCx)
```
git tag vX.Y.Z.RCx
git push origin --tags
```

3. [GitHub Actions](https://github.com/dapr/java-sdk/actions?query=workflow%3ABuild) will build and publish RC pkgs to [Nexus OSS repository](https://oss.sonatype.org/)
4. Test RC builds and fix all regression and repeat step 2
5. Remove suffix by using mvn command
```
mvn versions:set -DnewVersion=X.Y.Z
mvn versions:commit
```
6. Push the change to `release-X.Y`
```
git commit -m "Release X.Y.Z" -a
git push origin release-X.Y
```
7. Create version tag and push it
```
git tag vX.Y.Z
git push origin --tags
```
8. CI will release final build to central repository

## Preparing next release

1. Increase pkg version in master branch
```
git checkout master
git pull
git checkout -b next-release
mvn versions:set -DnewVersion=X.Y.Z-SNAPSHOT
mvn versions:commit
git commit -m "Upgrade the version to X.Y.Z-SNAPSHOT" -a
git push origin next-release
```
2. Create PR from `next-release` branch to `master` branch