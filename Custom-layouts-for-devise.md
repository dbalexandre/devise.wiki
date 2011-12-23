```haml
!!!
%html
  %head
    %title= t('g.app_title')
    = stylesheet_link_tag "application.css"
    = stylesheet_link_tag "jquery-ui-1.8.16.custom-DARKNESS.css"

    -##---
    -# Le HTML5 shim, for IE6-8 support of HTML elements
    -#
    /[if lt IE ${9:version}]
      = javascript_include_tag "http://html5shim.googlecode.com/svn/trunk/html5.js"

    = csrf_meta_tags
    = favicon_link_tag '/images/favicon.png'
    -##---
    -# Javascript are moved to the end of the document before the closure of the BODY
    -# They come AFTER all the external CSS files to ensure that they can be
    -# served in parallel, hence more quickly
    -#
    = javascript_include_tag "jquery-1.7.1.min.js"
    = javascript_include_tag "rails.js"

  %body

    .container
      .main
        %p= display_alert_message
        = yield


    = javascript_include_tag "jquery-ui-1.8.16.custom.min-DARKNESS.js"
```