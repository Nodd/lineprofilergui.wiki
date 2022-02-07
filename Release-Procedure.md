# Release Procedure

## Preparation

* Prepare local git repo

  ```bash
  git restore . && git switch master && git pull upstream master
  git clean -xfdi
  ```

* Update `__version__` in `__init__.py` (remove ".dev")

* Build wheel and archive

  ```bash
  python -m build
  ```

# Release

* Upload distribution packages to PyPI

  ```bash
  twine upload dist/*
  ```

* Commit

  ```bash
  git commit -am "Release X.Y.Z"
  git tag -a vX.Y.Z -m "Release X.Y.Z"
  ```

# Post-release

* Update `__version__` in `__init__.py` (increment and add `.dev`)

  ```bash
  git commit -am "Set __version__ to dev"
  git push origin master --tags
  ```

* Create a [GitHub release](https://github.com/Nodd/lineprofilergui/releases) from the tag
