Here is the workflow for _routine_ content updates: adding blog posts, news items, announcements, editing static text on pages. This workflow assumes that all the work you're doing is being done on the GitHub website; but you're welcome to create a branch of the repo on your own computer, edit it there, and commit it back to the repo if you prefer.

1. **Create a new branch** named something like `may-5-blog-post` in the jekyll-legumeinfo repository

![create a new branch](img/create-branch.png)
***
![name your branch](img/name-branch.png)

2. **Edit and/or create the appropriate files on that branch**, which is easy to do right on the GitHub website.

![create a new blog file](img/create-blog-page.png)
***
![new file dialog 1](img/new-file-1.png)

3. **Commit each edit** to your branch.

![new file dialog 2](img/new-file-2.png)
***
![edit post 1](img/edit-post-1.png)

4. **Open a pull request** from your branch to main, and **Squash and merge** it into main.

![edit post 2](img/edit-post-2.png)
***
![compare to main](img/compare-to-main.png)
***
![squash merge](img/squash-merge.png)
***
![pull request 2](img/pull-request-2.png)
***
![pull request 3](img/pull-request-3.png)

5. **Wait a few minutes for the GitHub Actions to complete** which update**** the staging site. You'll see a brown dot while the GitHub Actions are working, then a green check mark if all went well. (You may have to refresh the page to see the green check mark.)

![pull request 4](img/pull-request-4.png)
***
![github action check mark](img/github-action-check.png)

6. **Check your work on the staging site** https://jekyll-stage.legumeinfo.org/

7. If corrections need to be made, repeat steps 2 through 6.

8. When you are satisfied with the staging site, **create a new release** with a tag like `2022-05-06.1` on the main repo. This will auto-magically update the production site https://legumeinfo.org/

![tag release](img/tag-release.png)

9. **Check the production site.** (It should look identical to the staging site, it's an exact copy.)

10. Delete your temporary branch.