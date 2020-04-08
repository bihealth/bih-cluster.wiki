**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# cubit release SOP

## prerequisites

1. [ ] finish all issues for that milestone
2. [ ] make sure that the current github checkout compiles
3. [ ] announce new cubit release 2 working days in advance
    - [ ] [Template email new cubit version announcement](Template-email-new-cubit-version-announcement)
4. [ ] be available the next working day after release in case of issues
5. [ ] have a guest account available (only in group `cubiguest`!)

## github

1. [ ] change `VERSION` file from `work_in_progress` to new version
2. [ ] complete `RELEASES.md`
	- [ ] change header to new version
	- [ ] all changes included?
3. [ ] complete `README.md` and [wiki](home)
	- [ ] new tools added in list?
	- [ ] static_data section updated?
4. [ ] draft a new tag for that version in github
    - [ ] copy text from `RELEASES.md`

## compile and install tools

1. [ ] update github checkout on local machine
2. [ ] compile newest version on local machine in docker image
3. [ ] `rsync` to cluster: `rsync -avP X.X.X /fast/projects/cubit`

## compile and install static_data

1. [ ] update github checkout on cluster
2. [ ] compile static_data
3. [ ] remove `X.X.X/tmp` dir
3. [ ] remove write access, add read access: `chmod a-w+r+X -R X.X.X` (~ 1h)

## test

1. [ ] check if you use the latest versions of the tools tested!
2. [ ] run the test script from your account
3. [ ] run the test script from guest account

## github II

1. [ ] release tagged version in github

## finalize installation

1. [ ] set current link: `ln -sfn X.X.X current`
2. [ ] send an email to mailinglist
    - [ ] [Template email new cubit version release](Template-email-new-cubit-version-release)
    - [ ] copy important parts from `RELEASES.md`

## fallback

The fallback strategy should be to reset the link to a working version (normally the one we switched from).

```
cd /fast/projects/cubit
ln -sfn X.X.X current
```

## prepare new release

1. [ ] change `VERSION` to `work_in_progress`
2. [ ] edit `RELEASES.md` by adding skeleton for new `work_in_progress`
    - [ ] [Template cubit changelog](Template-cubit-changelog)
