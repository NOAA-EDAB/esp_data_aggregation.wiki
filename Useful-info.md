Welcome to the esp_data_aggregation wiki! Here are some collected tidbits for troubleshooting.

# Github

## Git workflow key
![](https://ohi-science.org/assets/blog_images/workflow_more_info.jpg)
Useful info from the [Ocean Health Index blog](https://ohi-science.org/news/github-going-back-in-time).

## Cleaning up your .git folder (using the terminal)
- Quick clean: run `git gc`
- In-depth cleaning:
  - Run `git gc` as a first pass
  - Check if any deleted branches are still listed in the packed-refs file in the .git folder 
  - If so, delete the lines of the pack file containing the deleted branches' names
  - Run `git reflog expire --all --expire=now`
  - Run `git gc --prune=now --aggressive`
  - Admire how much space you have freed up on your computer

## What to do if you accidentally commit a file that is too large (>100MB)
- open terminal
- navigate to git directory (`DIR` on Windows, `ls` on Mac)
- run `git reset --soft HEAD~1`
- this undoes your last commit
- remove the large file from your commit (add to gitignore) and re-commit

## If you accidentally commit a bunch of files to the wrong branch (ex, with Github Actions)
- Run `git push -f origin HEAD^:main` (or whichever branch you made the mistake on)
- This undoes the most recent commit on the remote and locally. 
- The commit is entirely gone. You can't recover it. Beware!

# Windows

## Windows problems
- Windows does not recognize case in file names! Do *not* use upper/lowercase as the sole differentiator between files!

# R

## R quirks
- Code chunks used to produce figures *cannot* have underscores or spaces in their name (or else the figure numbers will not render properly)
- If rendering to Word with captions, put two empty lines before and after code chunks containing figures, and place only one figure in each code chunk. Otherwise, captions will not be printed. Alternatively, you can separate figures in the same code chunk with `cat("\n\n")`

## Rmarkdown

A [good resource](https://emilyriederer.netlify.app/post/rmarkdown-driven-development/#project) on coding in Rmarkdown.

## Writing R packages
- DESCRIPTION file
  - **Depends:** Version of R (if applicable), plus any packages that need to be **loaded**
  - **Imports:** Packages that are called with `::` and necessary for your package to run
  - **Suggests:** Packages that are called with `::` and **not** necessary for your package to run (ex, used only in vignettes)
- When a function creates an internal variable, bind the variable locally by assigning it a value of `NULL` at the beginning of the function, as shown in option two [here](https://www.r-bloggers.com/2019/08/no-visible-binding-for-global-variable/)

# Random
- Check out some [repo information](https://api.github.com/repos/NOAA-EDAB/esp_data_aggregation)

