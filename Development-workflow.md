This is a prospective workflow for package and report development.

- Template development: 
  * Edit the bookdown templates in the folder `indicator_bookdown_template-dev` 
  * Test report rendering locally on your branch 
    - See `R-scripts/how to render reports with package.R` for sample report running code
    - Optional/suggested - delete report after proofing
  * Open a pull request to merge the new templates into `main`
  * Merge the templates into `main`, and then migrate to `package`

- Function development:
  * Save new functions in the folder `R-script/package-dev` and test locally
  * Open a pull request to merge the new functions into `main`
  * Merge the functions into `main`, and then migrate to `package`
  * Update package documentation with roxygen