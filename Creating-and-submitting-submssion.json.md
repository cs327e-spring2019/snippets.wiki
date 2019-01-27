1. Find your latest commit ID, navigate to the main page of your repository and and look for the display bar that specifies the number of commits, branches, releases and contributors. Then click on the part that specifies the number of commits.

![](https://github.com/cs327e-spring2019/snippets/blob/master/Screenhots/num_commits.PNG)

2. You will be taken to a page that displays all the commits made to the repository. Look for the latest commit, which is the one displayed right at the top and click on the copy button. This will copy your commit ID to the clipboard. **Please make sure to click on the copy button shown below instead of copying the characters from the text box beside it. The text box beside the copy button just contains the first few characters of the commit ID and not the whole commit ID.**

![](https://github.com/cs327e-spring2019/snippets/blob/master/Screenhots/copy_commitID.PNG)

3. Navigate to the Dashboard of your project on GCP and copy your project ID.

![](https://github.com/cs327e-spring2019/snippets/blob/master/Screenhots/project_id.png)

3. Next create a file named submission.json and input the following in it:
```
{
     "commit-id":"[PASTE COMMIT ID HERE]",
     "project-id":"[PASTE PROJECT ID HERE]"
}
```
4. Save the file and upload this as your submission to canvas.