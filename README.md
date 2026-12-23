**TL;DR:** [1978 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal Canvas

_399 summaries · 5 new this week_

- [#3592309: Workspaces MR 22: list pending changes whose only changed translation is not...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592309.md)
- [#3592534: Canvas AI: Keep the current layout in memory instead of the private tempstore](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592534.md)
- [#3592571: Remove the legacy CLI build pipeline and unnecessary runtime dependencies](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592571.md)

### Drupal Core

_710 summaries · 7 new this week_

- [#3119290: Views string filtering is capped to 128 characters limit](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3119290.md)
- [#3644372: Return types for test CreationTraits](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3644372.md)
- [#3216687: Deprecate 'fast_404.excluded_paths' from system.performance.yml](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3216687.md)

### Drupal CMS

_148 summaries · 3 new this week_

- [#3591556: Starter's Utility page template stores the heading's link as an empty string,...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591556.md)
- [#3591550: Use the standalone AI DeepChat module instead of the deprecated ai_chatbot...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591550.md)
- [#3591551: Contrib "Drupal CMS" job always runs with latest drupal/recommended-project](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591551.md)

### Drupal AI

_721 summaries · 43 new this week_

- [#3589031: Search for an existing issue before reproducing or filing a bug](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-best-practices/3589031.md)
- [#3589038: Teach agents Drupal's special issue title prefixes ([meta], [PP-n], [Plan] etc.)](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-best-practices/3589038.md)
- [#3589026: Add a drupal-drupalorg-issues skill for projects on the Drupal.org issue queue,...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-best-practices/3589026.md)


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
