# Github Workflow

## Branches


## 1. Pull

Everytime im going to work on the project i first pull the joint from the master branch (https://github.com/OlafDs/Dating-app). By doing this i know i'm working on the newest up to date version of the project.

```
git pull origin master
```

## 2. Commit

Everytime i'm making a change or adding a functionality of some sort, i make a commit to my own branch. This is even done when making a minor change. By doing this it's easier to see what and when something was changed, and it's in case of emergency possible to backtrack these changes. In the commit message i make sure what was changed and why it was changed

```
git commit -m "Added a new feature, because the old feature didn't work with the project."
```

## 3. Push

When a team member is done with a major change he pushes his commits. He then proceeds to make a Pull request to merge with our dev branch. The pull request has to at least be reviewed by the gitmaster(Eyob). Everyone in the team will get a review request, by doing this we can tackle errors cause more people are seeing the code.

```
git push origin master
```

## 4. Check

After it is pushed, i make sure to check everything went okay when it was pushed. By doing this i'm going to the folder and the file and see if the file really changed or not.
