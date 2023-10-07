Welcome to the wrestic-bkp wiki!

## Deployment
### Changelog
Use [hallmark](https://github.com/vweevers/hallmark) to generate a new changelog entry
```bash
# New minor version
hallmark cc add minor

# New patch version
hallmark cc add patch
```
Manually adjust `CHANGELOG.md` content to make notes of new version change

### Caution
- Update script's `_VERSION` variable to new version value

## Release
Version tagging
```bash
git tag -a vX.Y.Z
```
tag message
```
Version X.Y.Z

- Update detail 1
  - Update detail 1-1
  - Update detail 1-2
- Update detail 2
```
push to remote
```bash=
git push origin vX.Y.Z
```
Delete local tag
```bash=
git tag -d vX.Y.Z
```
Delete remote tag
```bash=
git push --delete origin vX.Y.Z
```