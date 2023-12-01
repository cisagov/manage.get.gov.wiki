## Overview

A step-by-step instruction guide to creating a release

## Steps

1. Navigate to [https://github.com/cisagov/getgov/tags](https://github.com/cisagov/getgov/releases)
2. Find the desired staging release (it should normally be from one week ago). Save the release tag.
3. In a terminal window run `git checkout releaseTag` (where releaseTag is the tag from the step above)
4. In the same window run `git tag newTag` (note, tag must start with v, for example v0.5.0). Tags use [semantic versioning](https://semver.org/) (the next version after 0.9.0 is 0.10.0). Go to version 1.0.0 when the code is ready for use by the public.
5. In the same window run `git push origin newTag`
6. Navigate back to [https://github.com/cisagov/getgov/tags](https://github.com/cisagov/getgov/releases)
7. Click on Draft a New Release
8. Name the release the same as the tag
9. Add the release notes
10. Click Publish release
11. Go to [https://github.com/cisagov/getgov/actions/workflows/migrate.yaml](https://github.com/cisagov/getgov/actions/workflows/migrate.yaml)
12. Click "Run Workflow"
13. Log in and check that stable is working as expected