# Sub organisation Info

The following proposal is for **Core Python** sub organisation. I wish to work on **Roundup** project.

# Student Info

* **Name**: Anish Shah
* **Email**: shah.anish07@gmail.com
* **IRC**: anishshah
* **Python Issue Tracker**: anish.shah
* **GitHub**: [AnishShah](http://github.com/anishshah)
* **Blog**: http://anishshah.co
* **Timezone**: IST (UTC +5:30)
* **Mobile Number**: +91-9821735835

# Contribution to Core Python

* **(Merged)** `cookies module allows commas in keys` [(Issue 26302)](http://bugs.python.org/issue26302)
* **(Merged)** `DeprecationWarning for PEP 479 (generator_stop)` [(Issue 26136)](http://bugs.python.org/issue26136)
* **(Merged)** `The Py_InitModule functions no longer exist, but remain in the docs` [(Issue 12484)](http://bugs.python.org/issue12484)
* **(Unmerged)** `unittest assertEqual difference output foiled by newlines` [(Issue 24780)](http://bugs.python.org/issue24780)
* **(Closed)** `test_regrtest fails because 'sys' is not imported.` [(Issue 25346)](http://bugs.python.org/issue25346)

# Project Info

## Core Python: Roundup

### Overview

The current Python's development process is very complicated for core developers. When an external contributor uploads a patch for a certain issue, the core developer needs to download the patch and then apply the patch and run the tests manually to make sure it works properly. Also, the core developers review the code on the forked version of Rietveld code review tool which is not being maintained. Once the patch is correct, the changes are committed manually. This is a manual and burdensome process for core developers.

On 1st January 2016, Brett Cannon decided to migrate from Mercurial on hg.python.org to Git on GitHub. (Ref [1])

Github allows us to use Continuous Integration and test coverage bots in Pull Requests. Now, the core developers can review the patch and also check the output bots. They can merge the pull request if the patch is correct. This automates most of the work which the core developers currently do manually.

### Execution

Ref [4], [5]

#### Git/Github integration

**Converting patches to pull requests**: 

When an external contributor submits a patch, it should trigger an asynchronous call. This asynchronous call should commit the patch, push to Github and open a pull request. Here is my rough implementation using Git CLI and Github API.

1. Once a patch is submitted, create a new branch for the same.
   ```
   $ git checkout -b <branch-name>
   ```

2. Apply the patch file on the new branch. If this command fails due to erroneous file, then it should post a comment on the issue tracker about the erroneous patch file.
   ```
   $ git apply <patch-file>
   ```

3. Commit the patch. We can use the `--author` option to change the author credentials to the contributor who submitted the patch. 

   ```
   $ git commit -m "<commit-message"> --author="<contributor details>"
   ```

4. Push the new local branch to remote repository.
   ```
   $ git push <remote-url> <branch-name>
   ```
5. Use Github API to create a new pull request[2]. Sample HTTP Post request:

   ```
   POST https://api.github.com/repos/python/cpython/pulls
   Authorization: <Oauth>
   Content-Type: application/json
   {
       "title": "issue <number>: <description>",
       "body": "Fixes issue <number>",
       "head": "<branch-name>",
       "base": "default",
   }
   ```

Note: We can also use hub by Github (Ref [6]) to create a pull request from the local clone.

**Pull Request List**:

After creating a pull request, the Github API Response contains data about the new pull requests like PR number, state, URL, etc. We can use the response data to display pull request list on the issue tracker. If a PR is merged/closed, then the status can be updated using a bot.

**Github bots**:

1. **Maintain a linear history for commit**: Currently, Github's workflow does not support a linear history. It adds a "merge commit" when a pull request is merged. Therefore, a bot should be used to fast-forward and rebase the pull request and commit against a list of branches like (2.7, 3.5, default).

   ```
   $ git checkout <branch-name>
   $ git rebase default
   $ git checkout default
   $ git merge <branch-name>
   ```

2. **Conditional auto-closing of issues when PR is merged**: The bot should close the issue on bugs.python.org once a PR is merged on Github. We need to use Roundup to update the status of the issue.

3. **CLA enforcement bot**: Brett Cannon has developed a CLA enforcement bot (Ref [3]). We need to integrate it into the repository. The bot should also add a label "CLA: yes/no" to each pull request.

4. **CI and test coverage bots**: During the community bonding period, we can decide which CI (Travis/Codeship) and test Coverage bots (Codecov/coveralls) we need to use. Then, I can integrate it during the GSoC period.

**Auto-generated Links**:

Make changes in [local_replace](https://hg.python.org/tracker/python-dev/file/tip/extensions/local_replace.py) to:

1. update cs ids links to point to https://hg.python.org/lookup
2. update path links to point to GitHub
3. add links to pull requests on GitHub when "PR num" or "pull request num" are used in messages

This is a simple change. We just need to add or update certain regex in the file and also the URL.

**Patch related improvements**:

1. Determine what files are affected by the patch:
   We can parse the patch file to determine which modules are affected. Symbols like `---` and `+++` are used in front of the filenames that are changed. We can use these symbols to get a list of files that are changed.

   ```
   diff -r 39a709f1ca3a Doc/faq/extending.rst
   --- a/Doc/faq/extending.rst	Sat Dec 05 00:27:11 2015 -0800
   +++ b/Doc/faq/extending.rst	Tue Dec 15 00:55:33 2015 +0530
   @@ -247,20 +247,6 @@
   ```

2. Determine if the patch contains tests, docs, Misc/NEWS entry, Misc/ACKS, What's New:
  Same as above, we can use the parser to determine whether the patch contains tests, docs, Misc/NEWS entry, etc.

3. Determine if the patch contains trailing whitespace or PEP 8 violations: After applying the patch, we can check for PEP8 violations on the list of files detected by the above patch parser.

A bot can also be made to auto-comment on the issue tracker or Github pull request with PEP8 violations. Also, a label can be added to Pull requests once we determine the files changed.

### Timeline

**Community Bonding**

During the community bonding period, I will get familiar with the tracker codebase. Also, I would like to use this period to make some decisions regarding which bot should we use for CI and tests coverage. And, whether we should use hub (Ref [6]) for creating pull requests from local branch.

**Week 1, 2, 3, 4**

In this period, I'll mainly focus on converting the patches to pull requests. Towards the end of this period, I will be creating the pull request list on the issue tracker.

**Week 5, 6, 7**

I will work on Github bots during this period. In the start, I will work on bots for maintaining the linear history and conditional auto-closing of the issue. Towards the end, I will work on integrating CLA enforcement bot and CI/Test Coverage bots. 

**Week 8, 9, 10**

I'll work on auto-generated links (improvements in `local_replace.py`) and patch-related improvements mentioned above.

**Week 11, 12**

Catch up time
* I'll use this period towards merging unmerged work
* I'll make changes in docs as mentioned in PEP 0512.


# Other commitments

* My exams get over on 29th April, after which our vacation starts. 

* I have no other plans for summer and I can contribute full-time for 40+ hours per week.

* I'm in the final semester of my college which ends on 15th May. I have no other commitments till October 2016. So, I would work on my projects even after GSoC period.

# Extra information

* Resume: [Link](http://anishshah.co/Resume.pdf)

* University Info:
   * Name: [VJTI, Mumbai, India](http://vjti.ac.in)
   * Degree: Bachelor of Technology, Information Technology
   * Graduation Date: May, 2016

* Other contact info:
   * Twitter: @ImAnishShah

# References

1. [[core-workflow] We will be moving to GitHub](https://mail.python.org/pipermail/core-workflow/2016-January/000345.html)

2. [Github API: Create a pull request](https://developer.github.com/v3/pulls/#create-a-pull-request)

3. [brettcannon/knights-who-say-ni](https://github.com/brettcannon/knights-who-say-ni)

4. [PEP 0512](https://www.python.org/dev/peps/pep-0512/#notifying-issues-of-pull-request-comments)

5. [Tracker Development Planning](https://wiki.python.org/moin/TrackerDevelopmentPlanning)

6. [hub by Github](https://github.com/github/hub)