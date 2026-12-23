# Changelog

## Unreleased

## 0.8.1

- A check (`urn:nl:sparql:check`, and every drafting's check) may now show a different
  answer for the same draft. The dry run used to print the draft back to text with
  spargebra 0.4.9, which drops the braces of a `{ }` group on the left of a join (so
  `{ { ... FILTER(...) } VALUES ... }` filtered the whole pattern) and the parentheses of
  some arithmetic (`10 - (?v - 1)` ran as `10 - ?v - 1`, `(?v + ?w) / 2` as
  `?v + ?w / 2`). The preview showed that other query's answer as the draft's. The dry run
  and its probes now print through ikigai-script 0.7.2's `sparql::print_query`, which keeps
  the draft's meaning or refuses; a refusal is reported as the check's error and nothing is
  run. ikigai-script moves to 0.7.2. Nothing stored changes (ledger #5238).
- ikigai-nl builds for wasm32 again on a fresh dependency resolve.

## 0.8.0

- ikigai-nl moved to ikigai-core 0.5.7, which enables clean reuse by default.
