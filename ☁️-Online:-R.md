*This page will be updated throughout the semester in response to questions and feedback from students.*

## Coding in R Markdown

If you'd like to program in R using R Markdown (`.Rmd` files), that's no problem. You'll simply need to convert your R markdown into an R script when you are ready to submit. The [R Markdown Cookbook](https://bookdown.org/yihui/rmarkdown-cookbook/purl.html) has instructions for how to do that.

It's fine if your repository contains an `.Rmd` file in addition to the `submission.r` file. Only the `submission.r` file will be graded.


# 🛠️ Troubleshooting

## Github Codespaces is buggy in your browser?

Microsoft [is aware](https://docs.github.com/en/codespaces/troubleshooting/troubleshooting-github-codespaces-clients?tool=webui#troubleshooting-the-visual-studio-code-web-client) that Github Codespaces has issues running in Firefox and Safari. If you're having issues with Codespaces in your browser, you have two good options:

- Use a browser based on Chromium (like Google Chrome, Microsoft Edge, etc.)

- Access Codespaces using the Visual Studio Code application on your desktop.

    1. [Install Visual Studio Code](https://code.visualstudio.com/)
    2. Open VS Code and [install the Github Codespaces extension](https://marketplace.visualstudio.com/items?itemName=GitHub.codespaces)
    3. Follow [these instructions](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-visual-studio-code) to connect to a Github Codespace from VS Code on your desktop.


## Installing additional packages

The installation of some R packages may return a build error when you try to submit your code. To fix this issue, 

1. Open `r-requirements.txt` in your repository
2. List the packages that you need to run your code successfully
3. Commit and push the changes you've made to `r-requirements.txt`

When the Codespace starts, the packages will be installed automatically. 
Note: You may need to comment out/delete the "install.packages()" in your script. 