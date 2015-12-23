### Preparation
* Start a reminder issue a few days before the release (e.g. [issue #29](../../issues/29))
Leave this issue open until the release is done and close it with a comment to inform the other developers.
* Test the examples and start in issue for non working examples.
* Keep an eye on open issues that are set to your release but seem to be forgotten.

### Day of release
* Close "forgotten" issues with a recapitulatory comment or set them to a later release if they are still important.
* Set a release branch to avoid conflicts with other uses while the release progress.
* Run examples and tests
* Fix bugs if possible or remove merges/commits that causes the bugs from the release branch.
* If everything seems to work, merge the release branch into the master branch **and** the dev branch.
* Check the whatsnew-file and create a new one for the next release in the [whatsnew-folder](../../tree/dev/doc/whatsnew).
* Set a [release on github](../../releases). Select the **master** branch (default: dev)! A label is set automatically.

* Write a post in the [wordpress blog](https://oemof.wordpress.com/).

### Informations
* 
* Write a
