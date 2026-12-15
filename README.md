**TL;DR:** [1920 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal AI

_678 summaries · 45 new this week_

- [#3586923: Map Symfony model capabilities to operation types in one place, and let...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3586923.md)
- [#3586963: AiAssistantApiProcessor::execute() discards the original exception, so chatbot...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3586963.md)
- [#3586838: HostnameFilter class is not in 2.x branch but still registered as service](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3586838.md)

### Drupal CMS

_145 summaries · 1 new this week_

- [#3591547: 🤖 Make Drupal CMS Helper compatible with Drupal 12](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591547.md)
- [#3591542: Update the Facebook and X image styles to use WebP instead of AVIF](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591542.md)
- [#3591538: Add the GovStarter site template to the installer](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-cms/3591538.md)

### Drupal Canvas

_394 summaries · 11 new this week_

- [#3592400: Support the login command in the Canvas CLI OAuth Setup recipe](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592400.md)
- [#3592520: The page data form requests the default page variant for users without...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592520.md)
- [#3592149: Remove legacy theme settings control after the page variant transition](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592149.md)

### Drupal Core

_703 summaries · 3 new this week_

- [#3645687: Warn users starting from 11.4 or lower that they should upgrade to 11.5 before...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3645687.md)
- [#3629287: Deprecate KernelTestBase::keyValue](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3629287.md)
- [#3615423: Avoid rebuilding the container in tests just to create a directory](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3615423.md)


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
