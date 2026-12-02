**TL;DR:** [1808 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal AI

_614 summaries · 18 new this week_

- [#3586795: Uninstalling CCC deletes AI agents that use CCC tools](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-context/3586795.md)
- [#3583132: An absent required map property has no constraint on its violation](https://github.com/dbuytaert/drupal-digests/blob/main/issues/tool-api/3583132.md)
- [#3585965: Remove McpAuthorizationDeniedException before 2.0.0](https://github.com/dbuytaert/drupal-digests/blob/main/issues/mcp-server/3585965.md)

### Drupal Core

_688 summaries · 21 new this week_

- [#3624074: Add workspace "merge content" & "publish" link access check ](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3624074.md)
- [#3413665: Enable modules through Nightwatch API when not testing module enabling](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3413665.md)
- [#3642228: Update to Symfony 8.2.0 and remove unhelpful minimum stability test coverage](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3642228.md)

### Drupal Canvas

_363 summaries · 10 new this week_

- [#3592431: Enable patterns in Canvas Headless](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592431.md)
- [#3592455: Workspaces PR 30: suggest only published entities for the content template...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592455.md)
- [#3592434: Workspaces PR 29: Publishing a Canvas page from a workspace returns 422 when...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592434.md)

### Drupal CMS

_143 summaries · 1 new this week_

- [#3591538: Add the GovStarter site template to the installer](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591538.md)
- [#3591537: Add the Cafe site template to the installer](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591537.md)
- [#3586147: Accessibility tools -- switch to Editoria11y 3.x](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3586147.md)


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
_213 rules · 1 new this week_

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
