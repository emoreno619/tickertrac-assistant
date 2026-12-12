# Catch-up report shape

One section per thesis, most material first. Keep the saved words; keep your reading apart.

### Acme Robotics · Company thesis · Version 3

This illustrative outline shows what belongs in each section. Fill it from the returned records.

**Review window.** Give the subject identifier, the detection window and the time the records were read.

**Coverage.** Quote the returned coverage note. Include the latest check and monitoring status.

**Saved signals.** For example, one support signal (material), one contradict signal (uncertain) and one neutral signal (immaterial). Report actual counts for the selected window. For each relationship, give the individual items in descending materiality.

- **Support.** Give the title, source, detection date, saved summary and workspace link. Quote any inspected passage verbatim with its locator, event date and publication date.
- **Contradict.** Give the same fields. If the quote is unavailable, give the returned reason.
- **Neutral.** Identify any items left uninspected.

**Saved thesis components touched.** Quote the saved expectation or assumption and identify the relevant signal.

**My reading (not saved).** Give one or two sentences of interpretation, or write “none.”

**Not covered.** List any omitted theses, pages or windows. Write “nothing” when coverage is complete for the stated review.

Rules the shape enforces:

- The header names the exact subject, version, window and `as_of`.
- Coverage comes before the signals, in the words the result returned.
- Counts use the saved `relationship` and `materiality` values only.
- Each item has its `app_url`; each quote has its locator and its own dates.
- Cite a returned `source_url` only when `source_link_state` is `available`.
  Otherwise say “Source link unavailable.” Keep the saved judgment and any
  permitted quote. Label `app_url` as the TickerTrac workspace, and never invent a
  publisher/issuer destination or use a homepage in place of the exact source.
- A section with zero items reads "No retained signals in this window" plus the coverage
  note. It never reads "no news" or "nothing changed".
- "My reading" is the only place for interpretation and is always marked not saved.
- "Not covered" is never omitted; write "nothing" when the review was complete at its
  stated coverage.

For a theme, add a line listing the explicitly linked companies from `get_thesis` and keep
theme-wide findings (`theme_finding:` ids) distinct from company signals.
