# Accessible simulator reference

Created by Nolan Hill for the PCWA Senior Scam Awareness Simulator.

- **Navigation** uses landmarks, a skip link, native buttons and disclosures,
  visible focus, and a polite live region. After selection, focus moves to
  feedback. **Continue** moves it to the next question, command, or outcome.
- **Text and layout** use five text sizes with an 18px default. On narrow
  screens the stage rail moves above the activity and actions stack. Short
  transitions respect the reduced-motion preference.
- **Progress and feedback** use labels and symbols alongside color. The stage
  rail marks the active step with `aria-current="step"`.
- **Media** uses native controls, with a sound toggle while a player is active.
  The transcript shortcut opens the current transcript and focuses its text.

When changing the interface, check keyboard-only use, a screen reader, browser
zoom, narrow layouts, and the largest app text setting. Check that transcripts
and decisions still work when media is missing or fails.

Earlier notes recorded browser checks of the Bank Fraud routes, focus,
transcripts, fallback, and desktop and 320px layouts. Their tested revision
is unspecified. See [project status](../docs/PROJECT-STATUS.md) for current
verification scope.
