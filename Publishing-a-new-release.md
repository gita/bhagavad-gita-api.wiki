> **Note** This page is for maintainers only

You can push from the command line (running `make release`), but that's not the recommended way. It takes time to build and push packages. That will be a waste of your time. If the tests have passed and everything is working as expected, just create a new release on GitHub.



**Automatically Pushing**

details coming soon!
Before creating a new release make sure that pyproject.toml is updated with the new version.


> **Critical** You cannot push package to pypi when the version in pyproject.toml is same.