# Protocol
1. Make a `pre-release` branch from `develop` to prepare the release 
    - Set the version number in `pyproject.toml`
    - Set the version number in `EasyReflectometry/__init__.py`
    - Eventual other corrections
2. Make a PR for `pre-release` -> `main`, merge with **SQUASH** strategy to form single commit
3. After merge tag commit to be consistent with version number `vx.y.z` (fx. `v1.7.2`)
4. Delete `pre-release`
5. Merge `main` into `develop`
6. On GitHub create a new release in hand

# What happens
1. Any push to `pre-release` or `master` triggers the `package` pipeline
    - This produces an artifact for each of the specified python versions

