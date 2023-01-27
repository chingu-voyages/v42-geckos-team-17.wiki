# How to commit

## Before your very first commit you need to run (just the first time, once):
```
npm run prepare
```

## Create a branch from issue:
1. Open a task/spike you want to do
2. If on the right side you don't see `Development` option with `Create a new branch for this issue or link a pull request.`, then just click `Open in new tab`. In the new tab you'll see `Development` option.
3. Click `Create a new branch`, you'll get git commands, copy them => go to your VsCode (with Okane local copy opened) => past copied commands into the terminal, click enter => you're now working on the new branch, you can see it in the left bottom corner of your VsCode.
4. Code, after you finish => commit => go to [Our project](https://github.com/chingu-voyages/v42-geckos-team-17), create Pull Request => Merge => Delete branch
5. To delete the branch locally, just run
```
git checkout main
```
```
git branch -d branch_name
```
🔺Synchronize changes on the main branch

6. The task/spike will move to `Done` column automatically

## Link a branch or pull request to issue:
1. You created some branch, you committed it, so...
2. Open a task/spike you want to connect it too
3. If on the right side you don's `Development` option with `Create a new branch for this issue or link a pull request.` then just click `Open in new tab`. In the new tan you'll see `Development`.
4. Click gear icon next to  `Development`=> choose our project => click your branch/pull request
5. Go to [Our project](https://github.com/chingu-voyages/v42-geckos-team-17), create Pull Request, if you haven't already => Merge => Delete branch
6. To delete the branch locally, just run
```
git checkout main
```
```
git branch -d branch_name
```
🔺Synchronize changes on the main branch
