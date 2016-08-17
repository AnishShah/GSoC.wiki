# Work Product Submission

## Old way to contribute

The current development process is very complicated for core developers. When an external contributor uploads a patch for a certain issue, the core developer needs to go through several steps in order to apply the patch, these are:

1. download the patch from [bugs.python.org](http://bugs.python.org).
2. apply the patch locally.
3. run the tests manually to make sure it works properly.
4. push the change to the central repository. 

Prior to that lengthy submission process, code review is done on the forked version of [Rietveld](https://github.com/rietveld-codereview/rietveld) which is not being maintained anymore. Only when the patch is correct, the changes are 
committed as described before. 

This process is manual, burdensome and requires a lot of time and attention from the core developers.


![Old way](https://github.com/AnishShah/GSoC/blob/master/old.png)

## New way to contribute

[PEP 512](https://www.python.org/dev/peps/pep-0512/) outlines the process of migrating CPython source code from [mercurial](https://hg.python.org/cpython) to Git. With this new process, Python core development team is hoping to improve the patch submission process significantly. The main aim of my project was to introduce more automation around the integration between [roundup](https://hg.python.org/tracker/roundup/) and GitHub. GitHub will be used only for hosting the source code and submitting patches, although patches submitted through roundup will still be accepted. However, Rietveld will no longer be used to review the submitted patches. The patches will be automatically converted to a GitHub PR where the core contributors will review the patch. More about it below.

![New way](https://github.com/AnishShah/GSoC/blob/master/new.png)
***

I have contributed to two main repositories for this project - [roundup](https://hg.python.org/tracker/roundup/) and [python-dev](https://hg.python.org/tracker/python-dev/)

**python-dev** - This project has all the front-end (HTML, CSS, JS) files, database schema file and logics to validate data coming from the front-end. For front-end, we are using a templating language called Template Attribute Language (TAL) to generate dynamic HTML pages.

**roundup** - This project basically starts a server which accepts HTTP requests and sends a response. It also renders HTML files from "python-dev" and starts the database connection.

***
There will be three ways of linking a GitHub Pull Request to an issue on http://bugs.python.org/

#### 1.  Manually submit a link to GitHub PR on b.p.o

Paste the link to the new pull request in the newly-added field "Github PR" on issue page.
![Manual](https://github.com/AnishShah/GSoC/blob/master/manual.png)

#### 2. Automatically link GitHub PR using keywords

If keywords like "fixes" followed by issue number are used in PR title/body, then it is automatically linked to that issue on b.p.o. For example, "fixes bpo123" will link PR to issue 123 on http://bugs.python.org

![pr](https://github.com/AnishShah/GSoC/blob/master/pr.png)
![New way](https://github.com/AnishShah/GSoC/blob/master/new.png)    

#### 3. Auto conversion of patch file to GitHub Pull Request

Submit a patch file like same old way and it will be converted to a GitHub PR automatically.



***
I have created six patches for this project. Below are the detailed description and links to the patches

1. **Add a GitHub PR field on issue's page** ([issue586](http://psf.upfronthosting.co.za/roundup/meta/issue586))

   **Status**: Complete

   **Description**: This patch is to add [the first way](#1--manually-submit-a-link-to-github-pr-on-bpo) of submitting the pull request. As you can see from the screenshot, we need to add a new input box which accepts a GitHub PR link. Therefore, in this patch, I have made changes in three files in **python-dev** repo -
   1. **html/issue.index.html**: A new input box to accept input for GitHub URL and a table to show linked PRs.
   2. **schema.py**: A new table to save the submitted PR URL.
   3. **detectors/pull_request.py**: Validator to check if it's a correct GitHub PR URL. 

2. **Link GitHub PR in issue comments** ([issue587](http://psf.upfronthosting.co.za/roundup/meta/issue587))

   **Status**: Complete

   **Description**: Once the contributors start submitting pull requests, we would start referencing these PRs in the comments. So naturally, we would want to automatically link this reference to GitHub URL. To understand clearly, look at the screenshot below. The string "PR 123" is automatically linked.

    ![github-link](https://github.com/AnishShah/GSoC/blob/master/github-link.png)
    
    For this feature, I need to apply the regex to the comment string. If I find a match, then I need to enter the anchor tag  pointing to the GitHub URL. These changes are included in **extensions/local_replace.py** in **python-dev** repo.

3. **GitHub webhooks** ([issue589](http://psf.upfronthosting.co.za/roundup/meta/issue589))

   **Status**: Complete

   **Description**: Next, we discussed [the second way](#2-automatically-link-github-pr-using-keywords) of submitting the pull request. For this, we have used GitHub webhooks. So, I would suggest you to first read the documentation of [GitHub webhooks](https://developer.github.com/webhooks/) if you are not familiar with it. Whenever an event (for eg. open a new PR) occurs on GitHub, it sends an HTTP POST request to a configured URL. Therefore, we need to create an endpoint on b.p.o server which accepts these HTTP POST requests from GitHub, which can be done in **roundup** project. First, we define an endpoint in **roundup/cgi/client.py** and create a handler to handle all the requests coming to this endpoint in **roundup/pull_request.py**. We need to verify few things while handling these requests, these are:
   1. check if the incoming request is a **HTTP POST** request.
   2. check if the content type is **application/json**.
   3. check if the event header **X-GitHub-Event** is present.
   4. check if the request is really from GitHub and not an attacker using signatures
   
   Once the request is verified, we need to find the issue id referenced in PR title/body or PR comments using regex. We then add the PR URL to the database table created before.

4. **PR status on issue's page** ([issue590](http://psf.upfronthosting.co.za/roundup/meta/issue590))

   **Status**: Complete

   **Description**: We would also like to show the state (open, closed or merged) of the pull requests as you can see in the screenshot [above](#2-automatically-link-github-pr-using-keywords). Therefore, I added one more column **state** in the table created in [issue586](http://psf.upfronthosting.co.za/roundup/meta/issue586), that is, in **python-dev** repo. 

 If you read the documentation of [pull request event](https://developer.github.com/v3/activity/events/types/#pullrequestevent), then you will come to know that the payload contains information about the state of pull request too. Therefore, in extension to the previous patch, I need to add one more method **handle_state** which gets this information from payload and updates the database. 

5. **PR comments on b.p.o** - ([issue592](http://psf.upfronthosting.co.za/roundup/meta/issue592))

   **Status**: Almost complete

   **Description**: The idea behind this patch is to notify people on the nosy list about the work on GitHub PR. Some people might be subscribed to an issue on b.p.o, but not to the pull request. Therefore, we would like to post few of GitHub comments on b.p.o. so that everyone can know what is happening. But not all comments, as that would create a lot of duplicate emails for people who are subscribed to both. So finally, it was decided to post GitHub comments (along with who posted it and the link to PR) on b.p.o, only if there was no other activity for last **N** minutes. You can check the email thread [here](https://mail.python.org/pipermail/core-workflow/2016-July/000644.html).
    
    There are two types of comments for pull request -
    1. Diff/review comments - [pull_request_review_comment](https://developer.github.com/v3/activity/events/types/#pullrequestreviewcommentevent)
    2. issue comments - [issue_comment event](https://developer.github.com/v3/activity/events/types/#issuecommentevent)

    Once you get a request for any of the above two events, you need to first check if the pull request is linked to any b.p.o issue. If it is linked, then we need to retrieve the comment from payload and insert it into the database. This patch is an extension to above two patches ([issue589](http://psf.upfronthosting.co.za/roundup/meta/issue589) and [issue590](http://psf.upfronthosting.co.za/roundup/meta/issue590))

6. **Convert patches to PR** - ([issue600](http://psf.upfronthosting.co.za/roundup/meta/issue600))

   **Status**: In Progress

   **Description**: This patch addressed the [last and final way](#3-auto-conversion-of-patch-file-to-github-pull-request) to contribute. Before going ahead, you need to make sure that you have installed git on your server and you have an Authorization Token setup to use GitHub API. 

   Once the contributor uploads the patch, you need to follow a Git workflow. The steps are:
   1. Get the python version which is affected by the issue and check out a new branch from that.
   2. Apply the patch on the new branch.
   3. Add, commit and push the new branch to GitHub.
   4. Delete the branch.

   After the repository is pushed to GitHub, use GitHub API to create a new pull request against the python version (which is affected by the issue)

***

### Order of applying patches

I have contributed to two main repositories - [python-dev](https://hg.python.org/tracker/python-dev/) and [roundup](https://hg.python.org/tracker/roundup/). I have created a table below to tell which issue contains patches for which repo. The patches need to be applied from top to bottom.

|                      python-dev                                 |                            roundup                              |
|-----------------------------------------------------------------|-----------------------------------------------------------------|
|[issue586](http://psf.upfronthosting.co.za/roundup/meta/issue586)|                                                                 |
|[issue587](http://psf.upfronthosting.co.za/roundup/meta/issue587)|                                                                 |
|                                                                 |[issue589](http://psf.upfronthosting.co.za/roundup/meta/issue589)|
|[issue590](http://psf.upfronthosting.co.za/roundup/meta/issue590)|[issue590](http://psf.upfronthosting.co.za/roundup/meta/issue590)|
|[issue592](http://psf.upfronthosting.co.za/roundup/meta/issue592)|[issue592](http://psf.upfronthosting.co.za/roundup/meta/issue592)|
|[issue600](http://psf.upfronthosting.co.za/roundup/meta/issue600)|                                                                 |
