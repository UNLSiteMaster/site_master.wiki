# Overview
SiteMaster uses references to [Digital Campus Framework (DCF)](https://github.com/d-c-n/dcf). [Tagged releases](https://github.com/UNLSiteMaster/site_master/releases) have been added due to recent changes in the framework, which resulted in breaking changes. This page details the breaking changes of each release version. 

# [v0.1.0](https://github.com/UNLSiteMaster/site_master/releases/tag/v0.1.0)
This is the base version just prior to the first breaking changes.

# [v0.1.1](https://github.com/UNLSiteMaster/site_master/releases/tag/v0.1.0)
This release contains breaking changes to themes, which will only affect custom themes.  The theme fixes required to address these changes are reflected in the foundation theme.  This theme is a good reference since it will be always updated to handle such changes.

## Footer Div ID Renamed
The footer div id was renamed from `footer` to `dcf-footer`.  This change requires renaming the reference in `www/js/core.js`.

## Class Renaming
The following classes where renamed:
* `wdn-pull-right` to `dcf-float-right`
* `wdn-button` to `dcf-btn`

## Inline JavaScript Tag Placement
In order to implement nonblocking JavaScript, new output controller methods have been added to allow inline JavaScript to be injected the bottom of the body or if necessary to the head.

### loadScript($url, $type = "text/javascript", $appendToHead = FALSE)
This method allows placement of src javascript tags. Note: Currently only supports `src` and `type` attributes.

Old inline code

    <script src="/path/to/javascript-file.js" type="text/javascript"></script>

New PHP code to inject to bottom of body

    <?php $savvy->loadScript('/path/to/javascript-file.js'); ?>

### loadScriptDeclaration($content, $type= "text/javascript", $appendToHead = FALSE)
This method allows placement of javascript code tags. Note: Currently only supports the `type` attribute.

Old inline code

    <script type="text/javascript">alert('hello');</script>

New PHP code to inject to bottom of body

    <?php $savvy->loadScriptDeclaration("alert('hello');"); ?>

In order for these script tags to render in your theme you need to add the following to your theme core controller.

In your head markup add:

    <?php
      // Render any dynamic src scripts loaded for page
      $savvy->renderScripts($savvy->getScripts($savvy::SCRIPT_LOCATION_HEAD));

      // Render any dynamic head script declarartions loaded for page
      $savvy->renderScriptDeclarations($savvy->getScriptDeclarations($savvy::SCRIPT_LOCATION_HEAD));
    ?>

At the bottom of your body:

    <?php
      // Render any dynamic body src scripts loaded for page
      $savvy->renderScripts($savvy->getScripts($savvy::SCRIPT_LOCATION_BODY));

      // Render any dynamic body script declarartions loaded for page
      $savvy->renderScriptDeclarations($savvy->getScriptDeclarations($savvy::SCRIPT_LOCATION_BODY));
    ?>


