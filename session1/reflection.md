a) Q1. Why is a commit history useful when maintaining software?

A commit history is useful because it allows developers to track changes made to a project over time. For example, if a bug appears after updating a feature, I can check my previous commits to identify which changes might have caused the problem. I can also refer to the commit messages to understand what was changed and why. This makes debugging and maintaining software easier.

b) Q2. Explain the difference between Git and GitHub, using your two repositories as examples.

Git is a version control system that tracks changes in files and manages different versions of a project on my computer. GitHub is an online platform that stores Git repositories and allows developers to collaborate. For example, I used Git to manage changes in my exercise repository 'skill-introduction' and 'scm-lab-evidence'. I used GitHub to store these repositories online and access them remotely.

c) Q3. What risk does working on a branch and using a pull request reduce?

Working on a separate branch reduces the risk of introducing unfinished or incorrect changes directly into the main branch. A pull request allows other developers to review the changes before they are merged. This helps identify mistakes or bugs earlier. It also prevents changes from affecting the main version of the project without proper review.

d) Q4. State which of your commands changed only your computer and which changed GitHub.

Commands such as 'git add', 'git commit', 'git switch', 'git restore', and 'git clone' mainly affect the ocal computer. Commands such as 'git push' send my committed changes to GitHub, while 'git pull' downloads and integrates updates from GitHub into the local repository. Therefore, Git commands can manage changes locally, while commands involving communication with the remote repository can update or retrieve changes from GitHub.

--Part 1 -Learn the concepts---

Repository - Project folder with its full history

Working tree (working directory) - the files that you see, open and edit
 
Staging area (index) - a place to prepare and choose changes for the next commit

Commit - a saved record/snapshot of changes made to the project with message, author and date

Branch - parallel version of the repository / movable pointer to a line of commits for parallel work

Merge - combining changes from one branch to another branch

Remote - a copy of repository on another server

Push/pull/clone - upload commits / download and integrate commits / copy a remote repository for the first time