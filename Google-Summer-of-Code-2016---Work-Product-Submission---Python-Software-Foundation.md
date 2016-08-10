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

2. **Automatically link GitHub PR using keywords**: If keywords like "fixes" followed by issue number is used in PR title/body, then it is automatically linked to that issue on b.p.o. For example, "fixes bpo123" will link PR to issue 123 on http://bugs.python.org

     ![pr](https://github.com/AnishShah/GSoC/blob/master/pr.png)
     ![New way](https://github.com/AnishShah/GSoC/blob/master/new.png)    

3. **Auto conversion of patch file to GitHub Pull Request**: Submit a patch file like same old way and it will be converted to a GitHub PR automatically.



***
I have created six patches for this project. Below are the detailed description and links to the patches

1. **Add a GitHub PR field on issue's page** ([issue586](http://psf.upfronthosting.co.za/roundup/meta/issue586))

   **Status**: Complete

   **Description**: 1st way to contribute   

2. **Link GitHub PR in issue comments** ([issue587](http://psf.upfronthosting.co.za/roundup/meta/issue587))

   **Status**: Complete

   **Description**:

   // put screenshot

3. **GitHub webhooks** ([issue589](http://psf.upfronthosting.co.za/roundup/meta/issue589))

   **Status**: Complete

   **Description**: 2nd way to contribute

4. **PR status on issue's page** ([issue590](http://psf.upfronthosting.co.za/roundup/meta/issue590))

   **Status**: Complete

   **Description**:

5. **PR comments on b.p.o** - ([issue592](http://psf.upfronthosting.co.za/roundup/meta/issue592))

   **Status**: In Progress

   **Description**:

6. **Convert patches to PR** - ([issue600](http://psf.upfronthosting.co.za/roundup/meta/issue600))

   **Status**: In Progress

   **Description**: 3rd way to contribute

***

### Order of applying patches

I have contributed to two main repositories - [python-dev](https://hg.python.org/tracker/python-dev/) and [roundup](https://hg.python.org/tracker/roundup/). I have created a table below to tell which issue contains patches for which repo. The patches need to be applied from top to bottom.

|                      python-dev                                 |                            roundup                              |
|-----------------------------------------------------------------|-----------------------------------------------------------------|
|[issue586](http://psf.upfronthosting.co.za/roundup/meta/issue586)|                                                                 |
|[issue587](http://psf.upfronthosting.co.za/roundup/meta/issue587)|                                                                 |
|                                                                 |[issue589](http://psf.upfronthosting.co.za/roundup/meta/issue589)|
|[issue590](http://psf.upfronthosting.co.za/roundup/meta/issue590)|[issue590](http://psf.upfronthosting.co.za/roundup/meta/issue590)|
|                                                                 |[issue592](http://psf.upfronthosting.co.za/roundup/meta/issue592)|
|[issue600](http://psf.upfronthosting.co.za/roundup/meta/issue600)|                                                                 |
