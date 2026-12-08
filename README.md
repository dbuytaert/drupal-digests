**TL;DR:** [1865 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal Canvas

_386 summaries · 25 new this week_

- [#3592502: Name the Layers root and preview tag after the edited item](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592502.md)
- [#3592410: Drupal 12 front end: Fix core library dependencies, dialogClass, CKEditor 5 and...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592410.md)
- [#3592308: Workspaces MR 21: use one publish access rule in Canvas and core, and remove...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592308.md)

### Drupal Core

_701 summaries · 19 new this week_

- [#3615423: Avoid rebuilding the container in tests just to create a directory](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3615423.md)
- [#2818877: field's FieldConfigInterface should extends Core's FieldConfigInterface](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/2818877.md)
- [#3644382: Remove the alpha Mailer module from 11.5.x and 12.0.x, it remains on the main...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3644382.md)

### Drupal AI

_634 summaries · 21 new this week_

- [#3588947: Split contribution guidance into platform-agnostic norms + per-platform...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-best-practices/3588947.md)
- [#3585957: Call getResources() of resource providers only when a list request needs it](https://github.com/dbuytaert/drupal-digests/blob/main/issues/mcp-server/3585957.md)
- [#3594948: The Labeled page sets tab never shows, so the page sets page has no menu path](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-eval/3594948.md)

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
