Welcome to the esp_data_aggregation wiki!

What to do if you accidentally commit a file that is too large (>100MB)
- open terminal
- navigate to git directory (DIR on Windows, ls on Mac)
- run git reset --soft HEAD~1
- this undoes your last commit
- remove the large file from your commit (add to gitignore) and re-commit