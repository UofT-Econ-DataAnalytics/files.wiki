*This page will be updated throughout the semester in response to questions and feedback from students.*

## Syncing files between Github and your computer

There are many ways to use git on your computer, and if you have a favourite way to use a git repository, stick with that.

In general, I recommend using [Github Desktop](https://desktop.github.com/) to sync and update the files in your Github repository.

## Coding in R Markdown

If you'd like to program in R using R Markdown (`.Rmd` files), that's no problem. You'll simply need to convert your R markdown into an R script when you are ready to submit. The [R Markdown Cookbook](https://bookdown.org/yihui/rmarkdown-cookbook/purl.html) has instructions for how to do that.

It's fine if your repository contains an `.Rmd` file in addition to the `submission.r` file. Only the `submission.r` file will be graded.

## BUILD ERROR: Installing additional packages

The installation of some R packages may return a build error when you try to submit your code. To fix this issue, 

1. Open `r-requirements.txt` in your repository
2. List the packages that you need to run your code successfully
3. Commit and push the changes you've made to `r-requirements.txt`

When the Codespace starts, the packages will be installed automatically. 
Note: You may need to comment out/delete the "install.packages()" in your script. 