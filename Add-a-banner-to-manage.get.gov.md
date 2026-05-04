We sometimes need to put up a banner on the registrar to inform our users about an event. (Because they are different sites, this banner is [different than the one on get.gov](https://github.com/cisagov/get.gov/wiki/Add-a-banner-to-get.gov), though the content is often the same.)

### 1. Decide which type of alert is appropriate.

<img width="836" height="414" alt="image" src="https://github.com/user-attachments/assets/3189ad4a-7bbd-494d-854c-b4181aae8594" />

  * 🟦 **Informative (blue)**: [src/registrar/templates/includes/banner-info.html](https://github.com/cisagov/manage.get.gov/blob/main/src/registrar/templates/includes/banner-info.html)
  * 🟨 **Warning (yellow w/exclamation)**: [src/registrar/templates/includes/banner-warning.html](https://github.com/cisagov/manage.get.gov/blob/main/src/registrar/templates/includes/banner-warning.html)
  * 🔴 **Error (red)**: [src/registrar/templates/includes/banner-error.html](https://github.com/cisagov/manage.get.gov/blob/main/src/registrar/templates/includes/banner-error.html)
  * 🟥 **System outage (maroon w/exclamation)**: [src/registrar/templates/includes/system-outage.html](https://github.com/cisagov/manage.get.gov/blob/main/src/registrar/templates/includes/banner-system-outage.html)
  * 🟥 **Service disruption (maroon w/exclamation)**: [src/registrar/templates/includes/banner-service-disruption.html](https://github.com/cisagov/manage.get.gov/blob/main/src/registrar/templates/includes/banner-service-disruption.html)
  * 🟥 **Site alert (maroon w/exclamation)**: [src/registrar/templates/includes/banner-site-alert.html](https://github.com/cisagov/manage.get.gov/blob/main/src/registrar/templates/includes/banner-site-alert.html)

### 2. After drafting banner text with the team, modify the appropriate file in a branch.

### 3. Call the right banner in [src/registrar/templates/base.html](https://github.com/cisagov/manage.get.gov/blob/main/src/registrar/templates/base.html)
  * See the comment at https://github.com/cisagov/manage.get.gov/blob/main/src/registrar/templates/base.html#L77-L94 for name and placement.

### 4. Make a PR
  * A PR where we've added a banner can be seen at https://github.com/cisagov/manage.get.gov/pull/4248/files. 

Post-script: If this is a ~shutdown~ lapse of appropriations situation, you probably want to stop requests from the general request form. See https://github.com/cisagov/manage.get.gov/pull/4979 as an example. 