# GitHub Made Simple: Beginner to Moderate Guide Book

Prepared 27 November 2026

## Welcome to This Book

This book teaches you Git and GitHub from zero. You do not need any earlier knowledge. If you can use a computer and type a few lines, you can learn everything here. Every chapter uses small words, short steps and real examples that you can try on your own computer.

The book has three levels. **Beginner** (Chapters 1 to 3) shows you how to make an account, save your work and send it online. **Middle** (Chapters 4 to 6) shows you how to work with branches, teammates and project pages. **Moderate** (Chapter 7) shows you how to fix problems, undo mistakes and automate work. At the end you will find a one-page cheat sheet, tips to become very good, a list of common mistakes, and a four-week practice plan.

How to read this book: do not just read. Open your computer and type each command yourself. Learning GitHub is like learning to ride a cycle. You learn by doing, and you become faster each day. Spend 30 minutes a day and in four weeks you will feel confident.

## Why Use GitHub? The Big Advantages

GitHub is a website where people keep their projects, share them and work together. It is used by students, teachers, researchers, small shops and very large companies. Here are the main advantages, explained in simple words.

1. **Nothing is ever lost.** Every time you save a version, GitHub remembers it. If you make a mistake today, you can go back to yesterday's version in seconds.
2. **Your work is safe online.** If your laptop breaks or is stolen, your project is still stored safely on GitHub. You can download it on any other computer.
3. **Easy teamwork.** Many people can work on the same project at the same time without spoiling each other's work. Each person works on a separate copy and joins it later.
4. **Full history.** You can see who changed what, when, and why. This is very helpful for a group project, a college project or a research paper.
5. **Free to start.** A free account lets you make unlimited public and private projects. Students can also get extra free tools through the GitHub Student Developer Pack.
6. **Your online resume.** Employers and professors can see your projects on your profile. A good GitHub page shows your skills better than words.
7. **Free website hosting.** With GitHub Pages you can put a simple website online without paying anything.
8. **Automatic work.** With GitHub Actions the computer can test your code or build your files for you each time you save.
9. **Learn from others.** Millions of open projects are there for you to read, copy (with permission) and improve.
10. **Not only for code.** You can keep notes, thesis chapters, data files, lecture slides and documents. Anything you edit again and again is a good fit.

## Key Words Explained Simply

Before we start, learn these words. They appear everywhere in this book.

| Word | Simple meaning |
|---|---|
| Git | A free program on your computer that remembers every version of your files. |
| GitHub | A website that stores your Git projects online and helps people work together. |
| Repository (repo) | A project folder that Git watches. It holds your files and their full history. |
| Commit | A saved snapshot of your work, with a short message that says what changed. |
| Branch | A separate line of work. You can try new ideas without touching the main work. |
| Main | The default branch. It should always hold your good, working version. |
| Clone | Download a full copy of an online repo to your computer. |
| Push | Send your saved commits from your computer up to GitHub. |
| Pull | Bring the latest changes from GitHub down to your computer. |
| Fork | Your own copy of someone else's repo on GitHub. |
| Pull request (PR) | A request that says: please review my changes and add them to the project. |
| Merge | Join the changes of one branch into another branch. |
| Conflict | A clash when two people change the same line. You must choose which one to keep. |
| Remote | The online copy of your repo. Usually it is named origin. |

Remember: **Git** is the tool, **GitHub** is the place. You can use Git without GitHub, but GitHub makes Git far more useful.

## Chapter 1: Get Ready (Account, Install, Setup)

This chapter takes about 20 minutes. You need only an email address and an internet connection.

### Step 1: Make a GitHub account

1. Open github.com in your browser and click **Sign up**.
2. Type your email, make a strong password and choose a username. Pick a simple, professional name, because it becomes your web address (github.com/yourname).
3. Verify your email with the code GitHub sends you.
4. Turn on two-factor login in Settings, under Password and authentication. This keeps your account safe.

### Step 2: Install Git

- **Windows:** download Git from git-scm.com and run the installer. Keep the default choices and click Next until it finishes.
- **Mac:** open the Terminal app and type `git --version`. If Git is missing, your Mac offers to install it.
- **Linux (Ubuntu):** type `sudo apt install git` in the terminal.

To check it works, open a terminal (on Windows use Git Bash) and type:

```
git --version
```

You should see a version number. That means Git is ready.

### Step 3: Tell Git who you are

Git writes your name on every save. Set it one time only. Use the same email as your GitHub account.

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

### Step 4: Optional but helpful tools

Install a friendly editor such as Visual Studio Code. It has Git buttons built in. You can also try GitHub Desktop, a free app that gives you buttons instead of commands. We use commands in this book, because commands teach you what is really happening.

