# Changelog

## Unreleased

- A check (`urn:nl:sparql:check`, and every drafting's check) may now give a different
  answer for the same draft: a draft with a `{ }` group on the left of a join, such as
  `{ { ... FILTER(...) } VALUES ... }`, is now invalid, with the error in
  `ikigai_nl::MISPRINTED` and no preview. spargebra 0.4.9, which prints the query that both
  the dry run and ikigai-script 0.7.0 run, drops that group's braces, so its FILTER filtered
  the whole pattern. The check showed that different query's answer as the draft's, and a
  saved draft would have run it too. Write such a group another way. Nothing stored changes
  (ledger #5238).
- ikigai-nl builds for wasm32 again on a fresh dependency resolve.

## 0.8.0

- ikigai-nl moved to ikigai-core 0.5.7, which enables clean reuse by default.
