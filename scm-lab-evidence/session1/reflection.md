# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?
A commit history records every change made to a project, together with who made it, when, and why (the commit message). This is useful in maintenance because when a bug appears, I can look back through the history to find which change introduced it, instead of guessing. For example, if something went wrong after my "Add .gitignore" commit, I could use `git log --oneline` to see the order of my commits and `git diff` to compare what changed between them. I could then go back to the last working version or fix only the change that caused the problem. Without a history, I would only have the latest files and no record of how they got that way.

## Q2. Explain the difference between Git and GitHub
Git is the version control program that runs on my own computer, while GitHub is an online service that stores Git repositories and adds collaboration features such as pull requests. My scm-lab-evidence repository shows this clearly: I created it with `git init` and made all my commits locally using Git on my Mac, without needing GitHub at all. Only later did I connect it to GitHub with `git remote add` and upload it with `git push`. My exercise repository (skills-introduction-to-github) was the opposite, because I worked on it entirely in the GitHub website, using branches and a pull request in the browser.

## Q3. What risk does working on a branch and using a pull request reduce?
Working on a branch keeps my changes separate from main, so main stays in a working, stable state while I am still making changes. If I edited main directly, a mistake or unfinished work would immediately affect everyone using the project. In the GitHub Skills exercise I worked on the branch [my-first-branch] and opened pull request [#1], which let the changes be checked before they were merged into main. In a real team, the pull request is where teammates review the code and catch problems before they reach the main version.

## Q4. Which commands changed only my computer and which changed GitHub?
Most of my commands only changed my own computer: `git init`, `git add`, `git commit`, `git status`, `git diff`, `git log`, `git switch`, `git merge`, `git branch -d` and `git restore`. `git remote add` also only changed my computer, because it just saved the GitHub address in my local settings. `git clone` and `git pull` downloaded data from GitHub, but they only changed the files on my computer, not GitHub itself. The only command that changed GitHub was `git push`, which I used to upload my main branch the first time (`git push -u origin main`), to upload the teammate's commit, and to upload this reflection.


## Concept table

| Term | My definition in one sentence |
|---|---|
| Repository | A project folder together with its complete history of saved changes, stored by Git in the hidden `.git` folder. |
| Working tree (working directory) | The actual files and folders I can see and edit on my computer for the branch I am currently on. |
| Staging area (index) | A holding area where I place the changes I have selected with `git add` so they go into the next commit. |
| Commit | A saved snapshot of the staged changes, recorded in history with a message, the author's name and the date. |
| Branch | A movable pointer to a line of commits that lets me work on changes separately without affecting main. |
| Merge | The action of combining the work from one branch into another, such as bringing session1-notes into main. |
| Remote | A copy of the repository stored on another server, such as `origin` on GitHub, that I can send commits to and get commits from. |
| Push / Pull / Clone | Push uploads my local commits to the remote, pull downloads new commits from the remote and merges them into my branch, and clone makes a full local copy of a remote repository for the first time. |



