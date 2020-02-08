## What is a branch?
In practice, when a branch is created, it is a copy of the master. Here you can work on a feature without any interruptions from other contributors. A new branch can be created from your terminal.
```
git checkout -b my_feature_name
```
You can easily switch between branches as you go. Switching branch will change your files accordingly. If you do a checkout of master, the code in your project folder will be identical to master.
```
git checkout master
```
When switching back to the branch we created, the code will change to match that branch.
```
git checkout my_feature_name
```
To check what branch you are currently working on, you can check the status from the terminal.
![Check what branch you are on](https://i.imgur.com/NpYnbZn.png)

## Developing and pushing a new feature
- When developing a feature, a new branch should be created.
- Always check what branch you are on and what files are added or currently contain changes.
```
git status
```
- **Write short and descriptive commit messages.** A message like "Fixed the bug that stops users from logging in" makes it a lot easier to tell what has been done, than messages like "Fixed some things". [Learn more about avoiding bad commit messages.](https://www.codelord.net/2015/03/16/bad-commit-messages-hall-of-shame/)
- Make new commits often. When pushing to a feature branch, your code does not have to be perfect. **Small commits should be the norm.**
```
git add src/components/NewComponent.tsx
git status
git commit -m "Made a component for testing "
git push origin my_feature_name
```
- Pushes directly to master should be avoided when possible. Pushing to master triggers a build of the code and the application will deploy if the tests pass.
- Whenever you create new components and features, **new tests should also be created**.
- When a feature is done, create a pull request from the GitHub website.

## Creating a pull request
- Navigate to the GitHub repository in your browser. You will then be presented with your recently pushed branches.

![Compare & pull request](https://i.imgur.com/cHtuDJp.png)
- Click the button **Compare & pull request**

![Create pull request](https://i.imgur.com/XVuKV73.png)
- Add the whole team as reviewers
- Click the button **Create pull request**
- Merge master into your branch. If there are no merge conflicts, you can push a button to do an automatic merge. You can also do this from the command line before creating the pull request. To do this, you have to be on your branch. See the section about branches for instructions on how to check this.
```
git pull origin master
git push origin my_feature_name
```
- Wait until someone reviews your code and TravisCI has completed the test run

![Merge pull request](https://i.imgur.com/pHz1BpF.png)
- Click the button **Merge pull request**