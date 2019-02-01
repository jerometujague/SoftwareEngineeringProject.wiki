### Here is the basic workflow that we will use:

1. Clone the repository

`git clone https://github.com/jerometujague/SoftwareEngineeringProject.git`

`cd SoftwareEngineeringProject`

2. Create your own feature branch (Name it either your name or the feature name)

`git checkout -b my_feature`

3. Write new code!

4. Add all changes to be committed

`git add -A`

5. Commit your changes (All commits should be for a specific issue). You can make multiple commits before attempting to merge.

`git commit -m "This is an explanation of my commit"`

6. Push your commit to the repository

`git push origin my_feature`

7. Go to GitHub.com and go to your branch

![Switch branches](https://help.github.com/assets/images/help/pull_requests/branch-dropdown.png)

8. Create a pull request and request someone to review it. Make sure to explain why you want to merge and reference the related issue. To reference a related issue, you use the # + plus the issue number. (ex: Fixes issue #54)

![Create pull request](https://www.drupal.org/files/pull_request_test_highlighted.png)

Here you write the information about the request. You can also assign a reviewer.

![Pull request](https://help.github.com/assets/images/help/pull_requests/pull-request-review-page.png)

9. Once it is reviewed, select the "Rebase and Merge" button to commit it to master

![Rebase and merge](https://help.github.com/assets/images/help/pull_requests/select-rebase-and-merge-from-drop-down-menu.png)

### If you already have a branch

1. Checkout your branch

`git checkout my_branch`

2. Pull the latest changes from master

`git pull origin master`

3. Write your code

4. Add all changes to be committed

`git add -A`

5. Make your commits. Remember, this can be more than one commit.

`git commit -m "Commit explanation"`

6. Push your commit to the repository

`git push origin my_branch`

7. Go to GitHub.com and go to your branch

8. Create a pull request and request someone to review it. Make sure to explain why you want to merge and reference the related issue.

9. Once it is reviewed, select the "Rebase and Merge" button to commit it to master

### Other commands

To check the status of your files (They should be all green before you commit)

`git status`