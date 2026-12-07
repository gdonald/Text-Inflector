# Changelog

All notable changes to Text::Inflector are recorded here.

## 0.9.0 - 2026-12-06

### Added

- `pluralize`, `singularize`, `camelize`, `classify`, `underscore`,
  `tableize`, and `foreign-key`, with English plural, singular, irregular, and
  uncountable rules.
- `inflections`, `irregular`, `uncountable`, `plural`, `singular`, and
  `acronym` add an app's own rules, checked before the built-in rules.
- The first lookup or `freeze` freezes the rules, and `is-frozen` reports it.
  Adding a rule after that dies.
- Calls on the class use process-wide rules. `Text::Inflector.new` builds an
  inflector with its own copy.
