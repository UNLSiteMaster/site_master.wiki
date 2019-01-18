# Overview
SiteMaster uses references to [Digital Campus Framework (DCF)](https://github.com/d-c-n/dcf). [Tagged releases](https://github.com/UNLSiteMaster/site_master/releases) have been added due to recent changes in the framework, which resulted in breaking changes. This page details breaking changes of each release version. 

# [v0.1.0](https://github.com/UNLSiteMaster/site_master/releases/tag/v0.1.0)
This is the base version just prior to the first breaking changes.

# [v0.1.1](https://github.com/UNLSiteMaster/site_master/releases/tag/v0.1.0)
This release contains breaking changes to themes, if you've created a custom theme.  The theme fixes required changes be reflected in the foundation theme.  This theme is a good reference since it will be updated in each version.

## Footer Div ID Renamed
The footer div id was renamed from `footer` to `dcf-footer`.  This change requires renaming the reference in `www/js/core.js`.

## Class Renaming
The following classes where renamed:
* `wdn-pull-right` to `dcf-float-right`
* `wdn-button` to `dcf-btn`

## JavaScript Tag Placement
Ino