## Chapter 2: Your First Repository

Now we make a real project and put it on GitHub. Follow the steps in order.

### Part A: Make the repo on GitHub

1. Log in to GitHub. Click the **+** sign at the top right, then **New repository**.
2. Name it `my-first-repo`. Add a short description.
3. Choose **Public** (everyone can see) or **Private** (only you).
4. Tick **Add a README file**. Click **Create repository**.

### Part B: Download it to your computer

Open the green **Code** button, copy the web address (HTTPS), then type this in your terminal:

```
git clone https://github.com/yourname/my-first-repo.git
cd my-first-repo
```

### Part C: Make a change and save it

1. Open the folder and make a new file called `notes.txt`. Write one line inside it.
2. Check what Git sees:

```
git status
```

1. Tell Git to include the file in your next save (this is called staging):

```
git add notes.txt
```

1. Save the snapshot with a clear message:

```
git commit -m "Add my first notes file"
```

1. Send it to GitHub:

```
git push
```

Refresh your repo page on GitHub. Your new file is there. Congratulations, you have used the full basic cycle!

### The three areas (very important idea)

Think of sending a parcel. **Working folder** is where you pack things. **Staging area** is the box you have closed and labelled (`git add`). **Repository** is the parcel handed to the post office (`git commit`). **GitHub** is the destination (`git push`). Only things you add and commit are saved in history.

## Chapter 3: Daily Git Commands

These commands are 90 percent of what you will type every day. Learn them well.

| Command | What it does |
|---|---|
| `git status` | Shows which files are changed, staged or new. Use it often. |
| `git add file` | Stages one file for the next commit. |
| `git add .` | Stages all changed files in the folder. |
| `git commit -m "message"` | Saves a snapshot with a message. |
| `git push` | Uploads your commits to GitHub. |
| `git pull` | Downloads new changes from GitHub. |
| `git log --oneline` | Shows a short list of past commits. |
| `git diff` | Shows exactly which lines you changed. |
| `git restore file` | Throws away your unsaved changes in that file. |

### The daily routine

1. Start your day with `git pull`, so you have the newest work.
2. Do your work and save your files.
3. Look with `git status` and `git diff`.
4. Run `git add .` and then `git commit -m "clear message"`.
5. Finish with `git push`.

### How to write a good commit message

Write in present tense and say what the change does. Good: "Fix spelling in chapter 2". Poor: "changes" or "asdf". Keep it under 60 characters. Make small commits often, one idea per commit. Small commits are easy to understand and easy to undo.

## Chapter 4: Branches and Merging

A branch is a safe side road. You try a new idea there, and the main road stays clean. When the idea works, you join the road back. This is the most useful skill in Git.

### Basic branch commands

```
git branch                      # list branches
git switch -c add-contact-page  # make a new branch and move to it
git switch main                 # go back to main
git branch -d add-contact-page  # delete a finished branch
```

### A full example

1. Make a branch: `git switch -c add-contact-page`.
2. Edit files, then `git add .` and `git commit -m "Add contact page"`.
3. Send the branch to GitHub: `git push -u origin add-contact-page`.
4. Go back to main: `git switch main`.
5. Join the work in: `git merge add-contact-page`.
6. Push main: `git push`.

### Branch naming tips

Use short names with small letters and dashes. Say what the branch does: `fix-login-bug`, `add-search`, `update-readme`. Avoid names like `test1` or `mybranch`.

### Golden rule

Keep **main** clean and working. Do all new work on a separate branch.

## Chapter 5: Pull Requests, Forks and Teamwork

This chapter shows how people work together on GitHub. It is also how you help in other people's open projects.

### What is a pull request?

A pull request, or PR, is a polite message to the project owner. It says: "I made these changes on my branch. Please look and add them." Teammates can read every changed line, write comments, ask for fixes and then approve.

### How to make a pull request

1. Push your branch to GitHub.
2. Open your repo page. Click the yellow **Compare & pull request** button.
3. Write a clear title and a short description. Explain what changed and why.
4. Pick a reviewer on the right side. Click **Create pull request**.
5. Answer comments and push more commits if needed. They join the same PR.
6. After approval, click **Merge pull request**, then **Delete branch**.

### Working on someone else's project (fork method)

1. Click **Fork** on their repo. You now own a copy.
2. Clone your copy and make a branch.
3. Make your change, commit and push to your fork.
4. Open a pull request from your fork to the original repo.

### Good teamwork habits

- Pull before you start work, every time.
- Keep pull requests small and focused on one thing.
- Be kind and clear in review comments. Say "please change" and give a reason.
- Never push straight to main in a team project. Use a pull request.
- Use the **Settings, Branches** page to protect main so it needs one approval.

