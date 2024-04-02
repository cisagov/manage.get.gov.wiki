## Overview
A step-by-step guide to creating a release for the registrar's staging environment.

## Steps
1. From the [Releases](https://github.com/cisagov/getgov/releases) tab, make note of the latest staging # _(the staging # for your release should be 1 number higher)_
1. Click the "Draft a new release" button, which leads to a form
1. Above the form, click "Choose a tag" and create a new tag using your staging number _(must be lowercase; e.g., staging-13)_
1. The "Target" should be preset to "main." If it's not, update to "main."
1. In the "Release title" field, input the same text you put in the tag _(but capitalize the "S" in Staging)_
1. Click the "Generate release notes" button above the large input field
1. Double check with the last _staging_ release that there aren't duplicates, delete any that are found. Github did a change and now duplicates are in almost every release if you do a staging release after doing a stable release (and visa versa). 
1. Click "Publish release"