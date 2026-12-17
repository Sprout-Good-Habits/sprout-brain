# Primitive: Canvas

A canvas is a kid-facing HTML artifact.

Last verified: 2026-12-17

## Use for

- Games.
- Mission lobbies.
- Interactive explorers.
- Visual check-ins.
- Resumable activities — `sprout.state` persists run progress so the child
  continues where they left off on reopen.
- Buddy-voiced moments — `sprout.tts.speak({ text })` makes the Sprout buddy talk
  aloud on the kid's device (celebrate, read a prompt, nudge). Ends with one
  `sprout.complete(opts)` call (the canonical completion; `score` / `completed` /
  `timed` are aliases).

## Do not use for

- Fetching third-party data.
- Proving offscreen work happened.
- Storing long-lived external state.

## Tools

- `canvas_create`
- `canvas_update`
- `canvas_list`
- `canvas_get`

## Feature-gated host photos

Register a handler **and** declare the current step before the host can offer a
photo from the Canvas chat sheet. See `../../canvas/sdk.md` → "Host photos in an open Canvas step"; availability depends on the supported host and rollout controls.

As of 2026-12-17 the canvas runtime supports this, but no current Sprout kid app offers host photos: the React Native kid app that sent them has been deleted and the native kid app does not send them yet. Build the canvas's own camera button as the working path and do not rely on the host offering photos.
