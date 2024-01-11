Example for release 1.7.2

1. Make a `pre-release` branch from `develop` to prepare the release 
    - Set the version number in `pyproject.toml`
    - Set the version number in `EasyReflectometry/__init__.py`
    - Eventual other corrections
2. Make a PR for `pre-release` -> `main`, merge with **SQUASH** strategy to form single commit
3. After merge tag commit to be consistent with version number `vx.y.z` (`v1.7.2`)
4. Delete `pre-release`
5. Merge `main` into `develop`
