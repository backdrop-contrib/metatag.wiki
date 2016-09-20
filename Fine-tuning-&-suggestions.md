
* There are many options available on the settings page to control how Metatag
  works:
    admin/config/search/metatags/settings

* It is possible to "disable" the meta tags provided by Drupal core, i.e.
  "generator", "canonical URL" and "shortlink", though it may not be completely
  obvious. Metatag takes over the display of these tags, thus any changes made
  to them in Metatag will supercede Drupal's normal output. To hide a tag, all
  that is necessary is to clear the default value for that tag, e.g. on the
  global settings for nodes, which will result in the tag not being output for
  those pages.

* When using Features to export Metatag configurations, it is suggested to
  override all of the default configurations and then disable the default
  configurations via the advanced settings page; doing so will avoid potential
  conflicts of the same configurations being loaded by both the Metatag module
  and the new Features-based modules.

* Using fields to automatically fill in values for image meta tags is the
  recommended way of inserting images - the module will automatically extract
  the URL from the value. However, by default this forces social networks,
  search engines and certain browsers to download the original version of the
  image, which could be multiple megabytes. The alternative is to use the
  Imagecache_Token module to instead load meta tags via a specific image style.
  As an example, in order to load an image from a node field named
  "field_meta_tag_image" using the "seo_thumbnail" style, the following token
  would be used:
    [node:field_meta_tag_image:seo_thumbnail:uri]
  or
    [node:field_meta_tag_image:seo_thumbnail]
  (They give the same results)
  Additionally, dimensions of the image may be obtained from the following:
    [node:field_meta_tag_image:seo_thumbnail:width]
    [node:field_meta_tag_image:seo_thumbnail:height]

