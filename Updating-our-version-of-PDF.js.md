This version of PDF.js contains a [tweaked and built version](https://github.com/mozilla/pdf.js/compare/master...5app:pdf.js:master)  of mozilla/pdf.js web player. We'll refer to mozilla/pdf.js as the `upstream` repo.

```sh
# Add the upstream repository
git remote add upstream git@github.com:mozilla/pdf.js.git
```

To update this origin with a version of mozilla/pdf.js

```sh
# Create a new branch e.g. 
git checkout -b upstream-version-v3.7.107

# Update the upstream tags
git fetch upstream

# Merge in the new changes from v3.7.107
git merge v3.7.107

# Rebuild the minified-legacy scripts
npx gulp minified-legacy
```

Then usual, git add, commit, push