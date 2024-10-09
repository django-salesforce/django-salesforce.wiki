(internal Wiki for project developers)

# django-salesforce Release Process

This process is largely handled by @philchristensen, who holds the credentials for the following:

* **PyPI**: pchriste
* **Salesforce**: djangosalesforce@gmail.com.dev
* **GMail**: djangosalesforce@gmail.com

It's worth noting that Phil should make sure that @hynekcer has these credentials as well. Perhaps after confirming this info with the next release.

## Testing steps
The [GitHub Actions test configuration](/django-salesforce/django-salesforce/blob/main/.github/workflows/main.yml) relies on [secret environment variables](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/store-information-in-variables). To run the tests successfully, just ensure new PR submissions are pushed as branches using the first part of the command-line instructions:

    git checkout -b hynekcer-django-4.2alpha origin/master
    git pull https://github.com/hynekcer/django-salesforce hynekcer-django-4.2alpha
    git push -u origin hynekcer-django-4.2alpha:actions-django-4.2alpha

(Only one Salesforce test can run on the same database and wherefore tests are triggered only by branches "actions*" and "main".)

## Release steps
1. Check the version number `in salesforce/__init__.py` and `CHANGELOG.rst` and the release date in CHANGELOG.rst.
2. Add semantic version tag (`vX.Y.Z`) to final commit.
3. Create draft GitHub release for the new tag.
4. Upload release to PyPI
5. (optional) Upload generated *.whl files to draft release
6. Add PyPI release URL to draft release
7. Publish release

## Uploading a release to PyPI
1. Configure `.pypirc` with PyPI credentials (these now use username `__token__` and an API token for the password)
2. Ensure you have the installed latest versions of `pip`, `build`, ~`wheel`~, and `twine`
3. Make sure you've pulled the latest update to `main`
4. Build a release with: `python -m build` ~`python setup.py sdist bdist_wheel`~
5. Upload the created files in `dist` with: `twine upload -r pypi dist/django-salesforce-5.0.2.tar.gz dist/django_salesforce-5.0.2-py3-none-any.whl`
6. Confirm the release at: https://pypi.org/project/django-salesforce/

## Testing PRs
1. Follow the "command-line instructions" in the PR
2. Push the new branch up to the origin

## Release an AGPL version
(prerequisite: create a local branch `agpl-main` from `django-salesforce-agpl/main`)

1. Check the release date in django-salesforce CHANGELOG.rst
2. Merge `django-salesforce/main` into `agpl-main`
   A commit message can be e.g. " Merge remote-tracking branch 'django-salesforce/main' v5.0.2 into agpl-main"
3. Check that no test is running in django-salesforce because the next step triggers a new test in the same Salesforce instance
4. git push agpl-main django-salesforce-agpl:main
5. Continue by step 3 like in django-salesforce release
