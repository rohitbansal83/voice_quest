# Vocab Quest + Conjunction Quest (backup copy)

Standalone backup of Sankalp's vocabulary game, kept alongside
`active_passive.html` (active vs passive voice game) in this repo.

## Files
- `vocab_quest.html` — the whole game in one self-contained HTML file
  (no external requests). Open it in any browser to play.
- `vocab_words.json` — the 211-word list (serial, word, definition,
  example, status) exported from the Notion page "Vocab for Sankalp".

## What's in the game
- **Word Quest**: 211 words in 8-word sets (Starter 1–3, Set 1 = 4–11, …).
  Read & Practice flashcards + search; multiple choice (word→meaning and
  meaning→word) and fill-in-the-blank; points, streaks, sound, confetti;
  tricky words; mastered after correct in 2 rounds.
- **Conjunction Quest**: 900 fill-in-the-blank sentences, 50 per category
  across 18 purpose categories (Addition, Contrast, Reason/Cause,
  Result/Consequence, Choice/Alternative, Condition, Time, Place,
  Concession, Purpose, Comparison/Similarity, Examples,
  Explanation/Clarification, Sequence/Order, Emphasis,
  Conclusion/Summary, Relative words, Paired conjunctions).
  Paired conjunctions blank both parts; purpose label and a one-line
  explanation on every question.

## Notes
- This is a **code backup**. The live version Sankalp plays is hosted on
  Muse, where progress is saved server-side and the word list syncs from
  Notion automatically.
- In this backup copy, progress saves in the browser's localStorage only,
  and the word list is frozen as of the export date (Dec 24, 2026).
- To update: add words in Notion, ask Muse to regenerate this file,
  and push the new `vocab_quest.html` + `vocab_words.json`.
