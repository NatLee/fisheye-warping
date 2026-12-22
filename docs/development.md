[Back to the README](../README.md)

# Development

```bash
git clone https://github.com/NatLee/fisheye-warping.git
cd fisheye-warping
pip install -e ".[test]"
pytest
```

`tox` runs the same checks as CI: the package manifest, the package metadata and the tests. Some tests
recompute the 1.0 formulas point by point, so any change to the output geometry shows up as a failing
test. CI runs on Ubuntu with Python 3.8 to 3.14, and on Windows and macOS with Python 3.12.

The images in the README and in [How it works](how-it-works.md) are real output of the tool: `docs/images/round-trip.jpg` comes from
`docs/images/101-fisheye.jpg`, and `docs/images/how-it-works.jpg` from a generated colour wheel.
