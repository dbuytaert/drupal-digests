**TL;DR:** [2027 summaries](https://github.com/dbuytaert/drupal-digests/blob/main/issues) of notable Drupal changes and [213 Rector rules](https://github.com/dbuytaert/drupal-digests/tree/main/rector/rules) to help you upgrade. Stay up to date about new additions using the [RSS feeds](#rss-feeds) below.

## Recent changes

AI-generated summaries of [notable Drupal commits](https://github.com/dbuytaert/drupal-digests/blob/main/issues), filtered by impact and community interest.

### Drupal AI

_762 summaries · 41 new this week_

- [#3586799: Limit the max_tokens tool input in Get Relevant and Load, and the number of IDs...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-context/3586799.md)
- [#3589051: Evals: grade scope on must_contain_any checks, and pin ai_eval 1.1.0-beta4](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-best-practices/3589051.md)
- [#3586704: Apply view access to the labels, term names and draft translations on the Diff...](https://github.com/dbuytaert/drupal-digests/blob/main/issues/ai-context/3586704.md)

### Drupal Core

_714 summaries · 4 new this week_

- [#3616265: BreakLockLink, FieldUiTable and ComponentElement should use static callbacks](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3616265.md)
- [#3621529: Convert LazyContextRepository to use a service locator](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3621529.md)
- [#3636218: Remove ping attributes in Xss::filter()](https://github.com/dbuytaert/drupal-digests/blob/main/issues/drupal-core/3636218.md)

### Drupal Canvas

_403 summaries · 5 new this week_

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
