# Field notes

**English** · [简体中文](FIELD-NOTES.zh-CN.md)

None of this is theory. Every entry came from failing on real hardware, often more than once. Run through this list whenever you change device, position or IME.

## Motion and timing

| Symptom | Cause | What the code does now |
|---|---|---|
| A tap pops an icon menu, as if long-pressed | The press was too slow: 7 mm of Z at `F300` takes ~1.4 s | Plain taps use `z_down_feed: 1200` (capped by firmware `$112`, the Z max rate). Release right after `dwell_ms`, no Z-up command |
| Swipes also register as long-press, page does not move | Waiting for a full press before starting XY holds the start point ~1 s | Send one `G1 X… Y… Z… F900` so Z and XY start together, travel ≤10 mm, then continue dragging, lift only at the end |
| Gear-stripping noise when lifting | Hand-written Z-up command | Never send Z-up. The spring lifts the pen; logical Z is reset with `G92` |
| Bottom of the screen does not register, top is too heavy | Phone bed is not flat | `z_contact_map` stores contact depth per region; change one sample at a time |
| Every action refused after a restart | The origin only lives in memory | Check `origin_valid` first, re-align by hand, `set-zero` |
| Motion feels slow | Port reopened per command, reads waiting for a full buffer | Serial stays open; reads take only what has arrived; the release wait is not repeated |

## Coordinates and calibration

- Camera pixels are not touch coordinates. Use the calibrated affine matrix.
- Changing the sampling page viewport (fullscreen toggle, browser zoom) invalidates the saved matrix. If the viewport changes mid-sampling, reject the current point and start over.
- Screen edges are never sampled directly, they are extrapolated — do not aim within 12 px of the border.
- A camera resolution change (e.g. 720×1280 → 1440×2560) invalidates all perspective-correction parameters. Re-calibrate.

## Phone UI

- **Duplicate icons**: there may be two icons both called "WeChat". Confirm the title or chat list after opening; the icon alone proves nothing.
- **Global search**: the magnifier on a chat page is a global search and returns web/product results. Enter contacts from the address book or the current chat list.
- **Left-edge swipe**: swiping right from the very left edge opens the "today" panel, it does not page the launcher. Start page swipes from the middle of the screen.
- **Last launcher page**: once on the final page, the same direction no longer pages. Flip direction instead of assuming the touch was lost.
- **IME layout**: T9 pinyin and QWERTY have completely different key positions. Tapping QWERTY coordinates on a T9 pad hits the wrong keys every time. Calibrate each layout separately.
- **Keyboard collapse**: the send button moves to the very bottom, so previously recorded keyboard-state coordinates no longer apply. Keep the keyboard up while sending.
- **Send button is fussy**: a few pixels off across models and zoom levels means no send. Confirm success with "a message with a new timestamp appeared plus the input box cleared" — never trust an API `ok`, and never blind-retry.

## Workflow design

- An `ok` response only means the motion finished. Business success is judged from a fresh frame.
- Type text with `/api/tap-sequence`: validate the whole string first, tap nothing if it fails, park once at the end.
- Sending, publishing, deleting and paying are outbound actions: they need explicit authorization (`--approve-send` or an explicit task statement), an `action_in_progress` marker, and no automatic resume after interruption.
- Fixed workflows suit stable pages only. On a new page or after a layout change, run `ai-task` once and verify screen by screen, then freeze the steps into YAML.
- On a new rig, benchmark lift-and-move and frame capture before running a full flow. Never start by sending a message.

## Measured reference (one specific rig, order of magnitude only)

- First camera open ~1.9 s; each new frame request ~82–85 ms (local frame age 3–5 ms, excluding phone-to-PC transport).
- Lift-and-move of 10 mm ~270 ms (was ~1.13 s before the speed work).
- A plain tap end to end ~2.2 s; a long home-key move ~3.9 s.

These change with machine, travel and speed profile. Do not treat them as a promise.
