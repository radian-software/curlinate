## How to release new version

* Update version numbers in `CHANGELOG.md` and `pybuild/build.py`
* Create new Git tag, push and set GitHub release
* Publish to PyPI
  ```
  python3 -m build .
  twine upload --repository testpypi dist/curlinate-x.y.z.tar.gz
  twine upload dist/curlinate-x.y.z.tar.gz
  ```
* Test (if desired)
  ```
  python3 -m venv /tmp/venv
  /tmp/venv/bin/pip3 install -i https://test.pypi.org/simple/ curlinate==x.y.z
  /tmp/venv/bin/curlinate --version
  /tmp/venv/bin/python3 -c 'import curlinate; print(curlinate)'
  ```
