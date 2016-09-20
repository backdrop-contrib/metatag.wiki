Internationalization with the Translation (core) and Entity Translation modules
--------------------------------------------------------------------------------
The module works with the core Translation module, allowing the meta tags for a
specific entity (node, term, etc) to be tied to a specific language. It also
supports the Entity Translation module, which may work better thank the basic
Translation module depending upon the site's desired functionality. This
integration means that content creators can customize an entity's meta tags for
each language supported on the site, and that the correct meta tags should
always be displayed for each locale.


Internationalization with the i18n modules
--------------------------------------------------------------------------------
Using the String Translation (i18n_string) submodule of the Internationalization
(i18n) module package it is possible to translate meta tags:

* All default configurations (admin/config/search/metatag) are translatable.
  When a configuration is created or updated it will pass the values to the
  i18n_string system. Additionally it is possible to bulk update them via the
  string translation page (admin/config/regional/translate/i18n_string).

* Meta tags for all submodules (Metatag:Context, Metatag:Panels, Metatag:Views)
  are translatable. Similar to the default configurations, these meta tags are
  made available when they are created and/or update, and may also be bulk
  updated.

* Meta tags from entities (nodes, terms, etc) are not directly translatable.

* The final output meta tags are passed through the translation system when the
  page is being loaded. It is not possible to use the strings bulk updater to
  spool all pages on the site, to do so it would be necessary to spool the page
  using a separate script or tool.

Additionally, certain variables are available for translation using the Variable
Translation submodule of the i18n package:

* metatag_pager_string - The custom pager string.


Internationalization with the Smartling module
--------------------------------------------------------------------------------
The Smartling translation service may be used with the Metatag module provide an
improved UX around the meta tag translation process. In order to do this, the
Smartling Interface Translation (smartling_interface_translation) module must
be enabled.

For further details see the module's project page:
  https://www.drupal.org/project/smartling


Developers
--------------------------------------------------------------------------------
Full API documentation is available in metatag.api.php.

It is not necessary to control Metatag via the entity API, any entity that has
view modes defined and is not a configuration entity is automatically suitable
for use.

The meta tags for a given entity object (node, etc) can be obtained as follows:
  $metatags = metatags_get_entity_metatags($entity_id, $entity_type, $langcode);
The result will be a nested array of meta tag structures ready for either output
via drupal_render(), or examining to identify the actual text values.