## Chapter 6: README, .gitignore, Issues, Projects and Releases

These are the tools that make a repo look neat and run smoothly.

### README.md: the front door

The README is the first page people see. Write it in Markdown. A good README has the project name, one line about what it does, how to install or use it, a screenshot if possible, and your contact. Use `#` for a big heading, `##` for a smaller heading, `**bold**` for strong words and `-` for bullet points.

### .gitignore: files Git should skip

Some files should never go online, such as passwords, large data files and temporary files. Make a file named `.gitignore` and list what to skip, one per line:

```
.env
*.log
node_modules/
.DS_Store
```

Never upload passwords or secret keys. If you do by mistake, change the password at once.

### Issues: your to-do and bug list

Click the **Issues** tab and then **New issue** to note a bug, a task or an idea. Add labels such as bug or help wanted. Assign it to a person. Write "Fixes #12" in a pull request and the issue closes by itself when the PR is merged.

### Projects: a simple task board

The **Projects** tab gives you a board with columns like To do, In progress and Done. Drag cards across as work moves. It is good for group projects and thesis planning.

### Releases and tags

When a version is ready, mark it with a tag such as `v1.0`. In the **Releases** area you can attach files and notes so others can download that exact version.

```
git tag v1.0
git push origin v1.0
```

### License

Add a LICENSE file so people know how they may use your work. The MIT license is simple and common. GitHub can add one for you when you make the repo.

## Chapter 7: Moderate Level Skills

Once the basics feel easy, learn these. They solve the problems that every real user meets.

### 1. Fix a merge conflict

A conflict happens when two branches change the same line. Git stops and marks the file like this:

```
<<<<<<< HEAD
your version of the line
=======
the other person's version
>>>>>>> other-branch
```

To fix it: open the file, keep the lines you want, delete the three marker lines, save, then run `git add file` and `git commit`. Do not panic. Conflicts are normal.

### 2. Undo mistakes

| Situation | Command |
|---|---|
| Throw away unsaved changes in a file | `git restore file` |
| Remove a file from staging | `git restore --staged file` |
| Fix the last commit message | `git commit --amend -m "new message"` |
| Undo a commit safely (keeps history) | `git revert commit-id` |
| Move back and delete later commits (local only) | `git reset --hard commit-id` |

Warning: `git reset --hard` deletes work for good. Do not use it on commits you already pushed.

### 3. Stash: put work aside

If you must switch branches but your work is not ready, hide it for now:

```
git stash
git switch other-branch
git switch -
git stash pop
```

### 4. SSH keys: log in without typing a password

1. Run `ssh-keygen -t ed25519 -C "you@example.com"` and press Enter for the defaults.
2. Copy the public key file (the one ending in `.pub`).
3. In GitHub go to Settings, **SSH and GPG keys**, **New SSH key**, and paste it.
4. Test with `ssh -T git@github.com`.

Never share the private key, the file without `.pub`.

### 5. Rebase: a tidier history (use with care)

`git rebase main` moves your branch so it starts from the newest main. It makes a straight, clean history. Only rebase branches that you alone are using. Never rebase a branch others have pulled.

### 6. GitHub Pages: a free website

Go to your repo, **Settings**, **Pages**. Choose the branch and folder, then save. In a minute GitHub gives you a web address such as yourname.github.io/my-first-repo. It is perfect for a portfolio, a class project page or a research group page.

### 7. GitHub Actions: let the computer do chores

Actions run tasks when something happens, for example when you push. Make a file at `.github/workflows/test.yml`. A tiny example that checks your work on every push:

```
name: Check
on: [push]
jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "All good"
```

### 8. Other useful features

- **Gists:** share a small code snippet or note quickly.
- **Codespaces:** a ready coding computer inside your browser.
- **Dependabot:** warns you when a tool you use has a security problem.
- **Search:** press `/` on GitHub to search code, repos and people.
- **Stars and Watch:** save repos you like and follow their news.

## One-Page Cheat Sheet

Keep this page near you while you practice.

