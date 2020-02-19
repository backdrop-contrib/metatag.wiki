Some modules are available that extend Metatag with additional or complimentary
functionality:

* Transliteration
  https://drupal.org/project/transliteration
  Tidies up filenames for uploaded files, e.g. it can remove commas from
  filenames that could otherwise break certain meta tags.

* Imagecache Token
  https://www.drupal.org/project/imagecache_token
  Use tokens to load images via image styles, rather than forcing meta tags to
  use the original image.

* Alternative hreflang
  https://www.drupal.org/project/hreflang
  An alternative to the Metatag:hreflang module. Automatically outputs
  <link rel="alternate" hreflang="x" href="http://" /> meta tags on every page
  for each language/locale available on the site. Also does not provide any way
  of overriding the values or setting the x-default value.

* Domain Meta Tags
  https://drupal.org/project/domain_meta
  Integrates with the Domain Access module, so each site of a multi-domain
  install can separately control their meta tags.

* Select or Other
  https://drupal.org/project/select_or_other
  Enhances the user experience of the metatag_google_plus and metatag_opengraph
  submodules by allowing the creation of custom itemtype and og:types values.

* Node Form Panes
  https://drupal.org/project/node_form_panes
  Create custom node-edit forms and control the location of the Metatag fields.

* Textimage
  https://drupal.org/project/textimage
  Supports using Textimage's custom tokens in meta tag fields.

* Field Multiple Limit
  https://drupal.org/project/field_multiple_limit
  Allows control over how many items are output in a multi-item field, useful
  with meta tags that only allow for one item but which are assigned from fields
  which accept multiple items, e.g. og:audio and og:video.

* Real-time SEO for Drupal
  https://www.drupal.org/project/yoast_seo
  Uses the YoastSEO.js library and service (https://yoast.com/) to provide
  realtime feedback on the meta tags.

* Parse.ly Publishing Analytics
  https://www.drupal.org/project/parsely
  Automatically generates meta tags for the Parse.ly service.

* Metatag Cxense
  https://www.drupal.org/project/metatag_cxense
  Adds support for the Cxense meta tags used by their DMP and Insight services.
