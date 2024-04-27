> [!NOTE]  
> **Estimated duration: 2 hours**. Take your time to verify the correct building of the new version, test the functions and be sure about the compatibility of the new release.

# UPDATED WAY OF PACKAGING

## Before you begin
- Increment version number in file `maad/version.py`
- Add a Tag for this release on `production`: click on [Release](https://github.com/scikit-maad/scikit-maad/releases) to open the release/tag page. On the new page, click on Draft a new release and fill the form.
- Merge branch `production` to `master` branch. Create pull request on [GitHub](https://github.com/scikit-maad/scikit-maad/pulls). You will need a reviewer.

## 1. Set up your environment

Install or update flit.
```bash 
pip install flit
pip install flit --upgrade
```

Set up a .pyprc file on home directory. This is used to tell where to upload the distributions. More information [here](https://packaging.python.org/en/latest/specifications/pypirc/).
```bash
[distutils]
index-servers =
   pypi
   testpypi

[pypi]
repository = https://upload.pypi.org/legacy/
username = __token__
password = XXXXXXXXX

[testpypi]
repository = https://test.pypi.org/legacy/
username = __token__
password = XXXXXXXXX
```
As of June 2023, TestPyPi and PyPi does not allow to upload a package release using user and password. You will need to open an account and set up an API token. More information [here](https://pypi.org/help/#apitoken). 

## 2. Revise `pyproyect.toml` file
* Update dependencies:
Check how to add dependencies to avoid problems with installation.
https://pip.pypa.io/en/latest/topics/dependency-resolution/#dealing-with-dependency-conflicts
* Update contact information

## 3. Build distribution
Note: flit forces you to commit all changes before building. so run `git commit` before building.
```bash
flit build
```
Check that build is ok looking at new files on `/dist` folder

## 4. Upload distribution to testpypi
```
flit publish --repository testpypi
```

## 5. check if module can be installed in a virtual environment 

Install pip into your virtual environment. Then, don't forget to add the argument --extra-index-url https://pypi.org/simple/ in order to be able to install the other packages that are required to run scikit-maad
```bash
conda create --name test_venv
conda activate test_venv
conda install pip
pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ scikit-maad==<version>
conda list
```
Note: dependencies do not resolve well on TestPy, so you will have to install dependencies manually.
https://stackoverflow.com/questions/72907182/python-pip-pip-install-cannot-find-a-version-that-satisfies-a-requirement-des

Note: In Unix, it might be necessary to clear the shell variable $PYTHONPATH since this points to the local version of scikit-maad. From the Unix Shell type:
```bash
unset PYTHONPATH
```

## 6. Make all the necessary tests and check that the information is correctly displayed in TestPyPi.

Take your time to verify the examples and make tests to be sure that the new version is running correctly.

## 7. Once everything is correct, upload to PyPi.

`flit publish —repository pypi`

# DEPRECATED WAY OF PACKAGING

Basic info for configuring setup.py and uploading the package to Pypi
---------------------------------------------------------------------

**Note**: The way Python packages is shifting and this set of instructions will need to be modified soon. More info [here](https://setuptools.readthedocs.io/en/latest/userguide/quickstart.html#id2).

Easiest is to use setuptools. See web page: https://setuptools.readthedocs.io/en/latest/setuptools.html#basic-use
More info -> https://docs.python.org/3.7/distutils/setupscript.html)

### 1. Prepare account user and password and update tools 
You will need a [TestPyPi](https://packaging.python.org/guides/using-testpypi/) account and ask collaborators for the user and password of scikit-maad [PyPI](https://pypi.org/) account.

Update the tools needed: setuptools and twine
```bash 
conda update setuptools
conda update twine
```

If you are using pip, use:

```bash 
pip install setuptools --upgrade
pip install twine --upgrade
```

### 2. Edit files setup.py and maad/version.py

* New version name
* Update dependencies
* Update contact information

### 3. Remove old distributions and compile the packaging

```bash
cd ~/scikit-maad/
python3 setup.py clean
python3 setup.py sdist bdist_wheel
```

more info -> https://packaging.python.org/tutorials/packaging-projects/#generating-distribution-archives

### 4. Upload and try on testPyPI

Open account at [TestPyPi](https://packaging.python.org/guides/using-testpypi/)
If every thing is setup, just run on the terminal:

`python3 -m twine upload --repository-url https://test.pypi.org/legacy/ dist/*`

### 5. check if module can be installed in a virtual environment 

Install pip into your virtual environment. Then, don't forget to add the argument --extra-index-url https://pypi.org/simple/ in order to be able to install the other packages that are required to run scikit-maad
```bash
conda create --name test_venv
conda activate test_venv
conda install pip
pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ scikit-maad==<version>
conda list
```

Note: In Unix, it might be necessary to clear the shell variable $PYTHONPATH since this points to the local version of scikit-maad. From the Unix Shell type:
```bash
unset PYTHONPATH
```
### 6. Make all the necessary tests and check that the information is correctly displayed in TestPyPi.

Take your time to verify the examples and make tests to be sure that the new version is running correctly.

### 7. Once everything is correct, upload to PyPi.

`twine upload dist/*`