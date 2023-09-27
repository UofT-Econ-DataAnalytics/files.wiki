*This page will be updated throughout the semester in response to questions and feedback from students.*

# 🛠️ Troubleshooting

## The code to automatically validate your results failed with an error

![](https://github.com/ECO481-Stepner/files/wiki/img/results-validation-error.png)

This could happen for various reasons, but the most common one for students using Python is an issue with data types. If you look at the YAML file in results, does it look like a tidy list of numbers similar to the example given in the README? Or does it contain messy information like:

```
!!python/object/apply:numpy.core.multiarray.scalar
- *id001
- !!binary |
  OHGLXKRKVEA=
```

If you're seeing items like that in your YAML file, you can use the `float()` function to convert your number into Python's native `float` data type before outputting it to YAML. [This conversation with ChatGPT](https://chat.openai.com/share/9543cc26-7c67-41d3-916d-7cd3ee8f5e45) includes a more detailed explanation with examples.

## Github Codespaces is buggy in your browser?

Microsoft [is aware](https://docs.github.com/en/codespaces/troubleshooting/troubleshooting-github-codespaces-clients?tool=webui#troubleshooting-the-visual-studio-code-web-client) that Github Codespaces has issues running in Firefox and Safari. If you're having issues with Codespaces in your browser, you have two good options:

- Use a browser based on Chromium (like Google Chrome, Microsoft Edge, etc.)

- Access Codespaces using the Visual Studio Code application on your desktop.

    1. [Install Visual Studio Code](https://code.visualstudio.com/)
    2. Open VS Code and [install the Github Codespaces extension](https://marketplace.visualstudio.com/items?itemName=GitHub.codespaces)
    3. Follow [these instructions](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-visual-studio-code) to connect to a Github Codespace from VS Code on your desktop.
