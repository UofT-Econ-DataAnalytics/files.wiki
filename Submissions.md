1. Once you've saved the code file you're submitting in your Github Codespace, you need to commit it to the repository. You can replace "no commit message written" with a short note to yourself describing the work you've done on the code, then click the [![✓ Commit](https://img.shields.io/badge/✔_Commit-2456A5)](https://github.com/UofT-Econ-DataAnalytics/files/wiki/Submissions) button:

    ![](https://github.com/UofT-Econ-DataAnalytics/files/wiki/img/codespaces-commit-1.jpg)

2. After committing your changes, you need to sync them to your Github repository by clicking the [![⟳ Sync Changes](https://img.shields.io/badge/⟳_Sync_Changes-2456A5)](https://github.com/UofT-Econ-DataAnalytics/files/wiki/Submissions) button. This permanently saves your work, and also makes it available to the professor and TA for grading. You can still make changes and edit it as many times as you'd like: just go back to step 1 to commit your changes again.

    ![](https://github.com/UofT-Econ-DataAnalytics/files/wiki/img/codespaces-commit-2.jpg)

3. Each time you commit and sync your submission to Github, it will automatically trigger a Github Action named **Run submission** that runs your code and checks your answers. You can see the status of each run from the main page of your repository:

    ![](https://github.com/UofT-Econ-DataAnalytics/files/wiki/img/codespaces-commit-3.jpg)

    - 🟡 If it's in progress, you'll see a yellow circle.
    - ❌ If your code has an error, you'll see a red x.
    - ✅ If your code runs to completion and all your numerical answers are correct, you'll see a green check.

4. Whenever there is an ❌ or a ✅, you can see detailed feedback by clicking on the ❌ or ✅, then clicking the the `Details` link at the end of the `Run submission` row:

    ![](https://github.com/UofT-Econ-DataAnalytics/files/wiki/img/codespaces-commit-4.jpg)

    - Then click the `⌂ Summary` button in the left pane:

    ![](https://github.com/UofT-Econ-DataAnalytics/files/wiki/img/codespaces-commit-5.jpg)

---

The summary will tell you whether your code ran successfully or crashed. And if your code ran successfully:

- For assignments where you are answering specific questions, the summary will tell you whether you saved the correct file, and whether you answered each question. For questions where there is only one correct answer, the summary will tell you whether the number in your results is the correct answer. 💯

- For assignments where you are doing independent research and generating results, the summary will contain a link to download a ZIP file containing the results your code generated. The contents of the ZIP file are what your graders will see. 📦