**TL;DR:** [1901 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal Canvas

_390 summaries · 18 new this week_

- [#3592423: Canvas AI: Update the code component agent's JSON:API examples to use...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592423.md)
- [#3592425: Canvas AI: Boolean props with a `false` example are dropped by the code...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592425.md)
- [#3592505: `DefaultConfigTest` is skipped on every supported Drupal version; versioned...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592505.md)

### Drupal Core

_703 summaries · 7 new this week_

- [#3645687: Warn users starting from 11.4 or lower that they should upgrade to 11.5 before...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3645687.md)
- [#3629287: Deprecate KernelTestBase::keyValue](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3629287.md)
- [#3615423: Avoid rebuilding the container in tests just to create a directory](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3615423.md)

### Drupal AI

_664 summaries · 48 new this week_

- [#3585971: Dispatch an event to change the name a tool is published under](https://github.com/dbuytaert/drupal-digests/blob/main/issues/mcp-server/3585971.md)
- [#3583092: Add ToolCallInterface and run only tools that extend ToolBase (phase 3 of...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/tool-api/3583092.md)
- [#3586959: Fatal error with ai_search 1.3: AiApiExplorerPluginBase declares a nullable...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3586959.md)

### Drupal CMS

_144 summaries · 0 new this week_

- [#3591542: Update the Facebook and X image styles to use WebP instead of AVIF](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591542.md)
- [#3591538: Add the GovStarter site template to the installer](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591538.md)
- [#3591537: Add the Cafe site template to the installer](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591537.md)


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
