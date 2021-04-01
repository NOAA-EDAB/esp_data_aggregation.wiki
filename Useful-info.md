Welcome to the esp_data_aggregation wiki! Here are some collected tidbits for troubleshooting.

## Git workflow key
![](https://ohi-science.org/assets/blog_images/workflow_more_info.jpg)
Useful info from the [Ocean Health Index blog](https://ohi-science.org/news/github-going-back-in-time).

## What to do if you accidentally commit a file that is too large (>100MB)
- open terminal
- navigate to git directory (`DIR` on Windows, `ls` on Mac)
- run `git reset --soft HEAD~1`
- this undoes your last commit
- remove the large file from your commit (add to gitignore) and re-commit

## Windows problems
- Windows does not recognize case in file names! Do *not* use upper/lowercase as the sole differentiator between files!

## R quirks
- Code chunks used to produce figures *cannot* have underscores or spaces in their name (or else the figure numbers will not render properly)
- If rendering to Word with captions, put two empty lines before and after code chunks containing figures, and place only one figure in each code chunk. Otherwise, captions will not be printed. Alternatively, you can separate figures in the same code chunk with `cat("\n\n")`

## Random
- Check out some [repo information](https://api.github.com/repos/NOAA-EDAB/esp_data_aggregation)

