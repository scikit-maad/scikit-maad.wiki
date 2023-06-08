Automated tests are fundamental to further develop scikit-maad and are currently being developed for each module.
See the book [Python Packages](https://py-pkgs.org/05-testing#testing-workflow) for further information.

# Dependencies
We use the [pytest](https://docs.pytest.org/en/6.2.x/) Python package to easily test scripts.

# Test a module
## Overview 

1. Create a scrypt under `~/scikit-maad/tests/` with the prefix 'test'. For example: test_shape_features.py
2. Write a test script
3. Run test
```
pytest test_shape_features.py
```

## 1. Create a new script
Go to directory ~/scikit-maad/tests and create a new script with the prefix 'test'.

For example:

```shell
cd ~/scikit-maad/tests
touch test_alpha_indices.py
```

## 2. Write a test script

The test script is like a standard python script with a function per test. The functions must have the prefix 'test'. 
For example:

```python
def test_temporal_median():
    # Compute temporal median
    s, fs = maad.sound.load('../data/spinetail.wav')
    temporal_median_index = maad.features.temporal_median(s)

    # Load expected values
    expected_values = 0.007934564717486147
    
    assert np.allclose(temporal_median_index,expected_values)
```

## 3. Run test

Make sure that you are collecting all the test functions. Then run test and check results.

```shell
pytest --collect-only test_alpha_indices.py
pytest test_alpha_indices.py
```

## 4. Calculating coverage

```shell
cd scikit-maad
pytest tests/ --cov=maad
```