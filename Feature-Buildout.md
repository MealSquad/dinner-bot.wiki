## Git Runbook
1. Checkout master branch
    - ```git checkout master```
    - ```git status```
        - Should have a result like this: 
            - **Switched to branch 'master'**
            - **Your branch is up to date with 'origin/master'.**
                - If this last one doesn't show up - Look into this [git remote documentation](https://git-scm.com/book/be/v2/Git-Basics-Working-with-Remotes), it's likely your local master branch not set to follow the appropriate remote branch
2. Create feature branch
    - ```git checkout -b featureBranch```
3. Build out your feature!
4. When you are satisfied with your changes, locally check that the project still builds
    - ```gradle build```
    - ```git add -u```
    - ```git commit -m "Commit message"```
        - If you want to meld new changes (very small changes: typos, etc) use ```git commit --amend --no-edit```
    - ```git push origin featureBranch:featureBranch```

## Github Pull Requests
1. Go to the pull request tab in this repo to see a request for a new pull request between featureBranch and master.
2. Connect associated issue with pull request (from inside pull request conversation).
3. Add reviewers
4. Rebase and merge
    - If multiple commits, use 'Squash and merge' option

## FAQ
Q: What if I submit a pull request and get comments requesting code changes?  
1. Apply code changes on local branch and _**create a new commit**_ with the changes
2. Run the following: ```git push origin featureBranch```

Q: What if I'm working on a featureBranch and someone else has a pull request merged into master?  My code will produce merge conflicts thanks to this divergence in commits
1. A good safeguard before submitting your work is to rebase your feature branch against the master branch which essentially replays your commits on top of **new** commits from the master branch (make sure it is up to date - ```git pull```)
    - From your feature branch ```git rebase master```
        - This could cause some nasty merge errors which may require an interactive rebase to solve ```git rebase -i master```


## Resources
[git rewriting history](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)  
[git basic merge](https://git-scm.com/book/pt-pt/v2/Ramifica%C3%A7%C3%A3o-do-Git-Basic-Branching-and-Merging#_basic_merging)  
[git basic rebase](https://git-scm.com/book/pt-pt/v2/Ramifica%C3%A7%C3%A3o-do-Git-Rebasing)
