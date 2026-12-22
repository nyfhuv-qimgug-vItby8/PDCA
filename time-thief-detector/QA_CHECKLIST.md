# iPad Acceptance Test Checklist

Run these checks in Safari on the target iPad after deploying over HTTPS.

## Core flow
- [ ] Start a named activity; timer advances.
- [ ] Switch Safari to another app for 2–5 minutes, return, and confirm elapsed time is based on timestamps.
- [ ] Stop the timer; confirm one record appears with the right duration and date.
- [ ] Reload Safari; confirm records persist.
- [ ] Add a manual entry for today and a previous date.
- [ ] Add a time-loss record with multiple trigger tags.
- [ ] Delete a record and confirm it disappears.

## Analysis and reflection
- [ ] Confirm daily totals include time-loss logs as unplanned time.
- [ ] Confirm intentional leisure is not counted as time lost.
- [ ] Confirm patterns are shown as records/hypotheses, not causal proof.
- [ ] Save a daily reflection and reload.

## Data safety
- [ ] Export JSON and CSV.
- [ ] Import the JSON backup into a clean test browser profile.
- [ ] Confirm data reset requires confirmation.
- [ ] Confirm no data is sent to a server (browser storage only).

## PWA / offline
- [ ] Open the deployed HTTPS URL once while online.
- [ ] Add to Home Screen from Safari's Share menu.
- [ ] Open the installed icon once.
- [ ] Enable Airplane Mode and relaunch; verify the shell loads.
- [ ] Reconnect and verify new records persist.

## Known limitations
- No automatic reading of iPad Screen Time.
- No background monitoring of other apps.
- No cloud sync between devices.
- No multi-user accounts.
- Browser storage can be removed by clearing website data; export backups regularly.
- This checklist has not yet been executed on the user's physical iPad. Do not treat the app as production-verified until all relevant checks pass.
