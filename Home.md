Welcome to the netbox-dns wiki!

NetboxDNS Release Process

## 1. First: Sync repo

Go to github and sync your fork and wait for CI/CD pass.

## 2. First check

Check status, branchs and remotes.

Make sure there is no local commit pushed.

```
git status
git remote -v
```

## 3. Check Branch and Pull

Make sure you are in `main` branch

```
git branch -v
```

If not:

```
git checkout main
```

Then pull changes

```
git pull
```

Check commit hash and message:

```
git log
```

## 4. Create Release Branch

Create release branch.

```
git checkout -b "release-0.X.X"
```

For example: for release 0.20.0 use this: `release-0.20.0`

Check release number for typing.

Change version number in these files:

```
pyproject.toml
netbox_dns/__init__.py
netbox_dns/tests/test_netbox_dns.py
```

Check all version numbers equal and correct!

Commit and push to your fork

```
git commit -m "Prepare for release 0.X.X"
git push
```

Then wait for CI/CD to complete, create MR and merge! Then wait for CU/CD.

## 5. Prepare Relese

First sync github fork! Make sure `auroraresearchlab/netbox-dns` and `hatsat32/netbox-dns` repo commits are equal.

Update your local repo:

```
git branch -v
git checkout main
git pull
```

Check your commit and remote are equal:

```
git log
```

Create release tag. if you want to sign tag please add `-s` flag:

```
git tag -a 0.X.X -m "Release 0.X.X"
git tag -s -a 0.X.X -m "Release 0.X.X"
```

Push release:

```
git push upstreamssh 0.X.X
```

Wait for CI/CD to complete. Check "Draft Release".

## 5. Publish Relese

Mahe your changes in draft release. Dont forget to add changes.

Publish release and check PYPI.

Netbox DNS PYPI: https://pypi.org/project/netbox-dns/
