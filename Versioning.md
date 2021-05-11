# Steps to create a new release and sending it on Zenodo

## 1. Creation of a new release
Every time a version is functional (even partially) it's good to save it which means that we need to create a tag.

Here is a link about tags and github : https://www.toolsqa.com/git/github-tags/ 

### 1.1 Tag creation
A tag can be created directly on Github (by creating a release, which is not always desirable), locally by command line or by using a Git client software (eg GitKraken)
Command line to create a tag locally: 
$ git tag -a my-tag -m comments-between-double-quote.
Example for tag v1.0:
$ git tag -a v1.0 -m "function toto v0.2.0"

### 1.2 Push the local tag to remote Git
Then you have to push the tag created locally so that it is visible on the git.
Command line to push the tag : 
$ git push origin my-tag
Example for tag v1.0:
$ git push origin v1.0

with GitKraken:
* Right click on the commit where you want to create the tag.
* Possibility to annotate the tag (visible only locally)
* To push it on the git: right click on the tag -> push

All shared tags for a project appear in “release” on Github, under the tag tab. 

To consult the list of tags locally: 
$ git tag
To view the details of a tag: 
$ git show nom-tag

### 1.3 Find tags on Github
All tags are visible in chronological order by clicking on Release in the menu bar on the right or by clicking on the tags tab in the horizontal menu bar (next to the number of branches and the name of the selected branch).

See the code associated with a tag:
* click on the name of the branch, then choose the tags tab and finally click on the desired tagged version

### 1.4 Create a release from a tag
Github calls “real” releases and also tags as release, but not all tags are “real” releases. To transform a tag into a real release, you must first find the tag in the list :
* click on its name (for example v1.0), then on “edit tag” and fill in the various fields and publish the release by clicking on “publish release".

Releases can be referenced, for example by Zenodo and have a DOI for each release.  

## 2. Automatic management of version publications: Zenodo

1. Creation of a Zenodo account associated with Github :
* Authentication directly via Github. Please note, you must be connected to the Scikit-Maad account otherwise, Zenedo will be attached to your personal account and it will not be possible to automatically add releases to Zenedo.
2. TO automatically reference the releases (= create a unique DOI), you must configure the connection between Zenedo and the Github of the account used for the connection to Zenedo:
In Settings-> Github
* Enabled Repositories (on) and select the repo (i.e. Scikit-Maad)
* Create a release on Github if no release exists, otherwise Zenedo will automatically upload the releases from the repo, test them (in particular see if each release is different) and assign them a DOI.

Zenedo online help: https://help.zenodo.org/ and for developers 


## Versioning
- See https://semver.org/

Short resume from https://stackoverflow.com/questions/3826580/what-rules-does-software-version-numbering-follow  
The usual method I have seen is X.Y.Z, which generally corresponds to major.minor.patch:
* Major version numbers change whenever there is some significant change being introduced. For example, a large or potentially backward incompatible change to a software package.
* Minor version numbers change when a new, minor feature is introduced or when a set of smaller features is rolled out.
* Patch numbers change when a new build of the software is released to customers. This is normally for small bug-fixes or the like.

Other variations use build numbers as an additional identifier. So you may have a large number for X.Y.Z.build if you have many revisions that are tested between releases. I use a couple of packages that are identified by year/month or year/release. Thus, a release in the month of September of 2010 might be 2010.9 or 2010.3 for the 3rd release of this year.

There are many variants to versioning. It all boils down to personal preference.

For the "1.3v1.1", that may be two different internal products, something that would be a shared library / codebase that is rev'd differently from the main product; that may indicate version 1.3 for the main product, and version 1.1 of the internal library / package.