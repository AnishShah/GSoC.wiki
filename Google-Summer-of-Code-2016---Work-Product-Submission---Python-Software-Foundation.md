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

1. **Add a GitHub PR field on issue's page** ([link](http://psf.upfronthosting.co.za/roundup/meta/issue586))

   **Status**: Complete

   **Description**: 

2. **Link GitHub PR in issue comments** ([link](http://psf.upfronthosting.co.za/roundup/meta/issue587))

   **Status**: Complete

   **Description**:

3. **GitHub webhooks** ([link](http://psf.upfronthosting.co.za/roundup/meta/issue589))

   **Status**: Complete

   **Description**:

4. **PR status on issue's page** ([link](http://psf.upfronthosting.co.za/roundup/meta/issue590))

   **Status**: Complete

   **Description**:

5. **PR comments on b.p.o** - ([link](http://psf.upfronthosting.co.za/roundup/meta/issue592))


   **Status**: In Progress

   **Description**:

6. **Convert patches to PR** - ([link](http://psf.upfronthosting.co.za/roundup/meta/issue600))

   **Status**: In Progress

   **Description**:

***

Order of patch