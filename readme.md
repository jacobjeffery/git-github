# Git Lesson

- verrsion control system created by Linus Torvalds in 2005 
- allows multiple developerst to contribute to the same codebase 
- that codebase or project is called a repository (repo for short)

## First Time Git Setup

- to setup your git config, use the command `git congig --global --list`
- to set your username, use `git config user-name "first last"`
- to set your email, use `git config user.email "email@here.com"`

## How to use Git

- **in the folder in which you intend to create a project** initialize a new git repository 
- initialize a new repository using 'git init' command 
- to check the sstatus of the repository, use 'git status' command
- in order to track files, use `git add <name of file>` to track a file
    - if you want to add all of the files at once, use 'git add . '
- if you would like to unstage a file, you can use `git rm --cached <name of file>` to do so
- if you are ready to commit, use the `git commit -m "your commit message here"` command
- `git log` will show you a history of your commits


## Git Lingo

- branch - a timeline of your code at any given point
- the default branch is called the 'main' brand or 'master'
- commit - a snapshot of your code at a specific point in time\
- commit message - a message describing changes in your commit


## Git Stages

- [ ] tracking 
    - a way for us to decide which files git will track in its repository 
- [ ] staging
    - a way for us to decide what will become a commit
- [ ] commiting
    - 
## Git Log Explained 

- commit hash - unique value describing our commit
- main/master (or other) - name of the branch on which the commit resides
- HEAD - think of it as eyes. It points to what our eyes are looking at
- author of the commit
- date the commit occurred
- commit message
- to get out of it, you mayu need to hit `q`

## Connecting Git Repo to GitHub Repo
- create a repository on GitHub

