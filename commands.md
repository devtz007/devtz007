# Git Commands — Clear Previous History and Force-Push (Keep Remote & Config)

```bash
git checkout --orphan temp_main
git add README.md
git commit -m 'Initial commit'
git branch -D main
git branch -m main
git push --force --set-upstream origin main
```