| Task | Command |
|---|---|
| Set your name | `git config --global user.name "Name"` |
| Set your email | `git config --global user.email "mail"` |
| Start a new repo here | `git init` |
| Download a repo | `git clone URL` |
| See changes | `git status` and `git diff` |
| Stage all files | `git add .` |
| Save a snapshot | `git commit -m "message"` |
| Upload to GitHub | `git push` |
| Download new work | `git pull` |
| Link a repo to GitHub | `git remote add origin URL` |
| See history | `git log --oneline --graph` |
| List branches | `git branch` |
| New branch and move to it | `git switch -c name` |
| Move to a branch | `git switch name` |
| Join a branch into current | `git merge name` |
| Delete a branch | `git branch -d name` |
| Put work aside | `git stash` and `git stash pop` |
| Undo unsaved change | `git restore file` |
| Unstage a file | `git restore --staged file` |
| Fix last message | `git commit --amend` |
| Undo a commit safely | `git revert id` |
| Make a version tag | `git tag v1.0` |
| Get latest without joining | `git fetch` |
| Show a file's author per line | `git blame file` |
| Hide a file from Git | add its name to `.gitignore` |

### Shortcuts on the GitHub website

| Key | Action |
|---|---|
| `/` | Jump to the search box |
| `t` | Search files inside a repo |
| `.` | Open the repo in a web editor |
| `?` | Show all keyboard shortcuts |
| `g` then `i` | Go to Issues |
| `g` then `p` | Go to Pull requests |

## Tips and Tricks to Excel

These habits separate a beginner from a strong GitHub user.

1. **Commit small and often.** One idea per commit. It is easier to review and easier to undo.
2. **Write clear messages.** Your future self will thank you.
3. **Use branches for everything.** Never work straight on main in a team.
4. **Run ******** all the time.** It is free and it tells you where you stand.
5. **Pull before you push.** This avoids most conflicts.
6. **Make a great README.** Add what, why, how and a picture. It is your project's face.
7. **Fill your profile.** Add a photo, a short bio and pin your best six repos. Create a repo named exactly like your username with a README to get a profile page.
8. **Use aliases to save typing.** For example, `git config --global alias.st status` lets you type `git st`.
9. **Read other people's code.** Star good projects and study how they are organised.
10. **Join open source.** Look for issues labelled "good first issue". Even fixing a spelling error in a README is a real contribution.
11. **Keep secrets out.** Use `.gitignore` and never commit passwords, API keys or private data.
12. **Turn on two-factor login** and use SSH keys for a safer account.
13. **Practise daily.** Make a small commit every day and the green squares on your profile grow. Steady practice beats long, rare sessions.
14. **Learn by breaking things.** Make a practice repo and try conflicts, resets and rebases there, where mistakes cost nothing.

### Handy alias list

```
git config --global alias.st status
git config --global alias.co switch
git config --global alias.lg "log --oneline --graph --all"
```

## Common Mistakes and How to Fix Them

| Problem | Why it happens | Fix |
|---|---|---|
| `fatal: not a git repository` | You are in the wrong folder. | Use `cd` to enter your project folder, or run `git init`. |
| Push is rejected | GitHub has newer work than you. | Run `git pull`, fix any conflict, then `git push` again. |
| Password login fails | GitHub no longer accepts account passwords for Git. | Use a personal access token or an SSH key. |
| Committed a secret by mistake | The file was not in `.gitignore`. | Change the secret at once, then remove the file from history. |
| Wrong branch | You forgot to check. | Run `git status`. Use `git stash` and move to the right branch. |
| Empty folder not saved | Git tracks files, not empty folders. | Add a small file such as `.gitkeep` inside it. |
| Lost commits after reset | `reset --hard` deleted them. | Run `git reflog`, find the old commit id and use `git reset --hard id`. |
| Very large files rejected | GitHub blocks files over 100 MB. | Keep big data outside the repo or use Git LFS. |

### Rule of thumb

When unsure, run `git status`. Read the message slowly. Git usually tells you the next command to type.

## Four-Week Practice Plan

A small daily habit works better than one long weekend. Give yourself 30 minutes a day.

| Week | Goal | What to do |
|---|---|---|
| Week 1 | Basics | Make an account, install Git, make a repo, do 10 commits and pushes. Learn status, add, commit, push, pull. |
| Week 2 | Branches | Make three branches, merge them, create one deliberate conflict and fix it. |
| Week 3 | Teamwork | Ask a friend to join. Use pull requests, issues and reviews. Fork one open project and fix a typo. |
| Week 4 | Moderate skills | Set up SSH, publish a GitHub Pages site, add a simple Action, and make a profile README. |

### Final test: can you do these without looking?

- Make a repo, clone it, edit, commit and push.
- Make a branch, push it and open a pull request.
- Fix a merge conflict.
- Undo a bad commit safely.
- Write a clear README and a .gitignore.
- Publish a free website with GitHub Pages.

### Last words

Everyone makes mistakes with Git in the beginning, even experts. The good news is that Git was built to forgive mistakes, because almost everything can be recovered. Stay calm, read the messages, practise a little every day, and soon GitHub will feel as easy as saving a file. Best wishes on your journey.
