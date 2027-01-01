**TL;DR:** [2083 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal Core

_720 summaries · 9 new this week_

- [#3388415: JSON:API fails to create a resource on a POST request when the entity has a...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3388415.md)
- [#3645859: Add equivalent updates hook to prevent downgrades from 11.6 to 12.0](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3645859.md)
- [#3605583: MenuTreeStorage::rebuild() invalidates a cache tag for every menu on the site,...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3605583.md)

### Drupal AI

_812 summaries · 68 new this week_

- [#3589074: The skill validator job downloads 76 packages and keeps failing, and...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-best-practices/3589074.md)
- [#3588969: drupal-expert-corrections: rubrics cannot fail, real logs drifted from the...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-best-practices/3588969.md)
- [#3589028: Add rules for test doubles, deprecations, register() and log assertions to...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-best-practices/3589028.md)

### Drupal Canvas

_403 summaries · 3 new this week_

- [#3592355: Canvas AI: Reply without calling the agent when the page agent Tool is used...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592355.md)
- [#3551615: AI should be able to create slots for components](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3551615.md)
- [#3592503: Harden Canvas: Symmetric translation of a Canvas component tree field only...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592503.md)

### Drupal CMS

_148 summaries · 0 new this week_

- [#3591556: Starter's Utility page template stores the heading's link as an empty string,...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591556.md)
- [#3591550: Use the standalone AI DeepChat module instead of the deprecated ai_chatbot...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591550.md)
- [#3591551: Contrib "Drupal CMS" job always runs with latest drupal/recommended-project](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591551.md)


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
