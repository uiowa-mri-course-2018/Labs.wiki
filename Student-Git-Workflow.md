# Your Git Workflow
Welcome to the fabulous (and sometimes intimidating) world of Git! So don't worry, Michelle and I (James) will be here to help you along this path. This walk-through will cover [fork](https://help.github.com/articles/fork-a-repo/)/[clone](https://help.github.com/articles/cloning-a-repository/)/[add](https://help.github.com/articles/adding-a-file-to-a-repository-using-the-command-line/)/[commit](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)/[push](https://help.github.com/articles/pushing-to-a-remote/)/[pull](https://help.github.com/articles/about-pull-requests/)

This covers the basic states a file can be in on git version control
![git_basics](https://git-scm.com/book/en/v2/images/lifecycle.png "basic git diagram")
This guide assumes you have already set up your username and email and have an account on github.

## Getting Started 
Once you have completed setting up git locally, go back to github and find your repository on the [uiowa-mri-course-2018 organization page](https://github.com/uiowa-mri-course-2018), you should see your repository named "labs-yourid" appended after it.

1. Click on your repository "labs-yourid"
2. In the upper right hand corner you should see "watch" "star" and "fork", click on "fork"
3. Once the repository has been "forked" to your account, below "fork" you should see "clone or download", click on that and then click on the clipboard to copy the URL to your clipboard
    - the pathname should be something like https://github.com/jdkent/labs-jdkent.git
    - if you see something like: https://github.com/uiowa-mri-course-2018/labs-jdkent.git, then you are still on the class repository and not on your forked repository.
4. back on your terminal, make a directory named uiowa-mri-course-2018 like so: 
    - `mkdir -p ~/uiowa-mri-course-2018` 
    - then change directories in the folder (or directory, same thing) by typing the following into your terminal:
    - `cd ~/uiowa-mri-course-2018`
5. Finally clone your repository onto your local machine (like downloading)
    - `git clone https://github.com/jdkent/labs-jdkent.git` (except replace my name with your username)
6. You are going to make your changes to your forked repository, but we will be adding material to your repository on the organization page. To make sure you are always staying up to date, we are going to connect your forked repository to your "upstream" repository on the organization page. Type something like the following (replace with your username!):
    - `git remote add upstream https://github.com/uiowa-mri-course-2018/labs-jdkent.git`
    - To make sure you have both your forked repository url ("origin") and your upstream repository on the organization page ("upstream"), type the following:
    - `git remote -v` # this will list what online repositories your local copy can "contact"

## Getting Ready For An Assignment
When we assign you homework, the material probably won't be on your forked repository, to add the material to your repository, do the following.
1. Make sure you have upstream defined and pointing to the correct place (e.g. should have uiowa-mri-course-2018) in the name
    - `git remote -v`
2. Pull the changes from the upstream repository to your local copy on your virtual machine
    - `git pull --rebase upstream master`
3. Contact either Michelle or me if the rebase doesn't go without a hitch.
4. Now your repository is ready for the assignment!

## Make Changes and Commit Them
1. After you've made changes to your notebook, save it, and type the following in the terminal (assuming you are in the directory that contains the notebook, if you don't remember how to change directories in your terminal, see [here](http://swcarpentry.github.io/shell-novice/02-filedir/)
    - `git add "your_notebook.ipynb"`
2. Commit those changes
    - `git commit -m'ANS: answered questions'`
3. Push the changes to your origin master repository (your forked repository)
    - `git push origin master`

## Submitting A Pull Request
1. On the page where your forked repository exists (e.g. https://github.com/jdkent/labs-jdkent), press the "New pull request" button.
2. Make sure the "upstream" (organizational repository) is the base, and your forked repository is under compare.
3. Title and give a message to your pull request, and submit it.

## Making Changes To A Pull Request
Very rarely will a pull request be accepted without some edits being requested. If/When you receive requests for edits, you will go back to the terminal on your local machine and make those edits. Remember to sync with upstream master `git pull --rebase upstream master` before you make the edits
1. Follow the instructions under "Make Changes and Commit Them".
2. Push your changes from your machine to your repository.
    - `git push origin master`
3. The commit will automatically be added to the pull request, so no further action is needed. If the person who made the requests likes the edits, they will merge the pull request into master, otherwise, if they make more comments, rinse and repeat until the pull request is merged.

You made it! :1st_place_medal: 