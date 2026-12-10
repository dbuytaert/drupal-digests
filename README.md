**TL;DR:** [1895 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal AI

_661 summaries · 46 new this week_

- [#3586894: Deprecate the AI Chatbot module for the 1.6.0 release](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3586894.md)
- [#3586912: Embeddings cache returns wrong vectors for different configuration and never...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3586912.md)
- [#3573100: Faulty logic in the deprecation of system prompts](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3573100.md)

### Drupal Core

_702 summaries · 7 new this week_

- [#3629287: Deprecate KernelTestBase::keyValue](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3629287.md)
- [#3615423: Avoid rebuilding the container in tests just to create a directory](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3615423.md)
- [#2818877: field's FieldConfigInterface should extends Core's FieldConfigInterface](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/2818877.md)

### Drupal Canvas

_388 summaries · 19 new this week_

- [#3592505: `DefaultConfigTest` is skipped on every supported Drupal version; versioned...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592505.md)
- [#3592438: [week of Dec 7, 2026] Drop 11.3 support, remove the Drupal 11.3 CI jobs when...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592438.md)
- [#3592502: Name the Layers root and preview tag after the edited item](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592502.md)

### Drupal CMS

_144 summaries · 1 new this week_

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
