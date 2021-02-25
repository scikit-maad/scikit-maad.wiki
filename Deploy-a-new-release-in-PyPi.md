Basic info for configuring setup.py and uploading the package to Pypi
---------------------------------------------------------------------

1. Edit file setup.py
Information related to setup.py.
Easiest is to use setuptools. See web page: https://setuptools.readthedocs.io/en/latest/setuptools.html#basic-use
More info -> https://docs.python.org/3.7/distutils/setupscript.html)

2. Compile the packaging
`python3 setup.py sdist bdist_wheel`

more info -> https://packaging.python.org/tutorials/packaging-projects/#generating-distribution-archives

3. Upload and try on testPyPI
Open account at test pypi:
https://packaging.python.org/guides/using-testpypi/

If every thing is setup, just run on the terminal:
`python3 -m twine upload --repository-url https://test.pypi.org/legacy/ dist/<name_ofdist.whl>`

4. check if module can be installed in a virtual environment
```bash
conda create --name test_venv
conda activate test_venv
pip install -i https://test.pypi.org/simple/ scikit-maad==<version>
conda list
```
5. remaining issue:
__init__ file is not copied because of problems with namespace setuptools. But where to put them then?