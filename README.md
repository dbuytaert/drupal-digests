**TL;DR:** [1828 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal Core

_696 summaries · 25 new this week_

- [#3544261: Schema core.entity.schema.yml should use StringEqualsConcatenatedValues to...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3544261.md)
- [#3623409: Add the "ShareEnvironment" attribute to all Kernel tests](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3623409.md)
- [#3615878: Don't bother rebuilding the container after installing themes in the installer](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3615878.md)

### Drupal Canvas

_372 summaries · 15 new this week_

- [#3592475: Add `sync.brandKit` configuration to Canvas CLI](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592475.md)
- [#3592411: Drupal 12 runtime incompatibilities: hooks in canvas.install, PDO fetch modes,...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592411.md)
- [#3592426: Canvas AI: Add color picker support for color props in the code component agent](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-canvas/3592426.md)

### Drupal AI

_616 summaries · 11 new this week_

- [#3586090: Uninstalling a module that provides a tool deletes every agent that uses the...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-agents/3586090.md)
- [#3586946: Use the core Icon API for the AI API Explorer icons](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai/3586946.md)
- [#3586795: Uninstalling CCC deletes AI agents that use CCC tools](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-context/3586795.md)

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
