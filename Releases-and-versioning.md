## How this project does releases and versioning

The version number for a release is defined in only once place: The release tag on Github.
Packages built after a release will automatically be named according to the tag.
Additionally, a file containing the version number will automatically be added to all packages and installed, so that scripts can read it and report the correct version.

This means that all parts of the software will be released at the same time and have the same version number. The version number will be the same for all platforms.

This project uses [Semantic Versioning](http://semver.org/).
In short, this means that given a version number MAJOR.MINOR.PATCH, the:
* MAJOR version increases when there are incompatible API changes,
* MINOR version increases when there is added functionality in a backwards-compatible manner, and
* PATCH version increases when there are backwards-compatible bug fixes.

