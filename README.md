**TL;DR:** [1964 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal Canvas

_397 summaries · 9 new this week_

- [#3592571: Remove the legacy CLI build pipeline and unnecessary runtime dependencies](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592571.md)
- [#3592424: Canvas AI: Let the code component agent create date and date-time props](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592424.md)
- [#3592264: Canvas errors out if there's no media types on a site](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592264.md)

### Drupal AI

_711 summaries · 50 new this week_

- [#3585974: Generated MCP endpoint URLs carry the language prefix](https://github.com/dbuytaert/drupal-digests/blob/main/issues/mcp-server/3585974.md)
- [#3586955: setupAiProvider reads the provider's setup data before saving its API key](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3586955.md)
- [#3567599: Add support for VoyageAI embedding types](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3567599.md)

### Drupal Core

_709 summaries · 7 new this week_

- [#3644372: Return types for test CreationTraits](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3644372.md)
- [#3216687: Deprecate 'fast_404.excluded_paths' from system.performance.yml](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3216687.md)
- [#3647302: Update Symfony](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3647302.md)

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
