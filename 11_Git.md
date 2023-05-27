## Remove history
To remove all history but the creation date and last commit:
### get the creation date
inside current repo check the creation date
```
git log --reverse
```
### clone repo
clone only the last commit:
```
git clone --no-hardlinks --depth=1 URL NEW_DIRECTORY
cd NEW_DIRECTORY
```
### check size & last commit
```
du -sh .git
git log
```
### create an orphan branch
```
git checkout --orphan new-root
```
### make commit
```
git add .
git commit 'removed repo history'
```
### change repo creation date
change the date to your desired date (in the first step)
```
git filter-branch --env-filter 'if [ "$GIT_COMMIT" = "$(git rev-list --max-parents=0 HEAD)" ]; then export GIT_AUTHOR_DATE="2022-11-11 12:00:00"; export GIT_COMMITTER_DATE="2022-11-11 12:00:00"; fi' new-root
```
### check date
```
git log --reverse
```
### update branches 
```
git remote remove origin
git remote add origin URL
git branch -D master
```
### change your current branch name
```
git branch -m new-root main
```
### update remote repo
```
git push --set-upstream origin main
git push origin --delete master
```
