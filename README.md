# Etendo Modern Skin Shell - Español (España)

Translation module (`es_ES`) for [`com.etendo.modern.skin`](https://github.com/etendosoftware/com.etendo.modern.skin).

The skin shows its own words through AD messages (`ETMSK_L_*`): the toolbar's Actions menu, the form's
Fields and Columns menus, the grid record count and the notices about hidden fields. It also defines
three preferences (`ETMSK_Enabled`, `ETMSK_Theme`, `ETMSK_Navigation`). Etendo only imports translations
from translation modules, so the Spanish for all of them lives here, in
`referencedata/translation/es_ES/`:

| File | Rows |
| --- | --- |
| `AD_MESSAGE_TRL_es_ES.xml` | The 22 `ETMSK_L_*` messages |
| `AD_REF_LIST_TRL_es_ES.xml` | The names of the three preferences |

Without this module nothing breaks: the skin's own words read in English, and Core's labels (Save, New,
Columns...) stay translated by Core's translation modules.

## Install

Install it next to `com.etendo.modern.skin` (1.1.0 or later), then `./gradlew update.database`. The
translations are imported for every translation module in the installation, for its language.

## Update a translation

1. Mark the module *In Development* (Module Management).
2. Change the translation in *General Setup > Application > Translation* or directly in the `_TRL` table,
   or edit the XML here and run `./gradlew install.translation -Dmodule=com.etendo.modern.skin.es_es`
   followed by `./gradlew update.database` to import it.
3. A new `ETMSK_L_*` message in the skin needs its row here too.

The module follows the conventions of Etendo's translation modules ("Publishing a Translation Module and
its Bundle"): no DB prefix, no `etendo-core` dependency in `build.gradle`, and a dependency on the module
it translates in `AD_MODULE_DEPENDENCY`.
