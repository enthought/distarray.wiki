Here are the steps to cutting a DistArray release:

1. Make sure all the examples still work and the tests pass
1. Update the API docs: `distarray/docs/source/distarray.rst` and friends
1. Update any other related docs (in `docs`, `README.rst` etc.)
1. Add release notes document: `distarray/docs/source/releases/release-<version>.rst`
1. Update `MANIFEST.in` (if necessary; check the output of `python setup.py sdist`)
1. Bump version numbers in code and docs to release version (probably just remove `-dev`)
1. Tag release and push to GitHub
1. Edit release notes on GitHub (just use the release notes document)
1. Add a version of the docs on `distarray.readthedocs.org` for the tagged version
1. Push release to PyPI
1. Announce release (on mailing lists)
1. Bump version numbers in code and docs to  `<next-version>-dev`

**Note**: We follow Semantic Versioning (http://semver.org/)