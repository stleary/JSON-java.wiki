* Decide on a commit checkpoint. Usually this will be the latest commit.
* Decide on a release label. We do not use semantic versioning because historically releases have been by date, and because the project is in maintenance mode - no design or major API changes are being accepted. Instead we use a date format: YYYYMMDD. Usually this will be the day of the release, since you have to make a file change to README to document the release (see next item).
* Update the README Release history section with the release number and a brief description of the changes included in this release.
* On GitHub, navigate to Releases > Draft a new release. Enter the release label. Choose the release branch. Usually this will be the master branch. For the text, a very brief description will suffice. We do not include binary files in the release. Publish.


For more information, see [https://help.github.com/articles/creating-releases/](https://help.github.com/articles/creating-releases/)