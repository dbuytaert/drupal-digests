**TL;DR:** [1952 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal AI

_702 summaries · 59 new this week_

- [#3586795: ModerationResponse::isFlagged() declares a string return type instead of bool](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3586795.md)
- [#3586956: AiVdbProviderClientBase::indexItems() should skip an item that fails to embed...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3586956.md)
- [#3586768: Tool-only turns store an empty assistant message and drops the user's question](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3586768.md)

### Drupal Core

_707 summaries · 6 new this week_

- [#3647302: Update Symfony](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3647302.md)
- [#3646901: Update PHP packages with security releases](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3646901.md)
- [#3607162: The recipe unpacker should store the unpacked version of the recipe](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3607162.md)

### Drupal Canvas

_396 summaries · 9 new this week_

- [#3592424: Canvas AI: Let the code component agent create date and date-time props](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592424.md)
- [#3592264: Canvas errors out if there's no media types on a site](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592264.md)
- [#3592400: Support the login command in the Canvas CLI OAuth Setup recipe](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592400.md)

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
