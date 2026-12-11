---
name: 'bug-diagnosis-skill'
description: 'Evidence-led bug diagnosis: freeze the scene, test competing causes, prove the root, then plan the smallest fix'
---

# From Symptom to Cause: Evidence-Led Bug Diagnosis

A bug report is a scene to preserve, not a verdict to announce. Keep
what the user actually saw intact, line up the explanations that could
produce it, and let cheap tests eliminate suspects before any patch.

This text is an original rewrite shaped around Muse work. The source
that inspired it is credited in `CREDITS.md`.

## Signals that diagnosis must precede patching

- The user sends a screenshot or video and the cause is not obvious.
- The same symptom could come from data, timing, version, or network.
- A previous fix passed testing yet the user still sees the fault.
- Logs are long, noisy, and missing the one line that matters.
- Several people describe the failure differently and all sound certain.
- The next release would be guesswork until the mechanism is known.

## Ground rules when a screenshot is shouting

- Believe the user's screen over memory of how the app should look.
- Never fill a gap in the evidence with a confident guess.
- Date every observation; "latest version" is not a version number.
- Keep the user's words intact when quoting the symptom back.
- Explain findings in plain language first, jargon second, if at all.
- Ask before deleting data, reinstalling, or changing account settings.
- Separate what was observed from what was inferred, every time.

## Building a case that can survive disagreement

### Freeze the scene before touching anything

- Record app version, platform, account, and the exact steps taken.
- Save screenshot, video timestamp, and relevant log lines together.
- Note recent changes: update, new account, new network, new file.
- Write down what is unknown instead of quietly assuming it away.

### Line up rival explanations

- Draft two or three causes that each explain every symptom.
- Include timing: a fault after restart points elsewhere than one
  that appears on first click.
- Rank suspects by fit, then by how cheaply each can be tested.
- Keep one boring suspect listed — stale cache, old installer, wrong
  folder — because boring causes win embarrassingly often.

### Run the cheapest test that splits the suspects

- Change one variable at a time and record the result immediately.
- Prefer reading the packaged artifact over trusting the source tree.
- Shrink the reproduction until removing one step makes it vanish.
- If a test cannot distinguish two causes, it is theatre; pick another.
- Stop testing when the remaining cause explains all the evidence.

### Name the root cause and its proof

- State the mechanism in one sentence a non-programmer could repeat.
- Attach the evidence that proves it and say what would overturn it.
- Check the cause explains timing, scope, and the exceptions.

### Plan the smallest fix plus its real-world proof

- Describe the change, its blast radius, and what it must not disturb.
- Define verification on the user's actual setup, not only in a lab.
- Decide in advance what result sends everyone back to the list.

## AkunHub walk-through: Cek Pembaruan finds nothing

Suppose the user taps Cek Pembaruan and AkunHub insists it is current
while a newer release clearly exists.

- Freeze: installed version, installer name, time of the check, and a
  photo of the exact message — not a paraphrase of it.
- Suspects: the packaged app reads an update address never filled in;
  release metadata names a different version; the screen is cached.
- Splitting test: read the configuration inside the installed package
  and compare it with the published release file, field by field.
- Proof: the packaged reader looks for a field the release file does
  not contain, so every check silently concludes "no update".
- Fix and proof: correct the reader, ship it, then watch the user's
  own copy discover the next release before calling the bug closed.

## Diagnostic traps that waste a release cycle

- Patching the first plausible cause and declaring victory on hope.
- Treating a test-environment pass as proof for the user's machine.
- Ignoring version skew between what was built and what was installed.
- Reading logs from the wrong day, account, or folder with confidence.
- Asking the user to reinstall before capturing evidence that the
  reinstall would destroy.
- Explaining with jargon the user cannot act on or verify.

## Proof gate before calling it fixed

- [ ] Version, platform, steps, and symptom are recorded with dates
- [ ] At least two rival causes were considered and tested apart
- [ ] The named root cause explains timing, scope, and exceptions
- [ ] Evidence is attached, and a falsifying result is stated
- [ ] The fix is the smallest change that removes the mechanism
- [ ] Verification happens on the user's real setup and accounts
- [ ] Anything still unproven is labelled unproven, plainly

## Facts to pin down before the hunt

- Which exact build is installed, and where did the installer come from?
- Does the fault follow the account, the device, or the network?
- When did it last work, and what changed between then and now?
- May logs or screenshots be shared, and with whom?

If the fault sits inside an auto-clip run instead — clips stopping at
the same timestamp, captions drifting after a cut — freeze the source
file, tool versions, and the exact command before re-running anything,
because a re-run overwrites the very evidence that splits the suspects.

## Handover note the next person can trust

Close with the symptom, the evidence bundle, suspects eliminated and
how, the proven cause, the fix, and the verification still owed. A
future reader should continue without re-asking questions the user
already answered once.
