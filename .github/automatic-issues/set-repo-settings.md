
- [ ] This course repository is set to `public`.
&nbsp;
- [ ] GitHub pages is turned on.
  - [ ] Go to `Settings` > `Pages`. Underneath `Source`, choose `main` for the branch and select the `docs` folder. Then click `Save`.  
  - [ ] Check `Enforce HTTPS`.
&nbsp;
- [ ] [Set branch protections settings](https://www.ottrproject.org/setup.html#protect-branches).
  - [ ] `main` branch has been set up:
    - [ ] `Require pull request reviews before merging` box is checked.
    - [ ] `Require status checks to pass before merging` box is checked.
      - [ ] Underneath that `Require branches to be up to date before merging` box is checked.
  - [ ] You may need to add `jhudsl-robot` to the "Bypass list" at the top of the page, so it can run some of the workflows without a pull request. Click "+ Add bypass" and start typing the name to add. 
  - [ ] Click `Save` at the bottom of the page!
&nbsp;
- [ ] [Google Analytics is set up](https://www.ottrproject.org/more_features_ganalytic.html). Follow directions for Quarto-based courses.
  - [ ] In the `_quarto.yml` file, replace "XXX" with the property code.
