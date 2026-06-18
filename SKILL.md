---
name: hardware-workflow-controls
description: Configure connected Mac hardware such as mice, keyboards, docks, and extra buttons into workflow controls for apps like Wispr Flow, browsers, IDEs, and productivity tools. Use when the user wants Codex to detect a connected device, inspect vendor software such as Logitech G HUB, map unused hardware buttons to safe shortcuts, bind those shortcuts inside an app, verify the live UI, and provide rollback notes.
---

# Hardware Workflow Controls

Use this skill to turn spare physical controls into reliable app shortcuts on macOS.

The goal is not a demo. The goal is ergonomic automation: find the real device, make a reversible change, verify the actual app state, and leave the user with a working physical workflow.

## Operating Principles

- Start from the user's workflow break, not the hardware. Identify what action makes them leave flow.
- Prefer safe, app-specific shortcut chains over global destructive mappings.
- Back up every vendor or app settings file before editing it.
- Verify with the live UI after every settings mutation.
- Ask the user to press the physical control when hardware input cannot be synthesized.
- Do not print secrets, tokens, private messages, or full settings dumps.
- Leave rollback notes with exact files and assignments changed.

## Default Workflow

1. Clarify the target behavior in plain terms.
   - Example: "bottom thumb should start dictation; wheel-right should send."
2. Detect the connected hardware.
   - Use `system_profiler SPUSBDataType`, `system_profiler SPBluetoothDataType`, and `ioreg -r -c IOHIDDevice` as needed.
   - Look for vendor, product name, transport, button count, and whether the device appears through a dock.
3. Identify the control surface.
   - For Logitech devices, inspect Logitech G HUB first.
   - For other devices, find the vendor app or macOS input settings.
4. Inspect the target app shortcut system.
   - Prefer official UI settings.
   - If the UI recorder rejects synthetic input, inspect local app settings only after backing them up.
5. Choose a safe shortcut strategy.
   - Prefer high function keys plus a modifier, such as `ctrl+f13`, `ctrl+f14`, `ctrl+f15`.
   - Avoid mapping hardware directly to `enter`, `escape`, `delete`, or text input unless the user explicitly wants global behavior.
6. Apply the mapping.
   - Stop the relevant vendor app before editing its settings database.
   - Patch only the minimum assignment needed.
   - Restart the vendor app and confirm the assignment survived reload.
7. Bind the target app.
   - Use the app UI when it captures the shortcut.
   - If necessary, patch the app config with the same safe shortcut.
8. Verify.
   - Reopen the target settings screen.
   - Capture a screenshot or accessibility tree proving the final shortcut is visible.
   - Have the user test the real hardware press.
9. Handoff.
   - Report what changed, what was verified, what still depends on physical hardware testing, and how to roll back.

## Logitech G HUB Notes

The running macOS app is usually:

```text
/Applications/lghub.app
```

The settings database is usually:

```text
~/Library/Application Support/LGHUB/settings.db
```

G HUB stores a JSON blob in SQLite table `data`, column `file`. Before editing:

```bash
cp "$HOME/Library/Application Support/LGHUB/settings.db" ./lghub-settings-before.sqlite
sqlite3 "$HOME/Library/Application Support/LGHUB/settings.db" "select file from data limit 1;" > ./lghub-settings-before.json
```

Useful JSON areas:

- `.profiles.profiles[]`
- `.profiles.profiles[].assignments[]`
- `.cards.cards[]`

For a Logitech G502 HERO, examples observed in G HUB:

- `g502hero_g6_m1`: bottom thumb / DPI-shift style button
- `g502hero_g10_m1`: wheel-right tilt
- `g502hero_g11_m1`: wheel-left tilt

These identifiers can vary by device, profile, mode, and G HUB version. Inspect current assignments before changing them.

When G HUB needs a custom shortcut card, use a new UUID and add it to `.cards.cards[]`, then point the relevant `.assignments[]` entry to that card. Restart G HUB after editing so `lghub_agent` reloads the change.

## Wispr Flow Notes

The macOS app bundle is usually:

```text
/Applications/Wispr Flow.app
```

The user config is usually:

```text
~/Library/Application Support/Wispr Flow/config.json
```

Shortcuts live under:

```text
.prefs.user.shortcuts
```

Observed action ids:

- `ptt`: push to talk
- `enter_rebind`: enter/send rebind
- `popo`: hands-free style toggle
- `lens`: command mode
- `paste_last_text`: paste last transcript
- `copy_last_text`: copy last text
- `view_diff`: transform view changes
- `dismiss`: cancel

Observed macOS virtual keycode combinations in Wispr config:

- `105+59`: `ctrl+f13`
- `107+59`: `ctrl+f14`
- `59`: control

Always verify these against the live UI because app versions can change shortcut serialization.

## Example: G502 + Wispr Flow

Desired workflow:

- Bottom thumb button starts push-to-talk.
- Wheel-right tilt sends.
- Back/forward mouse buttons remain unchanged.

Implementation pattern:

1. Detect G502 HERO through USB/HID.
2. Back up G HUB `settings.db` and JSON.
3. Add or reuse a G HUB custom card for `ctrl+f13`.
4. Assign bottom thumb slot to that card.
5. Add or reuse a G HUB custom card for `ctrl+f14`.
6. Assign wheel-right slot to that card.
7. Back up Wispr Flow `config.json`.
8. Bind `105+59` to `ptt`.
9. Bind `107+59` to `enter_rebind`.
10. Reopen Wispr Flow settings and confirm:
    - Push to talk shows `ctrl f13`.
    - Enter rebind shows `ctrl f14`.
11. Ask the user to test the physical buttons.

## Rollback Checklist

- Restore the timestamped G HUB SQLite backup if mouse assignments fail.
- Restore the timestamped Wispr Flow config backup if shortcut UI breaks.
- Restart G HUB and Wispr Flow after rollback.
- Confirm original back/forward or DPI assignments are restored.

## Final Report Shape

Return:

- The problem solved in one sentence.
- The final hardware mapping.
- The files/settings changed.
- The live UI verification performed.
- The physical test the user should run.
- The rollback path.
