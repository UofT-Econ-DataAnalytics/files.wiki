*This page will be updated throughout the semester in response to questions and feedback from students.*

## Syncing files between Github and your computer

There are many ways to use git on your computer, and if you have a favourite way to use a git repository, stick with that.

In general, I recommend using [Github Desktop](https://desktop.github.com/) to sync and update the files in your Github repository.

# 🛠️ Troubleshooting

## The code to automatically validate your results failed with an error

![](https://github.com/UofT-Econ-DataAnalytics/files/wiki/img/results-validation-error.png)

This could happen for various reasons, but the most common one for students using Python is an issue with data types. If you look at the YAML file in results, does it look like a tidy list of numbers similar to the example given in the README? Or does it contain messy information like:

```
!!python/object/apply:numpy.core.multiarray.scalar
- *id001
- !!binary |
  OHGLXKRKVEA=
```

If you're seeing items like that in your YAML file, you can use the `float()` function to convert your number into Python's native `float` data type before outputting it to YAML. [This conversation with ChatGPT](https://chat.openai.com/share/9543cc26-7c67-41d3-916d-7cd3ee8f5e45) includes a more detailed explanation with examples.