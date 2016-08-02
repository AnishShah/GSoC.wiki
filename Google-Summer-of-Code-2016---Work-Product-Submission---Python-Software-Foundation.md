# Work Product Submission

## Old way to contribute

The current development process is very complicated for core developers. When an external contributor uploads a patch for a certain issue, the core developer needs to download the patch and then apply the patch and run the tests manually to make sure it works properly. Also, the core developers review the code on the forked version of Rietveld code review tool which is not being maintained. Once the patch is correct, the changes are committed manually. This is a manual and burdensome process for core developers.

![Old way](https://github.com/AnishShah/GSoC/blob/master/old.png)

## New way to contribute

The main aim of my project was to automate and simplify the development process for contributors and core developers by integrating GitHub. Using GitHub Pull Requests, unit tests and coverage can be run automatically using bots like Travis, Codecov, etc. If the PR is good, then it can be merged by just clicking a button.

![New way](https://github.com/AnishShah/GSoC/blob/master/new.png)

***
There will be two ways of linking a GitHub Pull Request to an issue on http://bugs.python.org/

1. **Manually submit a link to GitHub PR on b.p.o**: Paste the link to the new pull request in the newly-added field "Github PR" on issue page. 

![Manual](https://github.com/AnishShah/GSoC/blob/master/manual.png)

2. webhook
3. auto conversion patch to PR



***
1. Add a GitHub PR field on issue's page - http://psf.upfronthosting.co.za/roundup/meta/issue586
2. Link GitHub PR in issue comments - http://psf.upfronthosting.co.za/roundup/meta/issue587
3. GitHub webhooks - http://psf.upfronthosting.co.za/roundup/meta/issue589
4. PR status on issue's page - http://psf.upfronthosting.co.za/roundup/meta/issue590
5. PR comments on bpo - http://psf.upfronthosting.co.za/roundup/meta/issue592
6. Convert patches to PR - http://psf.upfronthosting.co.za/roundup/meta/issue600

***

Order of patch