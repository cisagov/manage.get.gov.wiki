## Overview

A step-by-step instruction guide to creating a release

## Steps

1. Check the staging logs on cloud.gov to check for any errors in the current staging release. 
1. Navigate to [https://github.com/cisagov/getgov/tags](https://github.com/cisagov/getgov/releases)
1. Find the desired staging release (it should normally be from 2-5 days ago). Save the release tag.
1. In a terminal window run `git checkout releaseTag` (where releaseTag is the tag from the step above). Run `git log` to verify that latest commits you see are recent.
1. In the same window run `git tag newTag` (note, tag must start with v and that the v is lowercase, for example v0.5.0). Tags use [semantic versioning](https://semver.org/) (the next version after 0.9.0 is 0.10.0). Go to version 1.0.0 when the code is ready for use by the public.
1. In the same window run `git push origin newTag`. This will trigger the stable deploy workflow since the tag starts with a "v". Verify that the workflow is running [here](https://github.com/cisagov/manage.get.gov/actions/workflows/deploy-stable.yaml).
1. Navigate back to [https://github.com/cisagov/getgov/releases](https://github.com/cisagov/getgov/releases)
1. Click on Draft a New Release
1. Select the tag that you just made
1. Click Generate Release Notes
1. If you made this release after the staging release you may see no changes appearing. In this case, go to the staging release that you based this release off of (which ever releaseTag you used). Then copy the release notes from that and place in the body of these release notes.
1. Click Publish release
1. Once the release workflow finishes, log in and check that stable is working as expected
1. Check the stable logs for any errors


## Notes
The deploy action will run as soon as you push the new tag, it does not wait until you make a release. The release is just for documentation.