# From Symptom to Cause: Evidence-Led Bug Diagnosis

Turn a confusing failure report into a proven cause before anyone
writes a patch. Preserve the scene, line up rival explanations,
and let the cheapest splitting test eliminate suspects.

## Failure reports that need this treatment

- A screenshot or video whose cause is not obvious
- A fix that passed testing while the user still sees the fault
- Long logs with the decisive line buried or missing
- Version confusion between what was built and what is installed

## Running a diagnosis session with it

Copy `SKILL.md` into a Muse chat, or install this folder as a skill
in Muse, Claude, ChatGPT, Gemini, or Cursor. Bring the version,
platform, exact steps, and the user's own screenshot or video.

Expect a dated evidence bundle, two or three rival causes, the test
that splits them, and a root cause stated in plain language with
its proof attached. Verification is defined on the user's real
setup, not only in a test environment.

## The update-button case used as its example

AkunHub's Cek Pembaruan insists the app is current while a newer
release exists. The skill freezes the scene, compares the packaged
configuration with the published release file field by field, and
proves the reader is looking for a field that is not there.

## Fresh diagnosis wording, original source credited

This is an original rewrite developed for Muse work. It does not
reproduce the original skill text. See `CREDITS.md` for the source
that inspired it and the credit that belongs there.

## Terms for reusing this diagnosis companion

MIT — see `LICENSE`.
