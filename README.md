**TL;DR:** [1936 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal Canvas

_395 summaries · 8 new this week_

- [#3592264: Canvas errors out if there's no media types on a site](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592264.md)
- [#3592400: Support the login command in the Canvas CLI OAuth Setup recipe](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592400.md)
- [#3592520: The page data form requests the default page variant for users without...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592520.md)

### Drupal AI

_688 summaries · 45 new this week_

- [#3583120: Handle schemas drop the nullable flag, so a nullable entity output sends null...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/tool-api/3583120.md)
- [#3583124: A failure value its output cannot store still reaches the formatted result](https://github.com/dbuytaert/drupal-digests/blob/main/issues/tool-api/3583124.md)
- [#3583149: Add an external property to the Tool attribute](https://github.com/dbuytaert/drupal-digests/blob/main/issues/tool-api/3583149.md)

### Drupal Core

_706 summaries · 5 new this week_

- [#3646901: Update PHP packages with security releases](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3646901.md)
- [#3607162: The recipe unpacker should store the unpacked version of the recipe](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3607162.md)
- [#3645687: Warn users starting from 11.4 or lower that they should upgrade to 11.5 before...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3645687.md)

### Drupal CMS

_147 summaries · 3 new this week_

- [#3591550: Use the standalone AI DeepChat module instead of the deprecated ai_chatbot...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591550.md)
- [#3591551: Contrib "Drupal CMS" job always runs with latest drupal/recommended-project](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591551.md)
- [#3591547: 🤖 Make Drupal CMS Helper compatible with Drupal 12](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591547.md)


## Rector rules

[Rector](https://getrector.com) can rewrite PHP code automatically, so you don't have to update deprecated API calls by hand. These [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules), extracted from Drupal core issues using AI, handle recent deprecations and new coding patterns.

```bash
git clone --depth 1 https://github.com/dbuytaert/drupal-digests.git
composer require --dev rector/rector

# Rewrite deprecated code (dry run first)
vendor/bin/rector process web/modules/custom \
  --config drupal-digests/rector/all.php --dry-run
```

### Latest rules
_213 rules · 0 new this week_

- [Reset TypedDataManager::$prototypes with a WeakMap instead of an array](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules/reset-typeddatamanager-prototypes-with-a-weakmap-instead-of-3616328.php)
- [Replace form_select_options() with FormSelectOptions::process()](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules/replace-form-select-options-with-formselectoptions-process-2448545.php)
- [Replace Schema::ensureNotNullPrimaryKey() with validatePrimaryKeySchema()](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules/replace-schema-ensurenotnullprimarykey-with-3082239.php)


## RSS feeds

- [Drupal Core](https://dbuytaert.github.io/drupal-digests/feeds/drupal-core.xml)
- [Drupal CMS](https://dbuytaert.github.io/drupal-digests/feeds/drupal-cms.xml)
- [Drupal Canvas](https://dbuytaert.github.io/drupal-digests/feeds/drupal-canvas.xml)
- [Drupal AI](https://dbuytaert.github.io/drupal-digests/feeds/drupal-ai.xml)
- [Rector rules](https://dbuytaert.github.io/drupal-digests/feeds/rector.xml)

---

*AI generated and may contain errors. Created by [Dries Buytaert](https://dri.es/).*
