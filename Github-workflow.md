# Github Workflow:octocat:

## Branches


## 1. Pull

Everytime a team member is going to work on the project he first has to pull the joint [dev branch](https://github.com/EyobDejene/TechTeam/tree/dev). OBy doing this you know you're working on the newest up to date version of the project.

```
git pull origin dev
```

## 2. Commit

Everytime a team member is making a change or adding a functionality of some sort, he makes a commit to his own branch. This is even done when making a minor change. By doing this it's easier to see what and when something was change, and it's in case of emergency possible to backtrack these changes. In the commit message we make use of Gitmoji to inidicate what the commit is about.

```
git commit -m":lipstick: Added some additional styling to the form"
```

## 3. Push

When a team member is done with a major change he pushes his commits. He then proceeds to make a Pull request to merge with our dev branch. The pull request has to at least be reviewed by the gitmaster(Eyob). Everyone in the team will get a review request, by doing this we can tackle errors cause more people are seeing the code.

```
git push
```

## 4. Review

The code is being reviewed by every team member, and will be merged when reviewed.

## 5. Merge

Code is being merged in the joint [dev branch](https://github.com/EyobDejene/TechTeam/tree/dev). 
