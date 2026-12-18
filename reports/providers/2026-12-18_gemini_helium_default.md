# Gemini Helium becomes the default

Evidence, 2026-12-18. Never edited after landing; a correction is a new dated
report that links this one. Supersedes the model choice in
`reports/providers/2026-11-18_gemini_4_hydrogen_default.md`.

## Choice

The default Gemini model moved from `gemini-4-hydrogen` to `gemini-helium` on
2026-12-18, the day of its release, at the user's request. Google's docs
(https://aistudio.google.com/docs/models/gemini-helium and
https://aistudio.google.com/docs/whats-new-gemini-helium, read 2026-12-18) give
the model code as `gemini-helium`, not `gemini-4-helium`, and mark it stable.
Standard pricing is the same as Hydrogen: $1.50 input and $7.50 output per
million tokens. Hydrogen has no announced shutdown date.

Helium supports `minimal`, `low`, `medium`, `high` and `xhigh` thinking and
defaults to `high`. The application always sends `low`, so that default does
not apply. Sampling parameters and explicit caching are unsupported; the
application uses neither. The docs advise removing low `max_output_tokens`
caps; the application keeps its 8192 cap. The request config did not change.

## Verification

With google-genai 2.25, the application's own client passed its `count_tokens`
credential check and one short generation at `low` against `gemini-helium`.

The prompt panel was not run, at the user's request. Entry quality and latency
on Helium are unmeasured, for Polish as well as French and German.
