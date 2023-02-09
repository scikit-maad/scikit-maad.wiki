# Packaging best practices 

In order to have a checklist to improve the package, we will maintain this checklist from [pyOpenSci](https://www.pyopensci.org/software-peer-review/how-to/author-guide.html)

Please check the [Python packaging guide](https://www.pyopensci.org/python-package-guide) for more information on the elements
below.

- [x] **Installation** The package can be installed from a community repository such as PyPI (preferred), and/or a community channel on conda (e.g. conda-forge, bioconda).
  - [x] The package imports properly into a standard Python environment `import package-name`.
- [ ] **Fit** The package meets criteria for [fit](https://www.pyopensci.org/peer-review-guide/about/package-scope.html) and [overlap](https://www/pyopensci.org/peer-review-guide/about/package-scope.html#package-overlap).
- [x] **Documentation** The package has sufficient online documentation to allow us to evaluate package function and scope *without installing the package*. This includes:
  - [x] User-facing documentation that overviews how to install and start using the package.
  - [x] Short tutorials that help a user understand how to use the package and what it can do for them.
  - [x] API documentation (documentation for your code's functions, classes, methods and attributes): this includes clearly written docstrings with variables defined using a standard docstring format. *We suggest using the [Numpy](https://numpydoc.readthedocs.io/en/latest/format.html#docstring-standard) docstring format*.
- [ ] Core GitHub repository Files
  - [ ] **README** The package has a `README.md` file with clear explanation of what the package does, instructions on how to install it, and a link to development instructions.
  - [ ] **Contributing File** The package has a `CONTRIBUTING.md` file that details how to install and contribute to the package.
  - [ ] **Code of Conduct** The package has a `Code of Conduct` file.
  - [x] **License** The package has an [OSI approved license](https://opensource.org/licenses).
- [ ] **Issue Submission Documentation** All of the information is filled out in the `YAML` header of the issue (located at the top of the issue template).
- [ ] **Automated tests** Package has a testing suite and is tested via GitHub actions or another Continuous Integration service.
- [x] **Repository** The repository link resolves correctly.
- [x] **Package overlap** The package doesn't entirely overlap with the functionality of other packages that have already been submitted to pyOpenSci.
- [x] **Archive**: The repository DOI resolves correctly.
- [ ] **Version**: Does the release version given match the GitHub release (v1.0.0)?
