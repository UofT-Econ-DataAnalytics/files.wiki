*This page will be updated throughout the semester in response to questions and feedback from students.*

## 📦 Installing additional packages / Stata commands

1. Open `packages-stata.txt` in your repository
2. List the packages that you need to run your code successfully, with each package on a separate line.
3. Commit and push the changes you've made to `packages-stata.txt`

When the Codespace starts, the packages in `packages-stata.txt` will be installed automatically. 
There's no need to use `ssc install` in your script!

# 🛠️ Troubleshooting

## "No room to add more variables"

If you're trying to open a dataset with MANY variables/columns, you might encounter the following error:

```
no room to add more variables
    Up to 2,048 variables are allowed with this version of Stata.  Versions are available
    that allow up to 120,000 variables.
r(900);
```

Fortunately, unless you need to use more than 2,048 variables in your data analysis, you can work around this issue.

1. Run `describe using <path_to_dta>` ([documentation](https://www.stata.com/manuals/ddescribe.pdf)) to get a list of the variables in the dataset.
2. Run `use var1 var2 var3 using <path_to_dta>` ([documentation](https://www.stata.com/manuals/duse.pdf)) to select a subset of the variables in the dataset that you want to load into memory for your data analysis.

## Can't see the Terminal or Ports panels

When you first launch your Codespace, the Terminal will be visible as the bottom panel on the page. But if you close the Terminal, it's not obvious how to re-open it. There are two options:

**Option 1: Keyboard Shortcut**

- Hold `Ctrl` and hit `` ` `` to reopen your terminal.

**Option 2: Using the menus**

1. Click the three horizontal lines in the top left corner (i.e. the "hamburger menu")
2. Then go to `Terminal` > `New Terminal`

    ![](https://github.com/UofT-Econ-DataAnalytics/files/wiki/img/codespaces-new-terminal.jpg)

## Rebuilding your Codespace

If your Codespace does not seem like it is functioning properly (for example, it is "running in recovery mode" or the software is not correctly installed), you can try rebuilding your codespace.


1. Click the `Codespaces` button in the bottom left corner of your Codespaces window:

    ![](https://github.com/UofT-Econ-DataAnalytics/files/wiki/img/codespaces-rebuild-1.jpg)

2. Click `Rebuild Container` in the menu that pops up at the top of your Codespaces window:

    ![](https://github.com/UofT-Econ-DataAnalytics/files/wiki/img/codespaces-rebuild-2.jpg)

3. Click the green `Rebuild` button:

    ![](https://github.com/UofT-Econ-DataAnalytics/files/wiki/img/codespaces-rebuild-3.jpg)

🔁 If you're still having problems **after your Codespace rebuilds**, open an issue in the course support repository (or comment on an existing issue if other students are already posting about the same problem). If there is an error message, please paste it into your issue. It will be helpful if you include the characters ``` on the line above and the line below your pasted error message.

## Github Codespaces is buggy in your browser?

Microsoft [is aware](https://docs.github.com/en/codespaces/troubleshooting/troubleshooting-github-codespaces-clients?tool=webui#troubleshooting-the-visual-studio-code-web-client) that Github Codespaces has issues running in Firefox and Safari. If you're having issues with Codespaces in your browser, you have two good options:

- Use a browser based on Chromium (like Google Chrome, Microsoft Edge, etc.)

- Access Codespaces using the Visual Studio Code application on your desktop.

    1. [Install Visual Studio Code](https://code.visualstudio.com/)
    2. Open VS Code and [install the Github Codespaces extension](https://marketplace.visualstudio.com/items?itemName=GitHub.codespaces)
    3. Follow [these instructions](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-visual-studio-code) to connect to a Github Codespace from VS Code on your desktop.
