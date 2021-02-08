## How to contribute to scikit-maad
Improvements and new features are greatly appreciated. If you would like to contribute developing new features or making improvements to the available package, please follow the following steps:

1. Create an issue at [github](https://github.com/scikit-maad/scikit-maad/issues) describing the feature or bug.
2. The development team will determine if the feature should be added, or the bug fixed.
3. Discuss implementation details on the issue thread and reach consensus.
4. Once consensus is reached, start a pull request. Be sure to **always discuss the feature/fix before creating a pull request**.
5. Implement the feature/fix ensuring all test unit pass and full documentation is available and updated.
6. Request code review obnce the pull request is ready for review.
7. Fix requested changes until the pull requested is approved.
8. Once approved, the changes will be merged into the development branch. If necessary, the package will have a new release.

## Development standards
In order to make your contribution best suited and keep a homogeneous package, we ask to follow some basic standards.

### Documentation

Reliable documentation is a must. It will make information easily accessible, helping new users learn quickly. For scikit-maad, we ask to follow the [numpy format](https://numpydoc.readthedocs.io/en/latest/example.html#). This allows us to have compile an online html documentation with [Sphynx](https://www.sphinx-doc.org/en/master/).

### Variable names
- audio signal: `s`
- Frequency sampling or sampling frequency: `fs`
- Spectrogram: `Sxx`
- Regions of interest: should be a pandas DataFrame with columns `min_t`, `max_t`, `min_f`, `max_f`

## Examples and documentation
- See https://scikit-maad.github.io/scikit-maad for a complete reference manual and example gallery.
- In depth information related to the Multiresolution Analysis of Acoustic Diversity implemented in scikit-maad was published in: Ulloa, J. S., Aubin, T., Llusia, D., Bouveyron, C., & Sueur, J. (2018). [Estimating animal acoustic diversity in tropical environments using unsupervised multiresolution analysis](https://doi.org/10.1016/j.ecolind.2018.03.026). Ecological Indicators, 90, 346–355

## About the authors
This work started in 2016 at the Museum National d'Histoire Naturelle (MNHN) in Paris, France. It was initiated by [Juan Sebastian Ulloa](https://www.researchgate.net/profile/Juan_Ulloa), supervised by Jérôme Sueur and Thierry Aubin at the [Muséum National d'Histoire Naturelle](http://isyeb.mnhn.fr/fr) and the [Université Paris Saclay](http://neuro-psi.cnrs.fr/) respectively. Python functions were added by [Sylvain Haupert](https://www.researchgate.net/profile/Sylvain_Haupert), [Juan Felipe Latorre](https://www.researchgate.net/profile/Juan_Latorre_Gil) and Juan Sebastián Ulloa in 2018. New features are currently being developped and a stable release will be available by 2021.

More information soon!
