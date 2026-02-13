> [!NOTE]  
> **Estimated duration: 2 hours**. Take your time to verify the correct building of the new version, test the functions and be sure about the compatibility of the new release.

## Before you begin
- Increment version number in file `maad/version.py`
- Add a Tag for this release on `production`: click on [Release](https://github.com/scikit-maad/scikit-maad/releases) to open the release/tag page. On the new page, click on Draft a new release and fill the form.

- Merge branch `production` to `master` branch. Create pull request on [GitHub](https://github.com/scikit-maad/scikit-maad/pulls). You will need a reviewer.

Click on the “Pull requests” tab > Click “New pull request” > Select branches
base: → the branch you want to merge into (e.g., master)
compare: → the branch you want to merge from (e.g., production)

## 1. Set up your environment

Install or update flit.
```bash 
pip install flit
pip install flit --upgrade
```

Set up a .pypirc file on home directory. This is used to tell where to upload the distributions. More information [here](https://packaging.python.org/en/latest/specifications/pypirc/).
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

> [!NOTE] 
> Two-Factor Authentication (2FA): For setting a new Token you will need to contact [juansulloa](https://github.com/juansulloa). Check phone.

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

`flit publish --repository pypi`