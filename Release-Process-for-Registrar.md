## Overview

A step-by-step instruction guide to creating a release

## Steps

1. Navigate to [https://github.com/cisagov/getgov/tags](https://github.com/cisagov/getgov/releases)
2. Click on Draft a New Release
3. Name the release
4. Create a tag (note, tag must start with v, for example v0.5.0)

    Tags use [semantic versioning](https://semver.org/) (the next version after 0.9.0 is 0.10.0). Go to version 1.0.0 when the code is ready for use by the public.

5. Add the release notes
6. Click Publish release
7. Go to [https://github.com/cisagov/getgov/actions/workflows/migrate.yaml](https://github.com/cisagov/getgov/actions/workflows/migrate.yaml)
8. Click "Run Workflow"