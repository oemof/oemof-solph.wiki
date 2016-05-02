### Preparation
* Start a reminder issue a few days before the release (e.g. [issue #29](../issues/29))
Leave this issue open until the release is done and close it with a comment to inform the other developers.
* Test the examples and start in issue for non working examples.
* Keep an eye on open issues that are set to your release but seem to be forgotten.
* Make sure you have a pypi account with the rights to update [oemof](https://pypi.python.org/pypi/oemof) or ask somebody to upload the release for you.

### Day of release
* Close "forgotten" issues with a recapitulatory comment or set them to a later release if they are still important.
* Set a release branch to avoid conflicts with other uses while the release progress.
* Run examples and tests
* Fix bugs if possible or remove merges/commits that causes the bugs from the release branch.
* Check the whatsnew-file and create a new one for the next release in the [whatsnew-folder](../tree/dev/doc/whatsnew).
* Check if the *latest* documentation looks right at [readthedocs](http://oemof.readthedocs.org). [Start](https://readthedocs.org/projects/oemof/builds/) the compile process manually or it might take a time (could be obsolete now because github is now webhooked with rtd).
* Change the version number at [VERSION](../blob/dev/VERSION) and [__init__py](../blob/dev/oemof/__init__.py).
* If everything seems to work, merge the release branch into the master branch **and** the dev branch.
* Remove the obsolete release branch.
* Set a [release on github](../releases). Select the **master** branch (default: dev)! A label is set automatically.
* Use `git fetch` to see the label in your local master branch.
* Register the version at pypi. Using the command `python setup.py register sdist upload`. Make sure you checked out the master branch. _(you will need a pypi account which is affiliated with the oemof group)_
* (TO BE DISCUSSED: Build the doccumentation locally with ``sphinx-build -b html oemof/doc/ builddir`` and upload it at [pypi](https://pypi.python.org/pypi?:action=pkg_edit&name=oemof)., see https://github.com/oemof/oemof/issues/1#issuecomment-174558386)
* [Start](https://readthedocs.org/projects/oemof/builds/) the building of the documentation on RTD for the new version and the stable version (could be obsolete now because github is now webhooked with rtd).
* Add a link in the [whatsnew.rst file](../tree/dev/doc/whats_new.rst). Open the file locally or use the *RAW* button to see the links.
* Write a post in the [wordpress blog](https://oemof.wordpress.com/).
* Close the release issue with informations for the community and relax (e.g. [issue #29](../issues/29), [issue #108](../issues/108)).

### Documentation on pythonhosted.org

The documentation on pythonhosted.org should only provide a small description and a link to the documentation on readthedocs which is always up-to-date. To update the documentation on pythonhosted.org, go to the lastest release e.g. https://pypi.python.org/pypi/oemof/0.0.6 an click on "releases" in the package admin interface (user rights required). Save the HTML-Code below or a modified version in your text editor as index.html to your local file system. Now zip the file and upload it to pythonhosted.org as explained in the interface under "releases".

    <html>
    <head><title>Open Energy System Modeling Framework (oemof)</title></head>
    <body>
    <p>
    Oemof stands for "Open Energy System Modeling Framework" and provides a free, open source and clearly documented model to analyse energy supply systems. It is developed in Python and designed as a framework with a modular structure containing several packages which communicate through well defined interfaces.
    </p>
    <p>
    Full documentation can be found at <a href="http://oemof.readthedocs.org">http://oemof.readthedocs.org</a>.
    </p>
    </body>
    </html>