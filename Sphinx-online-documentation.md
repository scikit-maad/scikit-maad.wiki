We use Sphinx to automatically generate an html version of the documentation. The html documentation is then uploaded to Github Pages for online access. There is an independent repository for the documentation. To update it you need to first clone it.

## Dependencies

To update the documentation you will need the last Sphinx version and two extensions: the web page theme (sphinx_rtd_theme), and the gallery of examples (sphinx-gallery).

```bash
pip install -U sphinx
pip install sphinx_rtd_theme sphinx-gallery sphinx_autodoc_typehints numpydoc
```

## Documentation format

The documentation is done using the **[numpydoc format](https://numpydoc.readthedocs.io/en/latest/example.html#r1a7d9ce27141-1)**. Please take into account the spaces between sections and a correct indentation in the paragraphs.

## Update the html documentation
From a Unix terminal, follow these steps:

1. To begin, go to the scikit-maad repository and make sure you are up to date with the latest updates on the remote repository
```
cd ~/scikit-maad/
git pull
```
In addition, revise that the file doc/conf.py has the correct year on line `copyright = '2024, scikit-maad development team'`


2. Go to the sphinx directory

`cd ~/scikit-maad/docs/`

3. Check that the directory `~/scikit-maad/docs/_static` exists. If it is not there, make the new directory.

`mkdir _static`

4. Remove the current documentation: `make clean`

5. Generate new documentation: `make html`

6. If necessary, fix errors and warnings.

Whenever the documentation is updated, it is necessary to first do the commands `make clean` and then `make html`. If the general structure of the documentation is modified it is necessary, before doing these commands, to remove the directories `_autosummary` and `_auto_examples`.

7. The new web documentation can be checked in the build directory: `~/scikit-maad/docs/_build/html/`

8. If the documentation is ok, copy the html pages to the documentation repository `~/scikit-maad.github.io/docs/`
Note that the web documentation is on a different repository ([link doc repo](https://github.com/scikit-maad/scikit-maad.github.io)).

```
cd .. # go back to the root directory
cp -a docs/_build/html/. ../scikit-maad.github.io/docs/
```
9. Commit and push changes to the **scikit-maad repository**:

```
git add *
git commit -m 'Updating string for documentation'
git push origin production
```


10. Go to the **documentation repository** and push the new documentation to Github:

```
cd ../scikit-maad.github.io/
git add .
git commit -m 'Updated documentation ...'
git push origin master
```

After some minutes, the documentation will be available online.
