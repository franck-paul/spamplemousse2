# Changelog

## 13.0 — 2026-11-08

- Use SpamFilters::STATUS_SPAM and SpamFilters::STATUS_HAM, DC 2.40+
- Cope with RTL
- Enforces some verification before registering module

## 12.0 — 2026-08-03

- Avoid using magic _get(), _set() methods of MetaRecord (2.39+)
- PHP core review
- Forgot these ones
- Use MetaRecord::strField(), MetaRecord::intField() and MetaRecord::boolField() whenever is possible

## 11.0.1 — 2026-05-20

- Fix uninstall (comment's fields)

## 11.0 — 2026-04-29

- Use new MetaRecord::cardinal() method

## 10.6 — 2026-03-25

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 10.5.1 — 2026-03-08

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 10.5 — 2026-03-01

- DA -&gt; DC

## 10.4.2 — 2025-12-11

- Fix #3, 1st (old dcCore) parameter is no longer needed in rest method

## 10.4.1 — 2025-11-26

- Fix return type of isSpam method

## 10.4 — 2025-11-24

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 10.3 — 2025-10-11

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 10.2 — 2025-09-22

- Use backend services rather than static calls

## 10.1 — 2025-09-12

- Use utf8mb4 encoding if present

## 10.0 — 2025-09-07

- DC 2.36 compliance

## 9.5 — 2025-08-27

- Avoid storing db handler locally (it may change in 2.36+)

## 9.4 — 2025-08-08

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 9.3 — 2025-07-14

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 9.2 — 2025-05-05

- Use Strong(…) rather than Text('strong', …)

## 9.1 — 2025-05-04

- Use Helper\Html\Form\Span rather than Text('span',…)

## 9.0 — 2025-05-03

- Uninstall table name must no include db prefix DC 2.34+

## 8.3 — 2025-04-27

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 8.2 — 2025-03-06

- Use dotclear.confirm() rather than window.confirm()

## 8.1 — 2025-02-19

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 8.0 — 2025-01-09

- 2.33 compliance

## 7.3 — 2024-08-22

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 7.2 — 2023-10-27

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 7.1 — 2023-10-25

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 7.0 — 2023-10-24

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 6.0 — 2023-10-24

- Use instanced item constants rather than interface ones
- Avoid using magic methods as far as possible
- 2.28 compliance

## 5.0 — 2023-08-26

- Dotclear 2.27 compliance, PHP 8.1+

## 4.3 — 2023-06-30

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.2.1 — 2023-06-27

- Add local static $init variable

## 4.2 — 2023-06-19

- Use admin URLs

## 4.1.4 — 2023-05-25

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.1.3 — 2023-05-25

- Cut too long tokens
- Fix type hint
- Fix progress system

## 4.1.2 — 2023-05-25

- Fix arg type

## 4.1.1 — 2023-05-22

- Minify fix

## 4.1 — 2023-05-22

- Add fields uninstaller cleaner, experimental

## 4.0 — 2023-05-17

- Prepare 2.26

## 3.2 — 2022-12-28

- Minified version
- Move js in folder

## 3.1 — 2022-12-26

- Check array of tokens before looping on it
- 2.24 compliance

## 3.0 — 2022-11-30

- Dotclear 2.24 compliance
- Usual oups
