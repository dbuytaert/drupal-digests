**TL;DR:** [2072 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal AI

_804 summaries · 60 new this week_

- [#3586572: Add search filter on consumer config page and don't show archived context items](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-context/3586572.md)
- [#3586860: CCC still handles AI requests that a guardrail stops, and can send their text...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-context/3586860.md)
- [#3589025: Skills get the missing-fork error wrong, don't name the fork's branch, and only...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-best-practices/3589025.md)

### Drupal Core

_717 summaries · 6 new this week_

- [#3640257: Modernize Schema queries and remove PlaceholderInterface dependency](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3640257.md)
- [#3650007: Update masterminds/html5 to 2.14.0](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3650007.md)
- [#3348020: Add logging to LinkFormatter and LinkWidget when the URL is invalid](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3348020.md)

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
