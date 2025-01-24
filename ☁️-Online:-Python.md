*This page will be updated throughout the semester in response to questions and feedback from students.*

## 📦 Installing additional packages

1. Open `packages-python.txt` in your repository
2. List the packages that you need to run your code successfully, with each package on a separate line.
3. Commit and push the changes you've made to `packages-python.txt`

When the Codespace starts, the packages in `packages-python.txt` will be installed automatically.

You **should not** install additional packages using `pip install` in the terminal, because these packages are only installed temporarily. Manually installed packages will not be reinstalled the next time your Codespace starts, and they will not be installed when your code runs in Github Actions.

# 🛠️ Troubleshooting

## Can't see the Terminal or Ports panels

When you first launch your Codespace, the Terminal will be visible as the bottom panel on the page. But if you close the Terminal, it's not obvious how to re-open it. There are two options:

**Option 1: Keyboard Shortcut**

- Hold `Ctrl` and hit `` ` `` to reopen your terminal.

**Option 2: Using the menus**

1. Click the three horizontal lines in the top left corner (i.e. the "hamburger menu")
2. Then go to `Terminal` > `New Terminal`

    ![](https://github.com/ECO481-Stepner/files/wiki/img/codespaces-new-terminal.jpg)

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

## The code to automatically validate your results failed with an error

If you're working on an assignment where your work is automatically validated, you might encounter this error:

![](https://github.com/UofT-Econ-DataAnalytics/files/wiki/img/validation-python-objects.png)

This could happen for various reasons, but the most common one for students using Python is an issue with data types. If you look at the YAML file in results, does it look like a tidy list of numbers similar to the example given in the README? Or does it contain messy information like:

```
!!python/object/apply:numpy.core.multiarray.scalar
- *id001
- !!binary |
  OHGLXKRKVEA=
```

If you're seeing items like that in your YAML file, you can use the `float()` function to convert your number into Python's native `float` data type before outputting it to YAML. [This conversation with ChatGPT](https://chat.openai.com/share/9543cc26-7c67-41d3-916d-7cd3ee8f5e45) includes a more detailed explanation with examples. And the example Python code in your repository has working code which outputs numbers instead of Python objects to the YAML file.
